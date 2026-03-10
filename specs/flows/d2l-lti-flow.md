# D2L (Brightspace) LTI Integration Flow

---

## 1. Overview

D2L Brightspace integration supports both **LTI 1.1** and **LTI 1.3** launches. A key difference from Canvas is D2L's authentication model — it uses the **D2L Valence API** (app_id + app_key based) instead of standard OAuth2 for API access. Each instructor must authenticate individually to generate a user context for D2L API calls.

---

## 2. Client Onboarding

Same as Canvas: CSM tool creates `LTIApplication` with `_d2l` suffix in name → signals auto-create institution + course + configs.

**Name convention**: `clientname_d2l` → `LTIApplication.get_lms_type()` returns `"D2L"`.

**D2L-specific LTIApplication fields**:
- `api_access_token` — stores `app_id###app_key` (D2L Valence application credentials)
- `api_access_url` — D2L instance hostname (e.g., `myschool.brightspace.com`)

---

## 3. LTI Launch URLs

| Version | URL | Handler |
|---------|-----|---------|
| LTI 1.1 | `POST /lti/d2llaunch/` | `D2LLaunchView` |
| LTI 1.3 | `POST /lti/new/d2llaunch/` | `D2LLTI1P3LaunchView` |
| D2L Auth | `GET /lti/d2lauth/` | `D2LAuthRedirect` |

---

## 4. LTI Launch Flow

### 4.1 LTI 1.1 — `D2LLaunchView.post()`

**File**: `app/lti/views.py`, line ~4043

1. `self.authenticate()` — calls parent `LTILaunchView.authenticate()` which validates OAuth, creates/gets user, sets LTIProfile
2. Stores LTI POST data in session: `course_id`, `lms_course_id`, `d2l_version`
3. **Instructor path**:
   - Checks if `api_access_token` exists on LTIProfile
   - If not → redirect to `d2l_auth_redirect` (D2L Valence authentication)
   - If exists → validates with `d2l_has_api_token_access_to_course()` → if invalid → re-auth
   - If valid → `launch_instructor()` → redirect to `home` (Instructor Dashboard)
4. **Student path**:
   - Special handling for Queen University: fetches legal/preferred names via D2L Names API
   - Checks if student is in Proctortrack browser (ET2 redirect)
   - Redirects to `test_list_new` (student test list view)

### 4.2 LTI 1.3 — `D2LLTI1P3LaunchView.post()`

**File**: `app/lti/views.py`, line ~3011

Same flow as LTI 1.1 with these differences:
- Uses `pre_authentication_checks()` from `LTI1P3LaunchView` (JWT validation, `pylti1p3`)
- Finds LTIApplication by `lti1p3_client_id`
- Parses D2L roles via IMS URN role format (splits on `#`)
- Stores `lti1p3launch = True` in session (used by `D2LAuthRedirect` to know which launch view to redirect back to)

### 4.3 GET Handler (Return from Auth or Student Test Selection)

Both `D2LLaunchView.get()` and `D2LLTI1P3LaunchView.get()`:
- For **instructors**: if `api_access_token` not set → error; otherwise → `launch_instructor()`
- For **students**: if `testid` in query params → `launch_student_individual_test()` → takes student directly to exam flow

---

## 5. D2L Valence API Authentication

Unlike Canvas (OAuth2), D2L uses the **Valence SDK** (`d2lvalence` Python package) for API authentication.

### 5.1 `D2LAuthRedirect` View

**File**: `app/lti/views.py`, line ~4217
**URL**: `GET /lti/d2lauth/`

**Step 1: Initial redirect** (no `x_a` in query params):
```python
api_access_token = request.user.lti_profile.institution.lms.api_access_token
[app_id, app_key] = api_access_token.split("###")
app_context = d2lauth.fashion_app_context(app_id=app_id, app_key=app_key)
url = app_context.create_url_for_authentication(
    host=institution.lms.api_access_url,
    client_app_url=app_url
)
```
- Splits `app_id###app_key` from LTIApplication's `api_access_token`
- Creates D2L app context using `d2lvalence.auth`
- Generates authentication URL → redirects instructor to D2L login

