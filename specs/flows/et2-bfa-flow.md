# ET2 BFA Flow — Browser First Approach

---

## 1. Overview

ET2 BFA (Browser First Approach) is the flow where a student **first opens the exam from their regular Chrome browser**, and the system then redirects them to download the ET2 (Proctortrack 2.0) desktop application. Once installed, the student re-enters the exam through the **ET2 app's built-in browser (Proctortrack Browser)**, and from that point the app handles system checks, identity verification, and proctoring.

The "Browser First" means the student's journey starts in a normal browser, transitions to an app download, and then the app itself re-opens the LMS/exam in its own secure browser.

---

## 2. When Does BFA Flow Apply?

Two conditions must BOTH be true:

1. **Institution-level**: `enable_et_proctortrack_app_2pt0` waffle switch is **True**
2. **Test-level**: `test.config.view_app_config.test_delivery_mode == "exam_browser_first"`

The `is_exam_browser_first_approach` property on the `Test` model checks this:

```python
# app/itests/models.py
@property
def is_exam_browser_first_approach(self):
    return self.config.view_app_config.test_delivery_mode == "exam_browser_first"
```

---

## 3. Complete BFA Flow — Step by Step

### Step 1: Student Opens Exam from LMS (Chrome Browser)

Student clicks "Go to Test" from their LMS (Canvas, D2L, etc.) or from the hosted Proctortrack dashboard. At this point the student is in a **regular Chrome browser** — the user agent does NOT contain "Proctortrack".

### Step 2: Serializer Decides the Redirect URL

**File**: `app/itests/serializers.py`

When generating the test list / "Go to Test" button, the serializer calls `check_test_flow_by_user_agent()`:

```python
# app/itests/utils.py
def check_test_flow_by_user_agent(test, request):
    user_agent_str = request.META.get("HTTP_USER_AGENT", "")
    is_proctortrack_required_but_missing = (
        test.is_exam_browser_first_approach and "Proctortrack" not in user_agent_str
    )
    is_proctorta_required_but_missing = (
        test.is_proctorta_test and "ProctorTA" not in user_agent_str
    )
    chrome_os_exception = test.institution.chrome_os_support and os_family == "Chrome OS"
    return (is_proctortrack_required_but_missing or is_proctorta_required_but_missing) and not chrome_os_exception
```

Since `is_exam_browser_first_approach = True` and the user agent is Chrome (no "Proctortrack"), this returns `True`. The serializer sets:

```python
next_step_url = reverse("proctortrack_browser_view", kwargs={"test_uuid": test.uuid})
```

Instead of going to `best_practices_form_view`, student is redirected to `proctortrack_browser_view`.

### Step 3: ProctortrackBrowserview — ET2 App Download Page

**File**: `app/itests/views.py` → `ProctortrackBrowserview` (line ~3075)
**URL**: `/test/<test_uuid>/proctortrack_browser/`

This view does the following:

**3a. Build resolution** — Finds the correct ET2 app build:
```
First: test.testviewappbuildconfig_set.filter(
    is_active=True, type="Electron app",
    app_download_location__icontains="ProctortrackET2.0"
)
Fallback: InstitutionViewAppBuildConfig.objects.filter(
    institution=institution, is_active=True, type="Electron app",
    app_download_location__icontains="ProctortrackET2.0"
)
```

Note the filter `app_download_location__icontains="ProctortrackET2.0"` — this ensures the ET2 build is selected, not ET1.

**3b. Download URL** — Generates OS-specific download URL (Windows `.exe` / macOS `.pkg` or `.zip`)

**3c. Protocol handler** — Creates the `proctortrackapp://` protocol handler URL:
```python
handler = create_et2pt0_protocol_handler_bfa_flow(institution_url)
context["protocol_handler_url"] = "proctortrackapp://?handler={}".format(handler)
```

The handler is a base64-encoded JSON containing the `institution_url` (LMS home page URL). This is what tells the ET2 app where to open when launched.

**3d. Template selection:**
```python
# get_template_names()
if self.test.is_exam_browser_first_approach:
    if self.test.institution.enable_et_proctortrack_app_2pt0:
        return "itests/proctortrack/proctotrack_app_et_2pt0.html"
```

Student sees the **ET2 app download page** (`proctotrack_app_et_2pt0.html`) with:
- Download button for their OS
- "Open Proctortrack" button (protocol handler) for students who already have it installed

### Step 4: Student Downloads & Installs ET2 App

