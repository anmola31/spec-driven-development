# ET1 App Flow — Electron App Version 1

---

## 1. Overview

ET1 (Electron App v1) is the **default proctoring application flow** for all new clients. When a client is onboarded, `enable_et_app()` is called which activates the waffle switches `_use_fs_enabled_download_page` and `_requires_electron_app`, making ET1 the default path for students.

ET1 is a native desktop application (Electron-based) that runs on Windows and macOS. It handles webcam capture, screen recording, process monitoring, and uploads data either in real-time (streaming) or offline (chunks) depending on the proctoring level.

---

## 2. How the System Decides ET1 Flow

The flow type is determined by `check_real_time_app_flow_type()` in `app/testsessions/utils.py`. The decision follows this **priority order**:

```
1. Chrome OS / is_live_plugin_required / requires_proctor_auto_plugin  →  PLUGIN
2. QT enabled for student by support lead                               →  QT_APP
3. Institution has enable_et_proctortrack_app_2pt0                      →  ET2_APP
4. Institution has use_fs_enabled_download_page                         →  ET1_APP
   OR test has is_et_enable_for_the_test (test-level ET build)
   OR ET enabled for student by support lead (Redis override)
5. Fallback                                                             →  QT_APP
```

Since `_use_fs_enabled_download_page` is activated by default during client onboarding (`enable_et_app()`), **all new clients default to ET1 unless manually upgraded to ET2 or switched to Plugin/QT**.

### 2.1 Where `session_flow_type` Gets Set

In `app/testsessions/views.py` → `TestSessionOptimizer.create_new_test_session_if_needed()`:

1. **DMV plugin/none users**: Forced to `PLUGIN` with `is_using_et_2pt0_app_flow = False`
2. **DMV appflow users**: Forced to `ET2_APP` with `is_using_et_2pt0_app_flow = True`
3. **All others**: Calls `check_real_time_app_flow_type(test_session, user_agent)` which uses the priority order above

---

## 3. Electron Build Resolution — Test Level vs Institution Level

Before the student can download the app, the system needs to determine **which Electron build version** to serve. This is handled by `get_test_or_institution_latest_app_build_config()` in `app/configurations/utils.py`:

```
Step 1: Check TestViewAppBuildConfig for this test
        → filter(is_active=True, type="Electron app")
        → If found, use this build version

Step 2: If no test-level build, check InstitutionViewAppBuildConfig
        → filter(is_active=True, type="Electron app")
        → Use this build version
```

**Key models:**
- `TestViewAppBuildConfig` — per-test override (optional, used when `institution.enable_test_level_et_app` is True)
- `InstitutionViewAppBuildConfig` — institution-wide default (always set during onboarding)

---

## 4. Complete ET1 App Flow — Step by Step

### Step 0: Student Login & Test List

**Hosted flow:**
- Student logs in directly to Proctortrack → sees test list → clicks **"Go to Test"**

**LMS flow (Canvas, D2L, Blackboard, Sakai, Moodle, edX):**
- Student launches the proctored assignment from their LMS → LTI launch → redirected to Proctortrack → lands on test page or directly enters the flow

### Step 1: Onboarding Check (`@onboarding_test_required` decorator)

**File**: `app/iproctor/apps/decorators.py` → `onboarding_test_required()`

Before reaching the best practices page, the decorator checks:

1. Is `identity_pre_approval_mode` set to `INSTITUTE_APPROVES_BASED_ON_BOARDING_QUIZ`?
2. Is this a non-onboarding test AND non-LMS test?
3. Is the student's onboarding profile approved (`student.is_ob_approved`)?

**If onboarding is mandatory and student is NOT approved:**
- Student sees an onboarding message → must take the onboarding exam first
- Onboarding is also a test that goes through this same ET1 flow (best practices → download → app → ID verification → quiz)
- Once approved, student can attempt the actual exam

**If onboarding is approved or not required:**
- Proceed to best practices page

### Step 2: Best Practices Page (`best_practices_form_view`)

**File**: `app/itests/views.py` → `best_practices_form_view()` (line ~3239)
**URL**: `/test/<test_uuid>/best_practices/form/`
**Template**: `itests/proctortrack/best_practices_new.html`

