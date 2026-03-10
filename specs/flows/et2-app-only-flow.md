# ET2 App Only Flow — Proctortrack 2.0 Application Flow

---

## 1. Overview

ET2 App Only Flow is the flow where the institution has `enable_et_proctortrack_app_2pt0` enabled but the test's `test_delivery_mode` is **NOT** `exam_browser_first`. In this flow, the student goes through the normal best practices page path, and when they reach the download page, they see the ET2 app download page (`download_et2pt0.html`) instead of the ET1 download page.

The key difference from BFA: the student does **not** need to re-enter from the ET2 app's browser. The exam is delivered externally (LMS browser) or embedded within the app, but the student's initial journey through best practices → download is the standard path.

---

## 2. When Does ET2 App Only Flow Apply?

1. **Institution-level**: `enable_et_proctortrack_app_2pt0` waffle switch is **True**
2. **Test-level**: `test_delivery_mode` is NOT `"exam_browser_first"` (typically `"external"` or `"embedded_launch_url"` or default)

When `enable_et_proctortrack_app_2pt0` is True, it takes priority over ET1 in the `check_real_time_app_flow_type()` decision:

```
1. Chrome OS / plugin required        → PLUGIN
2. QT enabled for student by support  → QT_APP
3. enable_et_proctortrack_app_2pt0    → ET2_APP  ← this wins
4. use_fs_enabled_download_page       → ET1_APP  (skipped because step 3 matched)
```

---

## 3. Complete ET2 App Only Flow — Step by Step

### Step 1: Student Clicks "Go to Test"

From LMS or hosted dashboard, student clicks "Go to Test".

The serializer calls `check_test_flow_by_user_agent()`:
- `is_exam_browser_first_approach` = **False** (not BFA)
- Returns **False** → no redirect to `proctortrack_browser_view`

So the serializer sets:
```python
next_step_url = reverse("best_practices_form_view", args=[test.uuid])
```

Student goes to the normal best practices page.

### Step 2: Best Practices Page

Same as ET1 flow — `best_practices_form_view()` runs with all the same decorators and validations.

**ET2 browser wrong entry check**: If a student accidentally opens this test from within the ET2 browser AND `test_delivery_mode` is `external` or `embedded_launch_url`:
```python
if "Proctortrack" in request.META.get("HTTP_USER_AGENT", ""):
    if institution.enable_et_proctortrack_app_2pt0 and test.config.view_app_config.test_delivery_mode in ["external", "embedded_launch_url"]:
        return HttpResponseRedirect(reverse("browser_et2pt0_wrong_entry", ...))
```
This blocks the wrong entry — student must use a regular browser for ET2 App Only tests.

Test session is created with `session_flow_type = ET2_APP`.

### Step 3: Student Clicks "Next" → Download Page

From `best_practices_new.html`, "Next" button links to `download_desktop_monitor`.

### Step 4: DownloadPageView — ET2 Download Page

**File**: `app/downloads/views.py` → `DownloadPageView`

**In `get()` method**: The BFA redirect check runs first:
```python
if (
    self.testsession.test.institution.enable_et_proctortrack_app_2pt0
    and self.testsession.test.is_exam_browser_first_approach
):
    # redirect to initializing...
```

Since `is_exam_browser_first_approach = False`, this check **does NOT match**. The flow continues to normal template selection.

**In `get_template_names()`**:
```python
elif self.testsession.test.institution.enable_et_proctortrack_app_2pt0:
    et_application_firebase_setup(self.testsession)
    self.template_name = "download/proctortrack/download_et2pt0.html"
```

This condition matches (ET2 is enabled), so the student sees `download_et2pt0.html` — the **ET2 app download page**.

This template shows:
- ET2 app download button (OS-specific)
- Protocol handler URL: `proctortrackapp://?handler=<app_flow_handler>`
- The `handler` contains full session context (access_token, session_uuid, server_url, test_delivery_mode, etc.)

### Step 5: Student Downloads & Launches ET2 App

The ET2 protocol handler (`create_et2pt0_protocol_handler_app_flow()`) includes:
```python
context = {
    "access_token": str(get_access_token(request.user)),
    "user_email": request.user.email,
    "server_url": settings.SERVER_URL,
    "session_id": test_session.id,
    "session_uuid": test_session.uuid,
    "product_type": test.product_type.name,
    "browser_family": request.user_agent.browser.family,
    "is_localserver_mandatory": test.is_localserver_mandatory,
    "test_uuid": test.uuid,
    "user_signature": request.user.get_full_name(),
    "test_name": test.name,
    "test_proctoring_level": test.proctoring_level.name,
    "test_delivery_mode": test.config.view_app_config.test_delivery_mode,
}
```

Note: Unlike BFA which only passes `institution_url`, App Only flow passes the **full session context** directly. The app already has everything it needs to start — no need to re-navigate through the LMS.

### Step 6: ET2 App Native Flow