Student downloads the ET2 application:
- **Windows**: `.exe` installer from `ProctortrackET2.0` download location
- **macOS**: `.pkg` or `.zip` installer

After installation, student either:
- Clicks "Open Proctortrack" button on the download page → launches via `proctortrackapp://` protocol handler
- Opens the ET2 app directly

### Step 5: ET2 App Opens LMS in Its Built-in Browser

The ET2 app receives the `institution_url` from the protocol handler and opens the LMS home page in its **built-in Proctortrack browser**. The student is now browsing inside the ET2 app.

The user agent now contains **"Proctortrack"** (e.g., `Proctortrack/x.x.x`).

### Step 6: Student Navigates to Exam Again (Inside ET2 Browser)

Inside the ET2 app's browser, the student:
1. Logs into their LMS (if not already authenticated)
2. Navigates to the proctored exam assignment
3. Clicks "Go to Test" again

This time, `check_test_flow_by_user_agent()` returns `False` because `"Proctortrack" IS in user_agent_str`. So the serializer sets:

```python
next_step_url = reverse("best_practices_form_view", args=[test.uuid])
```

### Step 7: Best Practices Page (Inside ET2 Browser)

The `best_practices_form_view` runs. At the top, there's an ET2 browser check:

```python
# app/itests/views.py line ~3287
if "Proctortrack" in request.META.get("HTTP_USER_AGENT", ""):
    if institution.enable_et_proctortrack_app_2pt0 and test.config.view_app_config.test_delivery_mode in ["external", "embedded_launch_url"]:
        return HttpResponseRedirect(reverse("browser_et2pt0_wrong_entry", ...))
```

Since `test_delivery_mode == "exam_browser_first"` (NOT "external" or "embedded_launch_url"), this check **passes through** — student proceeds normally to best practices page.

A test session is created (or reused) via `TestSessionOptimizer`, and `session_flow_type` is set to `ET2_APP`.

### Step 8: Student Clicks "Next" → Download Page

From `best_practices_new.html`, the "Next" button links to `download_desktop_monitor` with the session UUID.

### Step 9: DownloadPageView — Redirect to Initializing Page

**File**: `app/downloads/views.py` → `DownloadPageView.get()` (line ~285)

This is the critical BFA redirect. In the `get()` method, **before** any template selection:

```python
if (
    self.testsession.test.institution.enable_et_proctortrack_app_2pt0
    and self.testsession.test.is_exam_browser_first_approach
):
    client_app_version = get_app_version_from_user_agent(request, "Proctortrack")
    is_update_required = check_app_version(self.testsession.test, client_app_version)
    context = self.get_context_data(**kwargs)
    handler = context["et2pt0_handler"]
    if self.testsession.test.institution.enabled_firestore:
        et_application_firebase_setup(self.testsession)
    if is_update_required:
        redirect_url = reverse("et_2pt0_version_error") + "?handler=" + handler
        return HttpResponseRedirect(redirect_url)
    redirect_url = reverse("et_2pt0_initializing") + "?handler=" + handler
    return HttpResponseRedirect(redirect_url)
```

What happens:
1. Checks if the ET2 app version is up-to-date (from user agent)
2. If **update required** → redirect to version error page
3. If **version OK** → redirect to **initializing page** (`et_2pt0_initializing`)
4. The `handler` parameter is a base64-encoded JSON with `access_token`, `session_uuid`, `server_url`, `test_delivery_mode`, etc.

The student **never sees a download page** at this point — they are already inside the ET2 app, so the page immediately redirects to the initializing handler.

### Step 10: ET2 App Initializing → System Checks → ID Verification → Exam

The ET2 app's initializing page (`browser_et2pt0_handler.html`) passes the handler data to the app's native layer. From here the ET2 app takes over:

1. **System checks** — webcam, mic, screen, RAM, processes, monitors
2. **Identity verification** — face scan, photo ID scan (per test configuration)
3. **Active proctoring session** — webcam recording, screen recording, process monitoring
4. **Exam delivery** — the LMS exam continues running in the ET2 app's built-in browser
5. **Session end** → upload data → post-processing

---

## 4. Flow Diagram