**Decorators executed in order:**
1. `@use_master` — forces database reads from master
2. `@RestrictUserAgent` — blocks unsupported browsers/OS
3. `@login_required` — requires authentication
4. `@onboarding_test_required` — checks onboarding (Step 1)
5. `@check_language` — activates user's preferred language
6. `@is_dmv_on_outside_hours` — DMV-specific time restriction
7. `@restrict_proctor_ta_lite` — ProctorTA lite restriction

**What happens in this view:**

1. **Validation checks:**
   - Institution match (student must belong to test's institution)
   - Maintenance window checks (CLEP, Language Testing)
   - ET2 browser wrong entry check (blocks ET2 browser from external/embedded tests)
   - OS compatibility (macOS 10.12+, no Chrome OS unless enabled)
   - Max attempts check
   - Test timing check (not too early, not expired)

2. **Test Session creation:**
   - `TestSessionOptimizer().package_test_session_optimizer(request)` creates or reuses a test session
   - This is where `session_flow_type` is set (ET1_APP in this flow)
   - `SystemCheckLog` is created/updated with OS, browser info

3. **Plugin vs ET1 decision at the view level:**

   ```python
   if (
       test.requires_plugin
       or test.requires_proctor_auto_plugin
       or test.is_proctorself_test
       or chromeOs_plugin
       or live_with_plugin_flow
   ) and request.GET.get("plugin_installed", "false") != "true":
       return HttpResponseRedirect(reverse("monitoring_pre_checks", ...))
   ```

   - If any plugin condition is true → **redirect to Plugin flow** (`monitoring_pre_checks`)
   - Otherwise → **render best practices page** (continue ET1 flow)

4. **Template rendered** with:
   - Best practices instructions (guidelines, get-started steps)
   - Test configuration (serialized)
   - `isNewtab` flag (True for LMS-based tests, opens download in new tab)
   - `is_using_new_canvas_flow` flag

### Step 3: Student Clicks "Next" → Download Page

**From the template** (`best_practices_new.html`):
- The "Next" button links to `download_desktop_monitor` URL with the test session UUID
- For LMS tests, this opens in a **new tab** (so the LMS iframe doesn't break)
- For hosted tests, navigates in the same window

**File**: `app/downloads/views.py` → `DownloadPageView` (class-based view)
**URL**: `/downloads/session/<testsession_uuid>/`

### Step 4: Download Page — Template Selection

The `DownloadPageView.get_template_names()` method decides which download page template to show based on the flow:

```
1. Mobile device (iPad/Android/iPhone)    → download_page_mobile_ui.html
2. ET2 enabled for institution            → download_et2pt0.html (NOT ET1 flow)
3. Offline mode + download_40 enabled     → download_4_0.html
4. Offline + China/QT student             → download_3.0.html (QT app page)
5. Offline + ET1 conditions met:
   - use_fs_enabled_download_page = True
   - OR ET enabled for student by support
   - OR test-level ET enabled
   Then:
   a. If BFA/ProctorTA browser request    → download_5.0.html
   b. Else                                → download_fs_3.0.html (ET1 download page)
6. Fallback (QT app)                      → download_3.0.html
```

For **ET1 App Flow**, the student lands on `download_fs_3.0.html` which:
- Shows the ET1 Electron app download button (with OS-appropriate installer link)
- Sets up Firestore document for real-time tracking
- Provides protocol handler URL for launching the app
- Shows access token and session parameters for the app to use

### Step 5: Student Downloads & Launches ET1 App

The download page provides:
- **Windows**: `.exe` installer download link
- **macOS**: `.pkg` or `.zip` installer download link
- Build version determined by `get_test_or_institution_latest_app_build_config()`

The download URL includes query parameters:
```
accessToken, userEmail, serverUrl, sessionID, session_uuid,
product_type, browser_family, is_localserver_mandatory,
test_uuid, preferred_language, userSignature, testName
```

Once installed and launched, the ET1 Electron app:
1. Authenticates using the access token
2. Connects to the Proctortrack server
3. If Firestore enabled (`_enabled_firestore`), establishes real-time state tracking
4. Starts system checks

### Step 6: System Checks (Inside ET1 App)

The ET1 app performs pre-exam checks:
- **Webcam check** — verifies camera is accessible and working
- **Microphone check** — verifies audio recording capability
- **Internet speed check** — ensures adequate bandwidth
- **Screen resolution check** — minimum resolution requirements
- **RAM check** — if `is_ram_check_required = True`, checks `minimum_ram_required` (default 3 GB)
- **Process check** — detects blacklisted applications (configured via `ViewAppConfiguration.external_applications`)
- **External monitor check** — if `is_external_monitor_disabled = True`, detects multiple displays

### Step 7: Identity Verification (Inside ET1 App)

Based on test configuration (`ViewAppConfiguration`):
- **Face scan** (`is_face_scan_required`) — captures reference face photo
- **Photo ID scan** (`is_photo_id_required`) — captures government ID
- **Knuckle scan** (`is_knuckle_scan_required`) — captures knuckle vein pattern (legacy)
- **Face verification** (`is_face_verification_activated`) — AI-based face match against enrolled photo

### Step 8: Active Proctoring Session

Once all checks pass, the student can start the exam:

**Offline proctoring (levels 1, 2, 3):**
- App records webcam video, screen captures, audio in chunks
- Chunks are uploaded periodically to cloud storage (GCS/S3)
- Process monitoring runs in background (blacklist/whitelist enforcement)
- If `is_copy_paste_disabled` / `is_print_screen_disabled` / `is_print_disabled` → these are enforced

**Live proctoring (level 4):**
- WebRTC streaming via Ant Media Server
- Real-time proctor monitoring via Firebase/Firestore
- Chat support between student and proctor
- Room scan (if `is_room_scan_required` via mobile)

**Test delivery modes:**
- `external` — student takes exam on LMS in a separate browser tab/window
- `embedded_launch_url` — exam loaded inside the ET1 app browser
- Hosted — exam delivered directly by Proctortrack

### Step 9: Session End

When student finishes:
1. ET1 app uploads remaining data chunks
2. Session `ended_at` is set
3. Firestore document updated with session end status
4. Student redirected back to LMS or Proctortrack dashboard

### Step 10: Post-Processing (Server-Side)

After session ends:
1. **Workflow pipeline** triggered (Celery tasks)
2. Video processing and stitching
3. AI analysis (face detection, ID verification scoring)
4. Violation detection (suspicious behavior flagging)
5. `DeferredGrade` created for curation
6. Grade passback to LMS (for non-hosted tests)

---

## 5. Key Decision Points — ET1 vs Other Flows

| Check Point | Condition | Result |
|-------------|-----------|--------|
| `best_practices_form_view` | `test.requires_proctor_auto_plugin` or `is_live_plugin_required` | → Plugin flow redirect |
| `best_practices_form_view` | `chromeOs_plugin = True` | → Plugin flow redirect |
| `best_practices_form_view` | `test.proctoring_level == "0"` | → Level 0 (no proctoring) |
| `best_practices_form_view` | `test.is_proctorself_test` | → ProctorSelf flow |
| `DownloadPageView` | `institution.enable_et_proctortrack_app_2pt0` | → ET2 download page |
| `DownloadPageView` | `use_fs_enabled_download_page` or `is_et_enable_for_the_test` | → ET1 download page (`download_fs_3.0.html`) |
| `DownloadPageView` | China user or QT-enabled by support | → QT download page (`download_3.0.html`) |
| `check_real_time_app_flow_type` | `use_fs_enabled_download_page` = True | → `ET1_APP` session flow type |

---

## 6. Waffle Switches That Control ET1 Flow

| Switch | Must Be | Effect |
|--------|---------|--------|
| `{id}_use_fs_enabled_download_page` | **True** (default) | Primary switch enabling ET1 download page |
| `{id}_requires_electron_app` | **True** (default) | Marks institution as requiring ET app |
| `{id}_enabled_firestore` | **True** (default) | Enables Firestore real-time session tracking |
| `{id}_enable_local_server_in_app` | True (for accuplacer) | Enables local server in ET1 app |
| `{id}_enable_et_proctortrack_app_2pt0` | **False** (default) | If True, upgrades to ET2 flow instead |

---

## 7. Configuration Fields That Affect ET1 Behavior

### From `ViewAppConfiguration` (test-level config):
- `is_offline` — chunk-based upload vs streaming
- `is_face_scan_required` / `is_photo_id_required` / `is_knuckle_scan_required` — ID verification steps
- `is_face_verification_activated` — AI face match
- `is_copy_paste_disabled` / `is_print_screen_disabled` / `is_print_disabled` — lockdown features
- `is_external_monitor_disabled` — multi-monitor detection
- `is_ram_check_required` / `minimum_ram_required` — hardware checks
- `is_live_plugin_required` — if True, forces Plugin flow instead of ET1
- `is_new_app_design_enabled` — enables new UI in the ET1 app
- `test_delivery_mode` — `external` / `embedded_launch_url` / default
- `test_max_duration` — maximum allowed session duration

### From `TestConfig`:
- `is_desktop_application_required` — if False, `requires_proctor_auto_plugin` becomes True → Plugin flow
- `is_proctoring_skip_allowed` — student can skip proctoring (bypasses ET1)

---

## 8. Key Code Files

| File | Relevance |
|------|-----------|
| `app/itests/views.py` → `best_practices_form_view()` | Entry point, plugin vs ET1 decision, session creation |
| `app/iproctor/apps/decorators.py` → `onboarding_test_required()` | Onboarding gate before best practices |
| `app/downloads/views.py` → `DownloadPageView` | Download page template selection, ET1 vs ET2 vs QT |
| `app/testsessions/utils.py` → `check_real_time_app_flow_type()` | Session flow type determination |
| `app/testsessions/views.py` → `TestSessionOptimizer` | Session creation, flow type assignment |
| `app/configurations/utils.py` → `get_test_or_institution_latest_app_build_config()` | Build version resolution (test-level → institution-level) |
| `app/institutions/utils.py` → `enable_et_app()` | ET1 enablement during onboarding |
| `app/institutions/utils.py` → `create_waffles()` | Waffle switch creation |
| `app/itests/models.py` → `Test.is_et_enable_for_the_test` | Test-level ET1 check |
| `app/institutions/models.py` → `Institution.use_fs_enabled_download_page` | Institution-level ET1 check |
| `ui/templates/itests/proctortrack/best_practices_new.html` | Best practices page template |
| `ui/templates/download/proctortrack/download_fs_3.0.html` | ET1 download page template |

---

## 9. Flow Diagram

```
Student clicks "Go to Test"
        │
        ▼
┌─ @onboarding_test_required ──────────────────────────────────┐
│  Is onboarding mandatory & not approved?                      │
│  YES → Show onboarding message → Student takes OB exam first  │
│  NO  → Continue                                               │
└───────────┬───────────────────────────────────────────────────┘
            ▼
┌─ best_practices_form_view ───────────────────────────────────┐
│  1. Validate: institution match, OS, attempts, timing         │
│  2. Create TestSession via TestSessionOptimizer               │
│     → session_flow_type = ET1_APP                             │
│  3. Plugin check:                                             │
│     - requires_proctor_auto_plugin? → redirect to Plugin flow │
│     - is_live_plugin_required?      → redirect to Plugin flow │
│     - Chrome OS?                    → redirect to Plugin flow │
│  4. Render best_practices_new.html                            │
└───────────┬───────────────────────────────────────────────────┘
            │ Student clicks "Next"
            ▼
┌─ DownloadPageView ───────────────────────────────────────────┐
│  get_template_names():                                        │
│    - ET2 enabled?  → ET2 download page (NOT this flow)        │
│    - ET1 conditions met:                                      │
│      use_fs_enabled_download_page = True                      │
│      OR is_et_enable_for_the_test = True                      │
│      OR enabled_et_app_for_student_by_support_lead = True     │
│    → Render download_fs_3.0.html (ET1 download page)          │
│                                                               │
│  Context: access_token, session_uuid, build version,          │
│           protocol_handler_url, query string params            │
└───────────┬───────────────────────────────────────────────────┘
            │ Student downloads & launches ET1 app
            ▼
┌─ ET1 Electron Application ───────────────────────────────────┐
│  1. Authenticate with access token                            │
│  2. System checks (webcam, mic, RAM, processes, monitors)     │
│  3. Identity verification (face, ID, knuckle per config)      │
│  4. Start proctored session                                   │
│     - Offline: record chunks → upload periodically            │
│     - Live: WebRTC stream via Ant Media                       │
│  5. Student takes exam (external LMS / embedded / hosted)     │
│  6. Session ends → upload remaining data                      │
└───────────┬───────────────────────────────────────────────────┘
            │
            ▼
┌─ Post-Processing (Server) ───────────────────────────────────┐
│  Celery workflow: video processing → AI analysis →            │
│  violation detection → DeferredGrade → grade passback to LMS  │
└───────────────────────────────────────────────────────────────┘
```