**Step 2: Callback** (`x_a` in query params):
```python
request.user.lti_profile.api_access_token = "https://www.verificient.com?" + request.GET.urlencode()
request.user.lti_profile.save()
if request.session.get("lti1p3launch", False):
    return redirect("new_launch_d2l")   # LTI 1.3 launch view
return redirect("launch_d2l")           # LTI 1.1 launch view
```
- D2L redirects back with `x_a` and `x_b` tokens in URL
- Stores the full callback URL as `api_access_token` on LTIProfile
- Redirects back to the appropriate launch view (GET handler)

### 5.2 Generating User Context for API Calls

```python
# app/lti/d2l.py
def generate_user_context_d2l(lti_profile):
    api_token = lti_profile.institution.lms.api_access_token
    [app_id, app_key] = api_token.split("###")
    ac = auth.fashion_app_context(app_id=app_id, app_key=app_key)
    return ac.create_user_context(
        result_uri=lti_profile.api_access_token,
        host=lti_profile.institution.lms.api_access_url,
        encrypt_requests=True
    )
```

The user context (`uc`) is used to sign all subsequent D2L API requests.

---

## 6. Test Fetching from D2L

### 6.1 Quiz API

**File**: `app/lti/d2l.py` → `get_quizes_d2l()`

Two modes based on D2L version:

**New API** (version >= 10.4.10, always True now):
```python
response = get_course_quizes(uc, course_id, ver="1.28")
quizzes = response["Objects"]
# Handles pagination via response["Next"]
```
- Uses D2L Quiz API: `/d2l/api/le/{version}/quizzes/` with pagination
- Returns quiz objects with `QuizId`, `Name`, `Password`, `StartDate`, `EndDate`, `IsActive`

**Old API** (legacy, content-module based):
- Uses `get_content_root_modules()` → iterates module structure → `get_content_topic()` → filters URLs containing "quiz"

### 6.2 Test Sync for Instructor Dashboard

**File**: `app/lti/d2l.py` → `get_external_tests_d2l()`

1. `generate_user_context_d2l(lti_profile)` — creates API user context
2. `get_quizes_d2l(uc, course_id, is_new_api_available)` — fetches quizzes from D2L
3. For each quiz: `create_test_if_needed()` — creates/updates local Test + ExternalTestMapping
4. Syncs `StartDate`, `EndDate`, `Password` (access code), `IsActive` (published status)
5. If quiz is proctored but has no password → sets `display_enable_proctoring_modal = True`

### 6.3 Background Fetch via Celery

Same `update_blackboard_test` Celery task is used for D2L:
```python
if lms_type in ["CANVAS", "D2L"] and not cached_result:
    update_blackboard_test.apply_async([request.user.id, lms_course_id, local_tz.zone])
```
Cache key: `{institution_name}-{course_id}_d2l_last_fetched` (12 hours)

### 6.4 Student-Side Quiz Refresh

`D2LLaunchView.get_updated_quizzes()` / `D2LLTI1P3LaunchView.get_updated_quizzes()`:
- Before showing student test list, fetches fresh quiz parameters from D2L
- Calls `refresh_quiz_parameters()` (`app/lti/d2l.py`) to update dates, access codes, publish status

---

## 7. Student Flow in D2L

1. Student clicks Proctortrack in D2L course navigation
2. LTI launch → `D2LLaunchView/D2LLTI1P3LaunchView.post()` → student role detected
3. Special handling: Queen University students → fetch legal names via D2L Names API
4. Redirect to `test_list_new` → student sees proctored tests for the course
5. Student clicks a test → `GET /lti/d2llaunch/?testid=...` → `launch_student_individual_test()`
6. Creates test if needed, sets student's active test → `direct_user_to_next_url()` → standard proctoring flow

### 7.1 D2L Names API

For certain institutions (e.g., Queen University), D2L legal names are fetched to match ID verification:
```python
route = "/d2l/api/lp/1.24/users/{}/names".format(user_id)
```
Requires a special `d2l_names_api_user` with "Distinguish Preferred Names from Legal Names" permission.

---

## 8. D2L-Specific Features