```
Student in Chrome Browser
        │
        │ clicks "Go to Test" on LMS
        ▼
┌─ check_test_flow_by_user_agent() ────────────────────────────┐
│  is_exam_browser_first_approach = True                        │
│  "Proctortrack" NOT in user_agent                             │
│  → Returns True                                               │
│  → next_step_url = proctortrack_browser_view                  │
└───────────┬───────────────────────────────────────────────────┘
            ▼
┌─ ProctortrackBrowserview ────────────────────────────────────┐
│  ET2 enabled + BFA test                                       │
│  → Find ET2 build (ProctortrackET2.0)                         │
│  → Template: proctotrack_app_et_2pt0.html                     │
│  → Shows: Download ET2 App button + "Open Proctortrack"       │
│  → Protocol handler: proctortrackapp://?handler=<base64>      │
└───────────┬───────────────────────────────────────────────────┘
            │ Student downloads/installs ET2 app
            │ Clicks "Open Proctortrack"
            ▼
┌─ ET2 App Opens ──────────────────────────────────────────────┐
│  Decodes handler → gets institution_url                       │
│  Opens LMS in built-in Proctortrack browser                   │
│  User agent now contains "Proctortrack/x.x.x"                │
└───────────┬───────────────────────────────────────────────────┘
            │ Student navigates to exam, clicks "Go to Test"
            ▼
┌─ check_test_flow_by_user_agent() ────────────────────────────┐
│  "Proctortrack" IS in user_agent → Returns False              │
│  → next_step_url = best_practices_form_view                   │
└───────────┬───────────────────────────────────────────────────┘
            ▼
┌─ best_practices_form_view ───────────────────────────────────┐
│  ET2 browser wrong entry check: test_delivery_mode is         │
│  "exam_browser_first" (not external/embedded) → PASS          │
│  Create TestSession (session_flow_type = ET2_APP)             │
│  Render best_practices_new.html                               │
└───────────┬───────────────────────────────────────────────────┘
            │ Student clicks "Next"
            ▼
┌─ DownloadPageView.get() ─────────────────────────────────────┐
│  enable_et_proctortrack_app_2pt0 = True                       │
│  is_exam_browser_first_approach = True                        │
│  → Skip download page entirely                                │
│  → Check app version from user agent                          │
│  → Redirect to et_2pt0_initializing?handler=<base64>          │
└───────────┬───────────────────────────────────────────────────┘
            ▼
┌─ ET2 App Native Flow ────────────────────────────────────────┐
│  1. System checks (webcam, mic, RAM, processes, monitors)     │
│  2. Identity verification (face, photo ID)                    │
│  3. Active proctoring session starts                          │
│  4. Exam runs in ET2 app's browser (LMS exam)                 │
│  5. Session ends → data upload → post-processing              │
└───────────────────────────────────────────────────────────────┘
```

---

## 5. Key Differences: BFA vs ET2 App Only

| Aspect | ET2 BFA | ET2 App Only |
|--------|---------|--------------|
| `test_delivery_mode` | `exam_browser_first` | `external` or `embedded_launch_url` or default |
| Student starts in | Chrome browser | Chrome browser |
| First redirect | `proctortrack_browser_view` (app download) | `best_practices_form_view` (best practices) |
| Student must re-enter from app browser | **Yes** — reopens LMS inside ET2 browser | **No** — download happens on download page |
| Download page at DownloadPageView | **Skipped** — redirects to initializing | Shows `download_et2pt0.html` |
| Exam rendered in | ET2 app's built-in browser | External browser or embedded in app |
| Protocol handler | `proctortrackapp://?handler=<bfa_handler>` | `proctortrackapp://?handler=<app_flow_handler>` |

---

## 6. ET2 Browser Wrong Entry Guard

If a student is inside the ET2 browser but the test has `test_delivery_mode` as `external` or `embedded_launch_url` (not BFA), the system blocks them:

```python
# app/itests/views.py → best_practices_form_view
if "Proctortrack" in request.META.get("HTTP_USER_AGENT", ""):
    if institution.enable_et_proctortrack_app_2pt0 and test.config.view_app_config.test_delivery_mode in ["external", "embedded_launch_url"]:
        return HttpResponseRedirect(reverse("browser_et2pt0_wrong_entry", ...))
```

This prevents students from accidentally entering the wrong flow through the ET2 browser for non-BFA tests.

---

## 7. Waffle Switches & Config Fields

| Setting | Value Required | Where |
|---------|---------------|-------|
| `{id}_enable_et_proctortrack_app_2pt0` | **True** | Waffle switch on Institution |
| `test_delivery_mode` | `"exam_browser_first"` | `ViewAppConfiguration` on TestConfig |
| `{id}_enabled_firestore` | True (recommended) | Waffle switch — enables Firebase setup |

