# Plugin Flow — Chrome Extension Proctoring

---

## 1. Overview

The Plugin Flow uses a **Chrome browser extension** instead of a desktop application for proctoring. The student doesn't download any Electron app — instead, they install a Chrome extension that handles screen sharing, tab monitoring, and lockdown features directly in the browser.

The decision between Plugin flow and App download flow (ET1/ET2) happens at the **best practices page** (`best_practices_form_view`). After all validations, session creation, and template rendering, the very last check before returning the page determines: redirect to plugin flow, or render the best practices page (which leads to app download).

---

## 2. When Does Plugin Flow Trigger?

The plugin redirect happens at the end of `best_practices_form_view` (`app/itests/views.py` line ~3883):

```python
if (
    (
        test.requires_plugin
        or test.requires_proctor_auto_plugin
        or test.is_proctorself_test
        or chromeOs_plugin
        or live_with_plugin_flow
    )
    and request.GET.get("plugin_installed", "false") != "true"
    and user_agent.os.family not in ["Android", "iOS"]
):
    return HttpResponseRedirect(reverse("monitoring_pre_checks", kwargs={"test_uuid": test_uuid}))
```

### 2.1 Five Conditions That Trigger Plugin Flow

| Condition | How It's Set | Meaning |
|-----------|-------------|---------|
| `test.requires_plugin` | `institution.requires_plugin` switch + any `CONFIGURATIONS_REQUIRING_PLUGIN` is True | Institution requires plugin AND test has lockdown configs enabled |
| `test.requires_proctor_auto_plugin` | `config.is_desktop_application_required = False` OR `addon.requires_proctor_auto_plugin = True` | Desktop app not required — use plugin instead |
| `test.is_proctorself_test` | `addon.requires_continuous_verification = True` | ProctorSelf continuous verification flow |
| `chromeOs_plugin` | `request.GET.get("chromeOs_plugin") == "true"` OR `"CrOS" in user_agent` | Student is on Chrome OS — can't run desktop apps |
| `live_with_plugin_flow` | `test.config.view_app_config.is_live_plugin_required = True` | Plugin explicitly required for this test (typically live level 4) |

### 2.2 `requires_plugin` Breakdown

Institution-level switch:
```python
# app/institutions/models.py
@property
def requires_plugin(self):
    return waffle.switch_is_active(str(self.id) + "_requires_plugin")
```

Test-level check (`app/itests/models.py`):
```python
@property
def requires_plugin(self):
    if self.institution.requires_plugin:
        view_app_config = self.config.view_app_config
        return any([getattr(view_app_config, config, False) for config in CONFIGURATIONS_REQUIRING_PLUGIN])
    return False
```

`CONFIGURATIONS_REQUIRING_PLUGIN` (`app/configurations/constants.py`):
- `is_right_click_disabled`
- `is_new_tabs_windows_restricted`
- `is_keyboard_shortcut_disabled`
- `is_force_full_screen`
- `is_close_open_tabs_windows`
- `is_force_open_target_url`

If the institution has `_requires_plugin` switch active AND any of these lockdown configs are enabled on the test, `test.requires_plugin` is True.

### 2.3 `requires_proctor_auto_plugin` Breakdown

```python
# app/itests/models.py
@property
def requires_proctor_auto_plugin(self):
    return not self.config.is_desktop_application_required or (
        hasattr(self, "addon") and self.addon.requires_proctor_auto_plugin
    )
```

This returns True when:
- `is_desktop_application_required = False` on the `TestConfig` — explicitly says "no desktop app, use plugin"
- OR the test's `Addon` has `requires_proctor_auto_plugin = True`

### 2.4 The Guard: `plugin_installed` Query Parameter

The condition `request.GET.get("plugin_installed", "false") != "true"` prevents infinite redirects. When the plugin is confirmed installed, the page is revisited with `?plugin_installed=true`, and the redirect is skipped — the best practices page renders normally, leading to the `plugin_launch_page` instead of the download page.

---

## 3. Also Decided at `check_real_time_app_flow_type()`

