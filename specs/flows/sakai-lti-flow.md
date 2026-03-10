# Sakai LTI Integration Flow

---

## 1. Overview

Sakai integration supports both **LTI 1.1** and **LTI 1.3** launches. Sakai is simpler than Canvas/D2L because it does **not** have its own quiz API — tests are **manually created** by instructors or created via LTI launch data. The Sakai flow also handles other LMS platforms that use a similar launch pattern: **Populi**, **Buzz**, **NeoLMS**, and **Jenzabar**.

---

## 2. Client Onboarding

CSM tool creates `LTIApplication` with `_sakai` suffix → `get_lms_type()` returns `"SAKAI"`.

Also supports other LMS types that route through the same Sakai launch:
- Jenzabar — uses `tool_consumer_info_product_family_code` to distinguish role format
- Populi, Buzz, NeoLMS — treated as Sakai-like

---

## 3. LTI Launch URLs

| Version | URL | Handler |
|---------|-----|---------|
| LTI 1.1 | `POST /lti/sakai/` | `launch_sakai()` |
| LTI 1.3 | `POST /lti/new/sakai/` | `SakaiLTI1P3LaunchView` |

---

## 4. LTI 1.1 Launch — `launch_sakai()`

**File**: `app/lti/views.py`, line ~791

### 4.1 POST Flow (Initial Launch)

1. **GET fallback**: If GET request, restores from `sakai_post_data` in session (page refresh support)
2. **Privacy consent**: If institution requires privacy consent and student hasn't consented:
   - Shows `privacy_note.html` template
   - Student must accept before `launch_lti()` creates the user
3. **Role detection**:
   ```python
   lms_type = request.POST.get("tool_consumer_info_product_family_code", "")
   if lms_type.lower() in ["sakai", "populi", "buzz", "neolms.com"]:
       role = role.split(",")[0]         # Sakai sends comma-separated roles
   else:
       role = role.split("/")[-1]        # Jenzabar uses URN format
   ```
4. **Course ID**: `request.POST.get("context_id")`

**Instructor path**:
- Sets `sakai_course_id` in session
- `launch_lti(request)` → full launch → redirect to `home` (Instructor Dashboard)

**Student path**:
- `launch_lti(request, privacy_consent, create_user_only=True)` — creates user
- If user not created (privacy consent needed) → shows privacy note page
- Checks for Proctortrack browser (ET2 redirect)
- VeriPass checks
- Shows `dashboard_student_new.html` with test list context

### 4.2 Sakai Session Data

Sakai-specific session variables:
```python
request.session["sakai_course_id"] = course_id
request.session["sakai_launch_url"] = request.path
request.session["sakai_post_data"] = request.POST
request.session["course_name"] = request.POST.get("context_title")
```

### 4.3 Instructor Role Switching

Sakai stores all POST data in session so instructor can "View as Student":
```python
request.session["sakai_post_data"] = request.POST
```
When instructor clicks "View as Student", the stored POST data is reused.

---

## 5. LTI 1.3 Launch — `SakaiLTI1P3LaunchView`

**File**: `app/lti/views.py`, line ~2876

1. `self.authenticate()` — JWT validation via `LTI1P3LaunchView`
2. Stores session data: `course_id`, `lms_course_id`, `sakai_course_id`, `context_title`, `course_name`, `lti1p3launch`

**Instructor path**:
- **Roster fetch via NRPS** (Names and Role Provisioning Service):
  ```python
  students_details_from_roaster = self.message_launch.get_nrps().get_members()
  cache.set(key, students_details_from_roaster, 60 * 60)
  ```
  - LTI 1.3's NRPS provides student enrollment data without separate API
  - Cached for 1 hour with key: `sakai_course_roaster_{institution_id}_{course_id}_{user_id}`
- Redirect to `home` (Instructor Dashboard)

**Student path**:
- Proctortrack browser check (ET2 redirect)
- VeriPass checks (session-based and standard)
- Renders `dashboard_student_new.html` with test list

---

## 6. Test Management in Sakai

### 6.1 No Quiz API — Manual Test Creation

Unlike Canvas/D2L, Sakai has **no quiz API**. Tests are created through:

1. **LTI launch data** — when a test_id is passed in the LTI launch POST
2. **Manual creation** — instructor uses "Manually Add Tests" button on dashboard

The "Manually Add Tests" button appears for Sakai:
```html
<!-- instructor_dashboard_20.html -->
<li ng-if="lms_type == 'BLACKBOARD' || lms_type == 'SAKAI' || lms_type == 'EDX' ... || manual_test_creation">
    <a ng-href="{{ manual_add_test_url }}?lms_course_id={{ lms_course_id }}">
        <i class="fa fa-plus-circle"></i> Manually Add Tests
    </a>
</li>
```

### 6.2 Test Data Source

`get_external_tests_sakai()` (`app/lti/sakai.py`) fetches tests from the **local database only**:

```python
def get_external_tests_sakai(course_id, institution, instructor):
    custom_course_id = "{}-{}".format(institution, course_id)
    tests = Test.objects.filter(reference_data__custom_course_id=custom_course_id)
    for test in tests:
        test_details = {
            "name": test.name,
            "access_code": test.reference_data.test_access_code,
            "magic_key": test.magic_key,
            "is_exam_browser_first_approach": test.is_exam_browser_first_approach,
            "is_proctorta_test": True if test.proctoring_level.name in ["5", "6"] else False,
            ...
        }
        test.instructors.add(instructor)
```

No external API calls — all test data is in Proctortrack's database.

### 6.3 Sakai-Specific Test Properties

The Sakai serializer includes properties not typically shown for other LMS:
- `magic_key` — for ProctorTA Level 5 tests
- `is_exam_browser_first_approach` — BFA flag
- `is_proctorta_test` — Level 5/6 indicator

### 6.4 Access Code Handling

For Sakai, access codes can have a special format:
```python
# app/students/views.py — PluginLaunchPageView
context["access_code"] = (
    ts.test.reference_data.test_access_code.split("##")[-1]
    if ts.test.institution.get_lms_type().lower() == "sakai"
    else ts.test.reference_data.test_access_code
)
```
Sakai access codes may contain `##` separator — only the part after `##` is shown to students.

---

## 7. Roster / Student List

### 7.1 LTI 1.3 — NRPS

For Sakai LTI 1.3, student roster is fetched via the **Names and Role Provisioning Service** (NRPS):
```python
students_details_from_roaster = self.message_launch.get_nrps().get_members()
```
This is cached in Redis for 1 hour and used by the instructor dashboard to show enrolled students.

### 7.2 LTI 1.1 — No API

For Sakai LTI 1.1, there's no roster API. Student list is built from students who have actually launched Proctortrack (local data only).

---

## 8. Privacy Consent

Sakai uniquely supports a **privacy consent flow**:

```python
if app.institutions.last().requires_privacy_consent and not privacy_consent and settings.ANY_IN_STUDENT_ROLES(roles):
    request.session["sakai_post_data"] = request.POST.dict()
    request.session["http_referer"] = request.META.get("HTTP_REFERER", None)
    return False  # launch_lti returns False → triggers privacy note page
```

If the institution requires privacy consent:
1. Student first sees `privacy_note.html`
2. Student accepts → form posts back with `sakai_post_data`
3. `launch_sakai()` calls `launch_lti(request, privacy_consent=True)` → creates user

---

## 9. Compatible LMS Platforms

The Sakai launch handler also serves as a generic handler for:

| LMS | `tool_consumer_info_product_family_code` | Role Format |
|-----|----------------------------------------|-------------|
| Sakai | `sakai` | Comma-separated (`Instructor,Admin`) |
| Populi | `populi` | Comma-separated |
| Buzz | `buzz` | Comma-separated |
| NeoLMS | `neolms.com` | Comma-separated |
| Jenzabar | Other | URN format (`urn:lti:role:ims/lis/Instructor`) |

The `lms_type` is stored in session for Jenzabar:
```python
request.session["lms_type"] = request.POST.get("tool_consumer_info_product_family_code", "").lower()
```

---

## 10. Key Code Files

| File | Class/Function | Role |
|------|---------------|------|
| `app/lti/views.py` | `launch_sakai()` | LTI 1.1 launch handler |
| `app/lti/views.py` | `SakaiLTI1P3LaunchView` | LTI 1.3 launch handler with NRPS roster |
| `app/lti/sakai.py` | `get_external_tests_sakai()` | Local DB test list (no API) |
| `app/lti/sakai.py` | `get_external_tests_sakai_json()` | Serialized version for dashboard |
| `app/lti/views.py` | `ManualAddTestView` | Manual test creation form |
| `app/lti/external_urls.py` | URL patterns | `/lti/sakai/`, `/lti/new/sakai/` |
| `app/dashboards/helper.py` | `get_external_tests_json()` → Sakai branch | Uses `get_external_tests_sakai()` |
| `ui/templates/dashboards/instructor_dashboard_20.html` | Template | Shows "Manually Add Tests" for Sakai |

---

## 11. Student Exam Entry — `direct_user_to_next_url()` (Common for All LMS)

For all LMS types (Canvas, D2L, Blackboard, Sakai, Moodle), when a student selects a specific test to attempt, the flow **always** passes through `direct_user_to_next_url()` before reaching `best_practices_form_view`. This is the critical routing function.

**File**: `app/lti/views.py`, line ~1830

### 11.1 How Sakai Students Reach This Function

After the Sakai launch view authenticates the student and shows them the student dashboard, the student clicks a test which triggers a `GET` request with `?testid=<uuid>` to the `LTILaunchView.get()`:

```python
class LTILaunchView(View, metaclass=ABCMeta):
    def get(self, request):
        if "testid" in request.GET:
            return self.launch_student_individual_test(request, request.GET.get("testid"))

    def launch_student_individual_test(self, request, testid):
        test = Test.objects.get(uuid=testid)
        lti_profile = LTIProfile.objects.get(user=request.user)
        return direct_user_to_next_url(request, test, test, lti_profile.institution)
```

### 11.2 What `direct_user_to_next_url()` Does — Step by Step

**Step 1: Date Validation**
- If test has `start_datetime` in the future (and no student extension) → "Oops, too early" error
- If test has `end_datetime` in the past (and no student extension) → "This test is expired" error
- Checks `StudentExtendedConfig` for per-student date extensions

**Step 2: Onboarding Check**
- If test is an onboarding test → `best_practices_form_view` (or `proctortrack_browser_view` if BFA/ProctorTA)
- If test requires onboarding but student not approved → shows error message

**Step 3: User-Agent Based Flow Decision**
```python
if check_test_flow_by_user_agent(test, request):
    return HttpResponseRedirect(reverse("proctortrack_browser_view", kwargs={"test_uuid": test.uuid}))
```
- If student is already in Proctortrack browser (ET2/BFA) or ProctorTA → redirect to `proctortrack_browser_view`

**Step 4: Default — Best Practices Page**
```python
return HttpResponseRedirect(reverse("best_practices_form_view", args=(next_scheduled_test.uuid,)))
```
- All other cases → student goes to `best_practices_form_view` where the Plugin vs App Download decision happens

### 11.3 Flow Diagram

```
Sakai Student clicks test
        │
        ▼
GET /lti/?testid=<uuid>
        │
        ▼
launch_student_individual_test()
        │
        ▼
direct_user_to_next_url()
        │
        ├── Date check failed? → "Too early" / "Expired" error
        │
        ├── Is onboarding test?
        │       ├── BFA/ProctorTA user-agent? → proctortrack_browser_view
        │       └── Otherwise → best_practices_form_view
        │
        ├── Requires onboarding but not approved? → Error message
        │
        ├── check_test_flow_by_user_agent()?
        │       └── Yes (ET2/ProctorTA browser) → proctortrack_browser_view
        │
        └── Default → best_practices_form_view
                        │
                        ▼
                (Plugin vs App Download decision)
```

---

## 12. Sakai — Manual Test Creation (Default Behavior)

Sakai does **not** support roster API (in LTI 1.1), so by default `manual_external_test_creation = True` is set for Sakai institutions.

**File**: `app/institutions/models.py`, line ~53 (Institution creation signal)

```python
if "sakai" in kwargs["lms_institution_id"]:
    institution.manual_external_test_creation = True
```

### 12.1 ManualAddTestView

**File**: `app/lti/views.py`, line ~4259

Instructors use the "Add Test Manually" form to create tests. For Sakai, a special form is used:

```python
def get_form_class(self):
    institution = self.get_institution()
    if institution.lms.get_lms_type() == "SAKAI":
        return forms.ManualAddTestSakaiForm
    elif institution.lms.get_lms_type() == "EDX":
        return forms.ManualAddTestEdxForm
    return forms.ManualAddTestForm
```

### 12.2 Sakai Form Fields (`ManualAddTestSakaiForm`)

**File**: `app/lti/forms.py`, line ~162

| Field | Description |
|-------|-------------|
| `test_name` | Name of the test |
| `course_id` | Pre-filled from session (readonly) |
| `test_callback_url` | URL students are redirected to after proctoring starts — instructor puts the LMS quiz URL here |
| `passcode` | Access code for the test (max 6 chars) |
| `start_at` | Quiz visibility start time |
| `end_at` | Quiz visibility end time |
| `username` | Username student enters to start test (Sakai-specific, max 6 chars) |
| `password` | Password student enters to start test (max 6 chars) |
| `is_onboarding` | Whether this is an onboarding test |

### 12.3 How It Works

```
Instructor in Sakai LMS
    │
    ├── Creates quiz in Sakai
    ├── Gets the quiz URL (callback URL)
    │
    ▼
Proctortrack Instructor Dashboard
    │
    ├── Clicks "Add Test Manually"
    ├── Fills ManualAddTestSakaiForm (test name, callback URL, dates, access code)
    ├── Submits form
    │
    ▼
ManualAddTestView.form_valid()
    │
    ├── Creates Test + ExternalTestMapping
    ├── Sets test.is_manually_created = True
    └── Redirects to instructor dashboard
```

### 12.4 Manual Test Creation for Other LMS

For other LMS types (Canvas, D2L, Blackboard, Moodle), manual test creation is **not default**. It requires enabling:

**Field**: `Institution.manual_external_test_creation` (default: `False`)

When set to `True`, the "Add Test Manually" button appears on the instructor dashboard:

```python
# app/dashboards/views.py (NewDashboardView context)
"manual_test_creation": institution.manual_external_test_creation,
```

This can be enabled via CSM Tool.