| Feature | Implementation |
|---------|---------------|
| **Copy Configurations** | Course-level config copy available for D2L course designers |
| **Manual Test Creation** | `manual_external_test_creation` — instructors can manually add tests |
| **Quiz Password Sync** | D2L quiz passwords synced as Proctortrack access codes |
| **Proctoring Misconfiguration Modal** | Shown when quiz is proctored but has no password in D2L |
| **Test Date Sync** | `StartDate`/`EndDate` from D2L mapped to `ExternalTestMapping.start_datetime/end_datetime` |
| **Published Status** | `IsActive` from D2L quiz maps to `Test.is_published` |
| **Roster API** | `using_roster_api = True` for D2L — fetches enrolled students via D2L API |

---

## 9. Key Code Files

| File | Class/Function | Role |
|------|---------------|------|
| `app/lti/views.py` | `D2LLaunchView` | LTI 1.1 launch handler |
| `app/lti/views.py` | `D2LLTI1P3LaunchView` | LTI 1.3 launch handler |
| `app/lti/views.py` | `D2LAuthRedirect` | D2L Valence authentication |
| `app/lti/d2l.py` | `generate_user_context_d2l()` | Creates D2L API user context |
| `app/lti/d2l.py` | `get_quizes_d2l()` | Fetches quizzes from D2L API |
| `app/lti/d2l.py` | `get_external_tests_d2l()` | Full test sync for dashboard |
| `app/lti/d2l.py` | `refresh_quiz_parameters()` | Updates quiz dates/password/status |
| `app/lti/d2l.py` | `get_users_legal_and_preferred_names()` | D2L Names API for legal names |
| `app/lti/d2l.py` | `d2l_has_api_token_access_to_course()` | Validates D2L user context |
| `app/lti/d2l.py` | `register_new_lti_tool_link()` | Registers proctoring link in D2L course |
| `app/lti/external_urls.py` | URL patterns | `/lti/d2llaunch/`, `/lti/new/d2llaunch/`, `/lti/d2lauth/` |
| `app/dashboards/helper.py` | `get_external_tests_json()` → D2L branch | `get_external_tests_d2l_new()` call |

---

## 12. Student Exam Entry — `direct_user_to_next_url()` (Common for All LMS)

For all LMS types (Canvas, D2L, Blackboard, Sakai, Moodle), when a student selects a specific test to attempt, the flow **always** passes through `direct_user_to_next_url()` before reaching `best_practices_form_view`. This is the critical routing function.

**File**: `app/lti/views.py`, line ~1830

### 12.1 How D2L Students Reach This Function

After the D2L launch view authenticates the student and shows them the test list page, the student clicks "Go to Test" which triggers a `GET` request with `?testid=<uuid>` to the `LTILaunchView.get()`:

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

### 12.2 What `direct_user_to_next_url()` Does — Step by Step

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

### 12.3 Flow Diagram

```
D2L Student clicks "Go to Test"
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

## 13. D2L-Specific Student Test List API — `D2LTestListView`

D2L is the **only LMS** that has its own separate test list API view for the student dashboard. All other LMS types (Canvas, Blackboard, Sakai, Moodle, Hosted) use the generic `TestListView`.

**File**: `app/api/resources.py`, line ~9259

```python
class D2LTestListView(APIView):
    authentication_classes = (SessionAuthentication,)
    permission_classes = [And(IsAuthenticated, IsStudent)]
```

**API URL**: `v-1/d2l/test/list/`

### 13.1 Why D2L Has a Separate View

`D2LTestListView` does extra work before returning the test list:
- Calls `get_updated_quizzes()` which fetches latest quiz data from D2L Valence API
- Updates `ExternalTestMapping` with current dates, access codes, and publish status from D2L
- This ensures test list is always in sync with D2L even if instructor changed quiz settings in D2L

### 13.2 Comparison

| LMS | Student Test List View | Reason |
|-----|----------------------|--------|
| **D2L** | `D2LTestListView` (custom) | Syncs quiz data from D2L Valence API before showing list |
| Canvas | `TestListView` (generic) | Uses standard `ExternalTestMapping` |
| Blackboard | `TestListView` (generic) | Uses standard `ExternalTestMapping` |
| Sakai | `TestListView` (generic) | Uses standard `ExternalTestMapping` |
| Moodle | `TestListView` (generic) | Uses standard `ExternalTestMapping` |
| Hosted | `TestListView` (generic) | Uses `TestRegistration` (no external mapping) |