The `session_flow_type` is set when the test session is created. In `check_real_time_app_flow_type()` (`app/testsessions/utils.py`), plugin is the **highest priority**:

```python
if (
    os_type == "Chrome OS"
    or ts.test.config.view_app_config.is_live_plugin_required
    or ts.test.requires_proctor_auto_plugin
):
    app_type = IndividualTestSession.SessionFlowType.PLUGIN
```

Chrome OS, `is_live_plugin_required`, or `requires_proctor_auto_plugin` → always PLUGIN, regardless of ET1/ET2 switches.

---

## 4. Complete Plugin Flow — Step by Step

### Step 1: Student Clicks "Go to Test"

Student goes to `best_practices_form_view`. All standard validations run:
- Onboarding check (`@onboarding_test_required`)
- OS/browser compatibility
- Payment check
- Attempts remaining check
- Test timing validation

### Step 2: Session Creation

`TestSessionOptimizer().package_test_session_optimizer(request)` creates the test session.
- `session_flow_type` is set to `PLUGIN`
- If it's a live or plugin streaming test, `is_video_streamed_live = True` is set on the session meta

### Step 3: Plugin Decision at Best Practices View

After session creation and context building, the plugin redirect check fires:

```python
if (test.requires_plugin or test.requires_proctor_auto_plugin or ...) 
    and plugin_installed != "true":
    → redirect to monitoring_pre_checks
```

Student is redirected to `MonitoringPreChecksView`.

### Step 4: Monitoring Pre-Checks Page — Plugin Detection & Install

**File**: `app/itests/views.py` → `MonitoringPreChecksView` (line ~2914)
**URL**: `/monitoring-pre-checks/<test_uuid>/`
**Template**: `itests/proctortrack/monitoring_pre_checks.html`

This page handles:

1. **Extension detection** — checks if the Chrome extension is already installed
2. **Extension install prompt** — if not installed, directs student to Chrome Web Store
3. **Extension ID resolution** — selects the correct extension based on institution config:

   | Condition | Extension ID |
   |-----------|-------------|
   | Student has custom extension mapping | `StudentExtensionIdMapping.extension_id` |
   | Institution uses V3 plugin | `settings.CHROME_V3_PLUGIN_ID` |
   | Institution uses unified plugin | `settings.UNIFIED_CHROME_EXTENSION_ID` |
   | Institution uses new plugin | `settings.CHROME_OS_LIVE_EXTENSION_ID` |
   | Default | `settings.CHROME_OS_EXTENSION_ID` |
   | ProctorSelf test | `settings.PROCTOR_SELF_CHROME_EXTENSION_ID` |

4. **VPN/Proxy check** — `@check_proxy_or_v_p_n_activated` decorator runs

Context provided to the template includes:
- `access_token` — OAuth token for API calls
- `session_uuid` / `session_id` — current test session
- `proctoring_level` — determines streaming behavior
- `is_proctor_auto_test` — True if `requires_proctor_auto_plugin` or `is_live_plugin_required`
- `strict_lockdown_flow` — True if `requires_plugin` AND NOT `is_live_plugin_required` AND NOT Chrome OS
- `callback_url` — the test delivery URL (exam URL)
- Chrome extension version requirements

### Step 5: Student Installs Chrome Extension

If extension is not detected, student is directed to install it. Once installed, the JavaScript on the page detects the extension and allows proceeding.

### Step 6: Plugin Launch Page

**File**: `app/students/views.py` → `PluginLaunchPageView` (line ~474)
**URL**: `/students/session/<testsession_uuid>/launch/plugin/`
**Template**: `students/plugin_launch_page.html`

After the extension is confirmed installed, the student reaches the plugin launch page. This page:

1. **Sets session `started_at`** — marks the session as started
2. **Prepares the test URL** — `test_redirect_path_finder_page` URL with session UUID
3. **Provides access code** — if the test has an access code
4. **Configures the extension** with:
   - WebSocket URL for media server (`PRODUCTION_MEDIA_SERVER_URL`)
   - Stream ID format: `{CLUSTER_NAME}-{session_uuid}_screen_desktop`
   - Whether screen sharing is required
   - Whether monitoring video is required
   - Whether offline video streaming is applicable
   - Room scan and mobile app requirements
   - Close-all-tabs enforcement
   - Multiple monitor restriction

