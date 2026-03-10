# ProctorTA Flow — Teaching Assistant Proctoring

---

## 1. Overview

ProctorTA is a separate proctoring application designed for teaching-assistant-led proctoring. The student flow starts similarly to ET2 BFA — student in Chrome gets redirected to download the ProctorTA app from `ProctortrackBrowserview`. But after that, the flows diverge completely.

**Level 5 (ProctorTA Lite)** is fundamentally different from every other flow in the system: after the app is installed, the **entire exam runs without a single backend API call**. No session creation, no best practices page, no download page, nothing. The ProctorTA app reads the pre-encrypted test configuration directly from Firestore and handles everything locally.

**Level 6 (ProctorTA Pro) is outdated** and no longer actively used. It followed a more traditional flow (best practices → download page → app flow) with backend API calls.

---

## 2. Proctoring Levels

| Level | Name | Status | Backend API Calls During Session |
|-------|------|--------|----------------------------------|
| **5** | ProctorTA Lite | **Active** | **Zero** — fully Firestore-driven |
| **6** | ProctorTA Pro | **Outdated** | Yes — traditional backend flow |

A test is identified as a ProctorTA test by its proctoring level:

```python
# app/itests/models.py
@property
def is_proctorta_test(self):
    if self.proctoring_level.name in ["5", "6"]:
        return True
    return False
```

---

## 3. What Happens When a Test Is Marked as Level 5 (ProctorTA Lite)

When a test's proctoring level is set to 5 (via admin dashboard, super admin, or CSM tool), the following chain executes **at configuration time** — NOT at exam time:

### 3a. Configuration Auto-Setup

```python
# app/itests/models.py → Test.save()
if self.proctoring_level.name == "5":
    self.config.view_app_config.set_proctor_ta_lite_pt_level_configuration()
    self.institution.create_proctor_ta_lite_flow_switches()
```

`set_proctor_ta_lite_pt_level_configuration()` (`app/configurations/models.py`) sets a specific config profile:
- `is_webcam_not_required = True`
- `is_face_scan_required = False`
- `is_photo_id_required = False`
- `is_room_scan_required = False`
- `capture_desktop_screenshot = False`
- `is_live_plugin_required = False`
- `is_copy_paste_disabled = True`
- `is_new_app_design_enabled = True`
- `is_app_uninstall_allowed = True`
- `in_app_proctor_chat_enabled = False`
- `is_extra_data_capture_enabled = False`
- Various other ProctorTA-specific settings

### 3b. Waffle Switches

`create_proctor_ta_lite_flow_switches()` (`app/institutions/models.py`) enables:

| Switch | Value |
|--------|-------|
| `{id}_plugin_launch_page_20` | True |
| `{id}_using_unified_plugin` | True |
| `{id}_new_plugin_detector_flow` | True |

### 3c. Magic Key Generation

```python
# app/itests/models.py → Test.save()
if self.pk and self.proctoring_level.name in ["5", "6"] and not self.magic_key:
    self.create_magic_key()
    set_encrypted_configuration_using_magic_key(self)
```

The **magic key** is an AES encryption key derived from the cluster name and test ID:

```python
def create_magic_key(self):
    key = "{}#{}".format(settings.CLUSTER_NAME, self.id)
    magic_key = key.encode("utf-8")  # padded to 32 bytes
    self.magic_key = b64encode(magic_key).decode("utf-8")
    self.save()
```

### 3d. Encrypted Configuration → Firestore

`set_encrypted_configuration_using_magic_key()` (`app/itests/views.py` line ~6783) is the most important function in the ProctorTA architecture. It:

1. **Serializes the entire test configuration** — `TestConfig`, `ViewAppConfiguration`, whitelist URLs, blacklisted apps, whitelist apps, CV configurations, test callback URL, access code, LMS home URL, proctoring level, etc.
2. **Adds ProctorTA-specific electron config** — firebase settings, VM guard, chunk URL microservice, watermarking, idle time detection, crash reporting, supplementary materials, survey link, GA analytics, etc.
3. **Encrypts everything** using the magic key via AES encryption (`encrypt_json_data_using_magic_key()`)
4. **Stores the encrypted blob in Firestore** under `configuration/{test_id}`

```python
encrypted_configuration = test.config.encrypt_json_data_using_magic_key(dict(data), test.magic_key)
store_encrypted_configuration_in_firestore(test, encrypted_configuration)
```