---

## 8. Key Code Files

| File | Relevance |
|------|-----------|
| `app/itests/utils.py` → `check_test_flow_by_user_agent()` | Decides if student needs app redirect (missing Proctortrack in UA) |
| `app/itests/views.py` → `ProctortrackBrowserview` | ET2 app download page, build resolution, protocol handler |
| `app/itests/views.py` → `ProctortrackBrowserview.get_template_names()` | Template selection: `proctotrack_app_et_2pt0.html` for ET2+BFA |
| `app/itests/views.py` → `best_practices_form_view()` | ET2 wrong entry guard, session creation |
| `app/downloads/views.py` → `DownloadPageView.get()` | BFA redirect to initializing page (lines 285-299) |
| `app/browser/utils.py` → `create_et2pt0_protocol_handler_bfa_flow()` | Creates base64-encoded BFA handler with institution_url |
| `app/browser/utils.py` → `create_et2pt0_protocol_handler_app_flow()` | Creates base64-encoded app flow handler with session details |
| `app/itests/models.py` → `Test.is_exam_browser_first_approach` | Property checking `test_delivery_mode == "exam_browser_first"` |
| `app/institutions/models.py` → `Institution.enable_et_proctortrack_app_2pt0` | Waffle switch property |

---

## 13. BFA/ProctorTA — "Send Email to Students" Popup (LMS Only)

When an instructor enables proctoring (turns ON a config toggle) for a test that has `test_delivery_mode = exam_browser_first` (BFA) or `proctoring_level = 5` (ProctorTA Level 5), a **popup appears** asking "Send email to students?". If instructor clicks yes, emails are sent to **all students in the LMS course roster** — not just students registered in Proctortrack.

### Why This Exists

In LMS flows, the student list comes from the **LMS roster API**. Students may not have registered in Proctortrack yet. This email notifies all roster students that they need to download the Proctortrack app for their exam.

**This does NOT apply to Hosted flow** (`lms_name != "hosted"`).

### Trigger

**File**: `app/api/resources.py`, line ~8607 (`UpdateConfigDataView`)

```python
send_bfa_email_to_nonhosted_lms_students = (
    self.course_id
    and self.test.is_exam_browser_first_approach
    and config_data.get("send_email", None)
)

if send_bfa_email_to_nonhosted_lms_students and self.lms_name != "hosted":
    self.send_bfa_emails_if_proctoring_is_on_for_nonhosted_lms(self.course_id)
```

Also, for ProctorTA Level 5/6, magic key is regenerated:
```python
if self.test.proctoring_level.name in ["5", "6"]:
    set_encrypted_configuration_using_magic_key(self.test)
```

### LMS-Specific Roster Fetch

The `send_bfa_emails_if_proctoring_is_on_for_nonhosted_lms()` method fetches students from each LMS roster differently:

| LMS | Roster Source | Method |
|-----|--------------|--------|
| Canvas | `api_get_students_from_course()` | Canvas Enrollments API + submission check (`send_bfa_email_to_test_specific_user`) |
| D2L | `get_course_enrollments_d2l()` | D2L Valence Enrollments API (user_type="Student") |
| Sakai (LTI 1.3) | Cache: `sakai_course_roaster_{inst}_{course}_{user}` | NRPS roster cached from LTI 1.3 launch |
| Moodle | `get_course_users_moodle()` → `get_course_students_moodle()` | Moodle Web Service API |
| Blackboard | `get_course_users()` → `get_course_students_blackboard_rest()` | Blackboard REST API |

### Email Function

All LMS types call the same email function: `send_email_to_ta_student(first_name, email, test)`

### Flow Diagram

```
Instructor enables proctoring on a BFA/Level5 test
    │
    ▼
UpdateConfigDataView.put()
    │
    ├── Config updated
    ├── Level 5/6? → set_encrypted_configuration_using_magic_key()
    │
    ├── is_exam_browser_first AND send_email = True AND not hosted?
    │       │
    │       ▼
    │   send_bfa_emails_if_proctoring_is_on_for_nonhosted_lms()
    │       │
    │       ├── Canvas → fetch roster + submissions → email each student
    │       ├── D2L → fetch enrollments → email each student
    │       ├── Sakai (1.3) → read cached NRPS roster → email each student
    │       ├── Moodle → fetch course users → email each student
    │       └── Blackboard → fetch course users → email each student
    │
    └── Response: 200 OK
```