5. **Firebase stage update** — for level 4 live tests, updates Firestore with "Plugin Launch Page"
6. **QR code for mobile** — generates encrypted params for mobile app scanning (room scan)

### Step 7: Extension Activates — Proctoring Begins

The Chrome extension:
1. **Captures screen** via browser screen sharing API (if `is_screenshare_required`)
2. **Records webcam** (if `is_monitoring_video_required`)
3. **Enforces lockdown**:
   - Closes blacklisted tabs (`is_close_open_tabs_windows`)
   - Blocks new tabs/windows (`is_new_tabs_windows_restricted`)
   - Disables right-click (`is_right_click_disabled`)
   - Disables keyboard shortcuts (`is_keyboard_shortcut_disabled`)
   - Forces full screen (`is_force_full_screen`)
   - Forces target URL (`is_force_open_target_url`)
4. **Opens the exam URL** (LMS test callback URL)
5. **Streams/uploads data**:
   - Live (level 4): WebRTC streaming via Ant Media Server
   - Offline (levels 1-3): chunk-based recording and upload

### Step 8: Student Takes Exam

The exam runs in the browser tab while the plugin monitors in the background. The plugin enforces lockdown and captures proctoring data throughout.

### Step 9: Session End → Post-Processing

When student finishes:
1. Plugin stops recording/streaming
2. Session `ended_at` is set
3. Remaining data uploaded
4. Student redirected back to LMS or dashboard
5. Server-side workflow: video processing → AI analysis → curation → grade passback

---

## 5. Plugin Flow vs App Download Flow Decision Diagram

```
Student clicks "Go to Test"
        │
        ▼
┌─ best_practices_form_view ───────────────────────────────────┐
│  1. Validations (onboarding, OS, attempts, timing, payment)   │
│  2. Session creation (session_flow_type = PLUGIN)             │
│  3. Build context (best practices, guidelines, config)        │
│                                                               │
│  ┌─ FINAL DECISION ────────────────────────────────────────┐  │
│  │                                                          │  │
│  │  Any of these TRUE?                                      │  │
│  │  ├─ test.requires_plugin (lockdown configs + switch)     │  │
│  │  ├─ test.requires_proctor_auto_plugin (no desktop app)   │  │
│  │  ├─ test.is_proctorself_test (continuous verification)   │  │
│  │  ├─ chromeOs_plugin (Chrome OS student)                  │  │
│  │  └─ live_with_plugin_flow (is_live_plugin_required)      │  │
│  │                                                          │  │
│  │  AND plugin_installed != "true"                          │  │
│  │  AND OS is not Android/iOS                               │  │
│  │                                                          │  │
│  │  YES → redirect to monitoring_pre_checks (PLUGIN FLOW)   │  │
│  │  NO  → render best_practices_new.html (APP DOWNLOAD)     │  │
│  └──────────────────────────────────────────────────────────┘  │
└───────────┬──────────────────┬────────────────────────────────┘
            │                  │
     PLUGIN FLOW         APP DOWNLOAD FLOW
            │                  │
            ▼                  ▼
┌─ monitoring_pre_checks ┐  ┌─ best_practices_new.html ──────┐
│  Plugin detection       │  │  "Next" button                  │
│  Extension install      │  │  → download_desktop_monitor     │
│  VPN/Proxy check        │  │  → ET1/ET2/QT download page    │
└───────────┬─────────────┘  └─────────────────────────────────┘
            ▼
┌─ plugin_launch_page ───────────────────────────────────────┐
│  Session started_at set                                     │
│  Extension configured with:                                 │
│   - Stream ID, WebSocket URL                                │
│   - Screen share, webcam capture settings                   │
│   - Lockdown rules (tabs, right-click, shortcuts, etc.)     │
│   - Test URL (exam callback)                                │
│   - Mobile QR code (room scan)                              │
└───────────┬────────────────────────────────────────────────┘
            ▼
┌─ Chrome Extension Active ──────────────────────────────────┐
│  Screen capture + Webcam recording                          │
│  Lockdown enforcement (tabs, shortcuts, fullscreen)         │
│  Exam opens in browser tab                                  │
│  Live streaming (L4) or offline chunks (L1-3)               │
│  Session ends → upload → post-processing                    │
└─────────────────────────────────────────────────────────────┘
```