Once launched via protocol handler, the ET2 app:
1. **Authenticates** using the access token from the handler
2. **System checks** — webcam, mic, RAM, processes, monitors
3. **Identity verification** — face scan, photo ID (per test config)
4. **Active proctoring** — recording, monitoring, streaming
5. **Exam delivery**:
   - `external` mode → student takes exam in their separate LMS browser tab
   - `embedded_launch_url` mode → exam loaded inside the ET2 app
6. **Session end** → upload remaining data → post-processing

---

## 4. Flow Diagram

```
Student in Chrome Browser
        │
        │ clicks "Go to Test"
        ▼
┌─ check_test_flow_by_user_agent() ────────────────────────────┐
│  is_exam_browser_first_approach = False                       │
│  → Returns False (no app redirect needed)                     │
│  → next_step_url = best_practices_form_view                   │
└───────────┬───────────────────────────────────────────────────┘
            ▼
┌─ best_practices_form_view ───────────────────────────────────┐
│  ET2 browser wrong entry guard:                               │
│    If "Proctortrack" in UA AND test_delivery_mode is          │
│    external/embedded → redirect to wrong_entry page           │
│    Otherwise → proceed normally                               │
│  Create TestSession (session_flow_type = ET2_APP)             │
│  Render best_practices_new.html                               │
└───────────┬───────────────────────────────────────────────────┘
            │ Student clicks "Next"
            ▼
┌─ DownloadPageView ───────────────────────────────────────────┐
│  get():                                                       │
│    BFA check: is_exam_browser_first_approach = False → skip   │
│                                                               │
│  get_template_names():                                        │
│    enable_et_proctortrack_app_2pt0 = True                     │
│    → Firebase setup for session                               │
│    → Template: download_et2pt0.html                           │
│                                                               │
│  Shows:                                                       │
│    - ET2 app download button                                  │
│    - "Open Proctortrack" (protocol handler)                   │
│    - Handler has full session context (token, session, test)   │
└───────────┬───────────────────────────────────────────────────┘
            │ Student downloads/installs ET2 app
            │ Clicks "Open Proctortrack" or opens app
            ▼
┌─ ET2 App Native Flow ────────────────────────────────────────┐
│  Decodes handler → gets session context directly              │
│  1. System checks (webcam, mic, RAM, processes, monitors)     │
│  2. Identity verification (face, photo ID)                    │
│  3. Active proctoring starts                                  │
│  4. Exam delivery:                                            │
│     - external → student opens LMS in separate browser        │
│     - embedded_launch_url → exam inside app                   │
│  5. Session ends → data upload → post-processing              │
└───────────────────────────────────────────────────────────────┘
```

---

## 5. BFA vs App Only — Side-by-Side Comparison

| Aspect | ET2 BFA | ET2 App Only |
|--------|---------|--------------|
| `test_delivery_mode` | `exam_browser_first` | `external` / `embedded_launch_url` / default |
| First page student sees | `proctortrack_browser_view` (app download) | `best_practices_form_view` (best practices) |
| Student re-enters from ET2 browser? | **Yes** — must re-navigate LMS inside app | **No** — app launches directly with session context |
| Protocol handler data | Only `institution_url` | Full session context (token, session_uuid, test_delivery_mode, etc.) |
| DownloadPageView behavior | Redirects to `et_2pt0_initializing` | Renders `download_et2pt0.html` |
| Where exam runs | Inside ET2 app's built-in browser | External browser OR embedded inside app |
| ET2 wrong entry guard applies? | No (correct entry point) | Yes — blocks ET2 browser for external/embedded tests |

---

## 6. Waffle Switches & Config Fields

| Setting | Value Required | Where |
|---------|---------------|-------|
| `{id}_enable_et_proctortrack_app_2pt0` | **True** | Waffle switch on Institution |
| `test_delivery_mode` | NOT `"exam_browser_first"` | `ViewAppConfiguration` on TestConfig |
| `{id}_enabled_firestore` | True (recommended) | Waffle switch — Firebase setup on download page |

---

## 7. Key Code Files

| File | Relevance |
|------|-----------|
| `app/itests/serializers.py` | Sets `next_step_url` based on `check_test_flow_by_user_agent()` |
| `app/itests/utils.py` → `check_test_flow_by_user_agent()` | Returns False for non-BFA → normal best practices path |
| `app/itests/views.py` → `best_practices_form_view()` | ET2 wrong entry guard, session creation |
| `app/downloads/views.py` → `DownloadPageView.get()` | BFA check (skipped), then template selection |
| `app/downloads/views.py` → `DownloadPageView.get_template_names()` | ET2 enabled → `download_et2pt0.html` |
| `app/browser/utils.py` → `create_et2pt0_protocol_handler_app_flow()` | Full session context handler for app launch |
| `app/testsessions/utils.py` → `check_real_time_app_flow_type()` | ET2 priority over ET1 when switch is active |