Firestore document:
```
collection: "configuration"
document:   "{test_id}"
fields: {
    configuration: <AES_encrypted_blob>,
    created_at:    <timestamp>
}
```

### 3e. ProctorTA App Build Assignment

`set_proctorta_app()` (`app/itests/utils.py`) assigns a ProctorTA-specific Electron build to the test:
- Looks for `ViewAppBuildConfig` with `type="Electron app"` and `update_file_name__icontains="ProctorTA"`
- Creates a `TestViewAppBuildConfig` linking this build to the test

> **This entire setup happens at configuration time, NOT at exam time.** By the time a student attempts the exam, everything is already in Firestore. Any config change (whitelist URL added, blacklist app updated, etc.) triggers `set_encrypted_configuration_using_magic_key()` again to re-encrypt and update Firestore.

---

## 4. Complete Level 5 (ProctorTA Lite) Student Flow

### Step 1: Student Opens Exam from LMS (Chrome Browser)

Student clicks "Go to Test". The serializer calls `check_test_flow_by_user_agent()`:

```python
# app/itests/utils.py
def check_test_flow_by_user_agent(test, request):
    user_agent_str = request.META.get("HTTP_USER_AGENT", "")
    is_proctorta_required_but_missing = (
        test.is_proctorta_test and "ProctorTA" not in user_agent_str
    )
    return is_proctorta_required_but_missing and not chrome_os_exception
```

Since `is_proctorta_test = True` (level 5) and "ProctorTA" is NOT in the user agent:
```python
next_step_url = reverse("proctortrack_browser_view", kwargs={"test_uuid": test.uuid})
```

Student is redirected to `proctortrack_browser_view`.

### Step 2: ProctortrackBrowserview — ProctorTA App Download Page

**File**: `app/itests/views.py` → `ProctortrackBrowserview.get()`

For Level 5, the build resolution specifically filters for ProctorTA builds:

```python
if test and test.proctoring_level.name == '5':
    app_build_config = self.get_latest_build(test.testviewappbuildconfig_set.filter(
        is_active=True,
        view_app_build_config__type=ViewAppBuildConfig.ELECTRON_VERSION,
        view_app_build_config__update_file_name__icontains="ProctorTA",
    ))
    if not app_build_config:
        app_build_config = self.get_latest_build(InstitutionViewAppBuildConfig.objects.filter(
            institution=institution, is_active=True,
            view_app_build_config__type=ViewAppBuildConfig.ELECTRON_VERSION,
            view_app_build_config__update_file_name__icontains="ProctorTA",
        ))
```

Note: `update_file_name__icontains="ProctorTA"` ensures the ProctorTA build is selected, not ET1 or ET2.

**Template**: `proctortrack_browser_suite.html`

Student sees the ProctorTA app download page with download button for their OS.

### Step 3: Student Downloads & Installs ProctorTA App

Student downloads the ProctorTA application and installs it. ProctorTA is a completely separate Electron app — it has its own user agent identifier ("ProctorTA").

### Step 4: ProctorTA App Takes Over — ZERO Backend Interaction

**This is where Level 5 diverges from every other flow.** After installing, the ProctorTA app:

1. **Reads the encrypted configuration from Firestore** (`configuration/{test_id}`)
2. **Decrypts it using the magic key**
3. **Has the complete test configuration locally** — test callback URL, whitelist URLs, blacklisted apps, lockdown settings, time limits, LMS URL, everything
4. **Runs the entire proctoring session client-side**:
   - System checks (per config)
   - App lockdown enforcement (blacklist/whitelist apps, copy-paste disabled)
   - Opens the exam URL (from `test_callback_url` in the decrypted config)
   - Records proctoring data
   - Uploads data directly to cloud storage
5. **Session ends**

**No session creation on the backend. No best practices page. No download page. No API calls. Nothing.**

The ProctorTA app is completely self-sufficient for Level 5 — the encrypted Firestore document contains everything it needs.

---

## 5. Level 6 (ProctorTA Pro) — Outdated

Level 6 followed a more traditional flow with backend API calls:

1. Student downloads ProctorTA app from `ProctortrackBrowserview` (same as Level 5)
2. App opens LMS in its browser → student navigates back to exam
3. `check_test_flow_by_user_agent()` passes ("ProctorTA" in UA) → goes to `best_practices_form_view`
4. Session creation via `TestSessionOptimizer`
5. Best practices page → "Next" → `DownloadPageView` → `download_5.0.html`
6. App continues with system checks, identity verification, proctoring

Level 6 had additional features over Level 5:
- `attempts_allowed = 5` (limited attempts)
- `use_fb_presence_api_et = True` (real-time Firebase presence)
- `is_supplementary_material_required` support
- Pro-specific configuration via `set_proctor_ta_pro_configuration()`

**Level 6 is no longer actively used.**

---

## 6. The Magic Key Architecture — Why Zero API Calls for Level 5

```
┌─ At Configuration Time (Admin/Instructor) ───────────────────┐
│                                                               │
│  1. Test marked as Level 5                                    │
│  2. set_proctor_ta_lite_pt_level_configuration()              │
│     → Configures lightweight proctoring defaults              │
│  3. create_proctor_ta_lite_flow_switches()                    │
│     → Enables required waffle switches                        │
│  4. create_magic_key()                                        │
│     → magic_key = base64(CLUSTER_NAME#TEST_ID)                │
│  5. set_encrypted_configuration_using_magic_key(test)          │
│     → Serialize: TestConfig + ViewAppConfig + electron config  │
│     → Include: whitelist URLs, blacklist apps, callback URL,  │
│       LMS home URL, CV configs, firebase settings, etc.       │
│     → Encrypt with AES using magic_key                        │
│     → Store in Firestore: configuration/{test_id}             │
│  6. set_proctorta_app(test)                                   │
│     → Assign ProctorTA Electron build to test                 │
│                                                               │
│  ⚡ Any config change → re-encrypt → Firestore update          │
│                                                               │
└───────────────────────────────────────────────────────────────┘


┌─ At Exam Time (Student) ─────────────────────────────────────┐
│                                                               │
│  Only backend interaction:                                    │
│   → proctortrack_browser_view (to show download page)         │
│                                                               │
│  After app is installed — ZERO backend:                       │
│   → Firestore read: configuration/{test_id}                   │
│   → Decrypt with magic key                                    │
│   → Complete config available locally                         │
│   → Proctoring runs entirely client-side                      │
│   → Data uploaded directly to cloud storage                   │
│                                                               │
└───────────────────────────────────────────────────────────────┘
```

---

## 7. Level 5 vs Level 6 vs ET2 BFA — Comparison

| Aspect | ProctorTA Lite (L5) | ProctorTA Pro (L6) - Outdated | ET2 BFA |
|--------|-------------------|-------------------------------|---------|
| User agent key | `"ProctorTA"` | `"ProctorTA"` | `"Proctortrack"` |
| Session creation on backend | **No** | Yes | Yes |
| Best practices page | **No** | Yes | Yes |
| Download page after best practices | **No** | Yes (`download_5.0.html`) | Yes (redirects to initializing) |
| Backend API calls during exam | **Zero** | Normal API calls | Normal API calls |
| Config delivery | Encrypted in Firestore | Encrypted in Firestore + APIs | Real-time from backend APIs |
| Webcam required | No | Configurable | Per config |
| Face/ID scan | Disabled | Configurable | Per config |
| Firebase presence API | No | Yes | Per config |
| Max attempts | Default (15) | 5 | Per config |

---

## 8. Config Changes Trigger Firestore Re-encryption

Every place in the codebase that modifies a ProctorTA test's config calls `set_encrypted_configuration_using_magic_key()` to keep Firestore in sync:

- Whitelist URL added/removed → re-encrypt
- Blacklist app added/removed → re-encrypt
- ViewAppConfig toggle changed → re-encrypt
- Any config update via super admin / CSM tool / instructor dashboard → re-encrypt

This is enforced by checks like:
```python
if test.proctoring_level.name in ["5", "6"]:
    set_encrypted_configuration_using_magic_key(test)
```

These checks appear in: `app/api/resources.py`, `app/super_admin/apis/resources.py`, `app/csm_tool/apis/resources.py`, `app/itests/apis/resources.py`, and `app/super_admin/apis/serializers.py`.

---

## 9. Flow Diagram