---

## 6. Chrome OS — Always Plugin

Chrome OS students cannot install Electron desktop apps. The system detects `"CrOS"` in the user agent or `os.family == "Chrome OS"` and forces plugin flow. This is the `chromeOs_plugin` flag in `best_practices_form_view`.

Additionally, the institution must have `chrome_os_support` enabled. If `chrome_os_support = False` and student is on Chrome OS, they get an error message: "Proctored Exams are supported on MacOS 10.12 and later OR Windows 7 and later only."

---

## 7. Strict Lockdown Flow

A special sub-variant of the plugin flow:

```python
strict_lockdown_flow = (
    test.requires_plugin
    and not test.config.view_app_config.is_live_plugin_required
    and "CrOS" not in request.META.get("HTTP_USER_AGENT")
)
```

This is when:
- Institution `_requires_plugin` switch is active
- Test has lockdown configs (right-click disabled, new tabs restricted, etc.)
- But `is_live_plugin_required` is False (not a live plugin test)
- Student is not on Chrome OS

In this case, the plugin handles lockdown enforcement while the ET1/ET2 app handles the actual proctoring.

---

## 8. Plugin Versions / Types

| Plugin Type | Switch | Extension ID Setting | Use Case |
|-------------|--------|---------------------|----------|
| V3 Plugin | `is_using_v3_plugin` | `CHROME_V3_PLUGIN_ID` | Latest Manifest V3 extension |
| Unified Plugin | `using_unified_plugin` | `UNIFIED_CHROME_EXTENSION_ID` | Combined plugin for all flows |
| New Plugin | `using_new_plugin` | `CHROME_OS_LIVE_EXTENSION_ID` | Newer live extension |
| Default | — | `CHROME_OS_EXTENSION_ID` | Legacy extension |
| ProctorSelf | `is_proctorself_test` | `PROCTOR_SELF_CHROME_EXTENSION_ID` | Continuous verification |

---

## 9. Waffle Switches for Plugin Flow

| Switch | Default | Effect |
|--------|---------|--------|
| `{id}_requires_plugin` | **False** | If True + lockdown configs → plugin required |
| `{id}_using_new_plugin` | True | Uses new Chrome extension |
| `{id}_using_unified_plugin` | — | Uses unified Chrome extension |
| `{id}_plugin_launch_page_20` | — | Plugin launch page v2.0 |
| `{id}_new_plugin_detector_flow` | — | New plugin detection flow |
| `{id}_chrome_os_support` | False | Allow Chrome OS students |

---

## 10. Key Code Files

| File | Relevance |
|------|-----------|
| `app/itests/views.py` → `best_practices_form_view()` (line ~3883) | The plugin vs app download decision point |
| `app/itests/views.py` → `MonitoringPreChecksView` | Plugin detection, install, VPN check page |
| `app/students/views.py` → `PluginLaunchPageView` | Plugin launch with stream/lockdown config |
| `app/itests/models.py` → `Test.requires_plugin` | Institution switch + lockdown config check |
| `app/itests/models.py` → `Test.requires_proctor_auto_plugin` | Desktop app not required → plugin |
| `app/configurations/constants.py` → `CONFIGURATIONS_REQUIRING_PLUGIN` | Lockdown configs that trigger plugin |
| `app/institutions/models.py` → `Institution.requires_plugin` | `_requires_plugin` waffle switch |
| `app/testsessions/utils.py` → `check_real_time_app_flow_type()` | Plugin as highest priority in flow type |
| `app/students/views.py` → `StudentLevelZeroProctorlessVerificationView` | Routes to plugin_launch or download based on `requires_proctor_auto_plugin` |