```
Student in Chrome Browser
        │
        │ clicks "Go to Test"
        ▼
┌─ check_test_flow_by_user_agent() ────────────────────────────┐
│  is_proctorta_test = True (level 5)                           │
│  "ProctorTA" NOT in user_agent                                │
│  → Returns True → redirect to proctortrack_browser_view       │
└───────────┬───────────────────────────────────────────────────┘
            ▼
┌─ ProctortrackBrowserview ────────────────────────────────────┐
│  Level 5 detected                                             │
│  → Find ProctorTA build (update_file_name contains "ProctorTA")│
│  → Template: proctortrack_browser_suite.html                  │
│  → Shows: Download ProctorTA App button                       │
└───────────┬───────────────────────────────────────────────────┘
            │ Student downloads & installs ProctorTA app
            ▼
┌─ ProctorTA App (Level 5) ────────────────────────────────────┐
│  ┌────────────────────────────────────────────────────────┐   │
│  │  NO backend calls from this point onwards              │   │
│  └────────────────────────────────────────────────────────┘   │
│                                                               │
│  1. Read Firestore: configuration/{test_id}                   │
│  2. Decrypt with magic key                                    │
│  3. All test config available locally:                        │
│     - test_callback_url (exam URL)                            │
│     - whitelist/blacklist apps                                │
│     - lockdown settings                                       │
│     - time limits                                             │
│     - LMS home URL                                            │
│     - CV configurations                                       │
│     - Everything needed to run the session                    │
│  4. App lockdown enforcement                                  │
│  5. Opens exam URL                                            │
│  6. Records proctoring data                                   │
│  7. Uploads data directly to cloud storage                    │
│  8. Session ends                                              │
│                                                               │
└───────────────────────────────────────────────────────────────┘


─── Meanwhile, at configuration time: ───────────────────────

┌─ When test is set to Level 5 ────────────────────────────────┐
│  1. set_proctor_ta_lite_pt_level_configuration()              │
│  2. create_proctor_ta_lite_flow_switches()                    │
│  3. create_magic_key()                                        │
│  4. set_encrypted_configuration_using_magic_key(test)          │
│     → Full config serialized + encrypted + stored in Firestore│
│  5. set_proctorta_app(test) → assign ProctorTA build          │
│                                                               │
│  ⚡ Any config change → re-encrypt → Firestore update          │
└───────────────────────────────────────────────────────────────┘
```

---

## 10. Key Code Files

| File | Relevance |
|------|-----------|
| `app/itests/models.py` → `Test.is_proctorta_test` | Level 5/6 detection |
| `app/itests/models.py` → `Test.create_magic_key()` | Magic key generation |
| `app/itests/models.py` → `Test.save()` | Auto-triggers config setup + magic key on level change |
| `app/itests/views.py` → `set_encrypted_configuration_using_magic_key()` | Full config serialization, encryption, Firestore storage |
| `app/itests/views.py` → `ProctortrackBrowserview` | ProctorTA build resolution (filter by "ProctorTA") |
| `app/itests/utils.py` → `check_test_flow_by_user_agent()` | "ProctorTA" user agent detection |
| `app/itests/utils.py` → `set_proctorta_app()` | Assigns ProctorTA Electron build to test |
| `app/configurations/models.py` → `set_proctor_ta_lite_pt_level_configuration()` | Level 5 config preset |
| `app/configurations/models.py` → `set_proctor_ta_pro_configuration()` | Level 6 config preset (outdated) |
| `app/configurations/models.py` → `encrypt_json_data_using_magic_key()` | AES encryption of config data |
| `app/institutions/models.py` → `create_proctor_ta_lite_flow_switches()` | ProctorTA waffle switches |
| `app/iproctor/apps/firebase_utils.py` → `store_encrypted_configuration_in_firestore()` | Firestore write |

---

## 11. ProctorTA Level 5 — "Send Email to Students" Popup (LMS Only)

When an instructor enables proctoring on a Level 5 test where `test_delivery_mode = exam_browser_first`, the same BFA email popup logic applies. See **`et2-bfa-flow.md` Section 13** for full details.

**Key Points**:
- Popup asks instructor to "Send email to students"
- Emails go to **all students in LMS course roster** (not just Proctortrack-registered students)
- At the same time, `set_encrypted_configuration_using_magic_key(test)` is called to update Firestore config
- Does NOT apply to Hosted flow
- Supported for: Canvas, D2L, Sakai (LTI 1.3), Moodle, Blackboard
