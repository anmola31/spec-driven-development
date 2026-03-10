# Blackboard LTI Integration Flow

---

## 1. Overview

Blackboard integration supports both **LTI 1.1** (legacy Blackboard Learn) and **LTI 1.3** (Blackboard REST/Ultra). There are actually two Blackboard variants in the codebase:

| LMS Type | Constant | API Style | Current Status |
|----------|----------|-----------|---------------|
| `BLACKBOARD` | `LTIApplication.BLACKBOARD` | SOAP/PHP-based (`bb-ws/`) | Legacy |
| `BLACKBOARD_REST` | `LTIApplication.BLACKBOARD_REST` | REST API (`blackboard_rest.py`) | Active |

Most current Blackboard clients use `BLACKBOARD_REST`.

---

## 2. Client Onboarding

CSM tool creates `LTIApplication` with `_blackboard` suffix → `get_lms_type()` returns `"BLACKBOARD"` or `"BLACKBOARD_REST"`.

**Blackboard REST-specific fields**:
- `oauth2_client_id` — Blackboard REST API application key (stored as `BB_REST_KEY`)
- `oauth2_client_secret` — Blackboard REST API application secret (stored as `BB_REST_SECRET`)
- `api_access_url` — Blackboard instance URL

---

## 3. LTI Launch URLs

| Version | URL | Handler |
|---------|-----|---------|
| LTI 1.1 | `POST /lti/blackboard/` | `launch_blackboard()` |
| LTI 1.3 | `POST /lti/new/blackboard/` | `BlackboardLTI1P3LaunchView` |
| API Config | `GET /lti/api/blackboard/` | `BlackboardApiFormView` |

---

## 4. LTI 1.1 Launch — `launch_blackboard()`

**File**: `app/lti/views.py`, line ~544

Unlike Canvas/D2L, Blackboard's LTI 1.1 launch uses a separate function (not `LTILaunchView`):

1. **POST handling**: Saves `request.POST` in session as `blackboard_post_data` (for page refresh support)
2. **GET handling**: Restores POST data from session (student refresh scenario)
3. **Role extraction**: Parses roles from URN format — `urn:lti:role:ims/lis/Instructor` → `Instructor`
4. **Course ID**: Extracted from `launch_presentation_return_url` query parameter
5. **LTI App lookup**: `LTIApplication.objects.get(consumer_key=...)`
6. **User creation**: `launch_lti(request, create_user_only=True)` — creates user without full launch

**Instructor path**:
- `launch_lti(request)` — full LTI launch → instructor dashboard

**Student path**:
- VeriPass checks (session-based and standard)
- Builds test list from `ExternalTestMapping` filtered by `course_id`
- Shows `edx_n_blackboard_choose_new.html` or `dashboard_student_new.html` template
- Student clicks test → standard proctoring flow

### 4.1 Blackboard Student Test List

For students, the view builds a test list context with:
- `is_start_button_disabled` — based on `start_datetime`/`end_datetime` comparison
- `is_test_expired` — checks if test has passed its end date
- `extended_config` — per-student date extensions
- Test URL: `{api_access_url}/webapps/assessment/take/launchAssessment.jsp?course_id=...&content_id=...`

---

## 5. LTI 1.3 Launch — `BlackboardLTI1P3LaunchView`

**File**: `app/lti/views.py`, line ~2957

Simpler than Canvas/D2L:

1. `self.authenticate()` — JWT validation, user creation via `LTI1P3LaunchView`
2. Blackboard roles parsed: splits on `#` for `/membership#Instructor` format
3. Stores session data: `course_id`, `lms_course_id`, `course_name`, `lti1p3launch`

**Instructor**: Direct redirect to `home` (Instructor Dashboard) — no API auth needed for LTI 1.3

**Student**:
- VeriPass checks
- Renders `dashboard_student_new.html` with test list

---

## 6. Blackboard REST API Authentication

**File**: `app/lti/bb_auth.py` → `AuthToken` class

Blackboard REST API uses OAuth2 client credentials grant:

```python
class AuthToken:
    def __init__(self, URL, BB_REST_KEY, BB_REST_SECRET, lti_app, auto_fetch_token=True):
        # Stored BB_REST_KEY, BB_REST_SECRET in
        # LTIApplication.oauth2_client_id, LTIApplication.oauth2_client_secret
```

- Uses `oauth2_client_id` and `oauth2_client_secret` from `LTIApplication`
- Token is cached in Redis to avoid re-fetching
- API calls to: `{api_access_url}/learn/api/public/v1/...`

---

## 7. Test Fetching from Blackboard REST

**File**: `app/lti/blackboard_rest.py`

### 7.1 Content Hierarchy

Blackboard REST uses a content hierarchy (folders → items):

```python
def get_contents_from_course(lti_app, course_id):
    content_items = _get_top_contents_from_course(lti_app, course_id)
    # Recursively fetches children of folders
    contents_with_children = [c for c in content_items if c.get("hasChildren", False)]
    while contents_with_children:
        results = _get_contents_children(lti_app, course_id, content_item["id"])
        ...
```

### 7.2 Test Identification

Tests are identified by content handler type:
```python
TEST_CONTENT_TYPE = "resource/x-bb-asmt-test-link"

def get_tests_from_course(lti_app, course_id):
    content_items = get_contents_from_course(lti_app, course_id)
    return [ci for ci in content_items
            if ci["contentHandler"]["id"] == TEST_CONTENT_TYPE]
```

### 7.3 Full Test Sync

`get_blackboard_rest_external_tests_json()`:
1. Gets course details for Ultra vs Classic detection
2. Fetches all test content items
3. For each test: `create_test_if_needed()` with callback URL
4. Ultra courses: uses `test["links"][0]["href"]` for callback
5. Classic courses: constructs URL from content path

### 7.4 Background Fetch

Same `update_blackboard_test` Celery task — originally named for Blackboard, now used for Canvas and D2L too.
Cache key: `{institution_name}-{course_id}_blackboard_last_fetched`

---

## 8. Legacy Blackboard SOAP API

**File**: `app/lti/blackboard.py`

For legacy `BLACKBOARD` type (not REST):
- Uses PHP scripts in `app/lti/bb-ws/` directory
- `register_tool_credentials()` — verifies SOAP connection using shared secret
- `test_api_credentials()` — validates SSL and SOAP connectivity

This is mostly deprecated in favor of Blackboard REST.

---

## 9. Blackboard-Specific Features

| Feature | Implementation |
|---------|---------------|
| **Manual Test Creation** | Supported — "Manually Add Tests" button on dashboard |
| **Ultra vs Classic** | `ultraStatus` in course details determines URL format |
| **Course Restriction** | Some institutions have hardcoded allowed course IDs |
| **Roster API** | Available when `institution.roster_api_available` is True |
| **POST Data Persistence** | `blackboard_post_data` stored in session for page refresh |
| **`update_blackboard_test`** | Named after Blackboard but used by all LMS types |

---

## 10. Key Code Files

| File | Class/Function | Role |
|------|---------------|------|
| `app/lti/views.py` | `launch_blackboard()` | LTI 1.1 launch handler |
| `app/lti/views.py` | `BlackboardLTI1P3LaunchView` | LTI 1.3 launch handler |
| `app/lti/views.py` | `BlackboardApiFormView` | API credential configuration |
| `app/lti/blackboard_rest.py` | `get_blackboard_rest_external_tests_json()` | REST API test fetch |
| `app/lti/blackboard_rest.py` | `get_tests_from_course()` | Filter test content items |
| `app/lti/blackboard_rest.py` | `get_contents_from_course()` | Recursive content hierarchy fetch |
| `app/lti/blackboard.py` | `register_tool_credentials()` | Legacy SOAP API validation |
| `app/lti/bb_auth.py` | `AuthToken` | Blackboard REST OAuth2 token management |
| `app/lti/external_urls.py` | URL patterns | `/lti/blackboard/`, `/lti/new/blackboard/` |
| `app/testsessions/tasks.py` | `update_blackboard_test()` | Background test fetch Celery task |

---

## 11. Student Exam Entry — `direct_user_to_next_url()` (Common for All LMS)

For all LMS types (Canvas, D2L, Blackboard, Sakai, Moodle), when a student selects a specific test to attempt, the flow **always** passes through `direct_user_to_next_url()` before reaching `best_practices_form_view`. This is the critical routing function.

**File**: `app/lti/views.py`, line ~1830

### 11.1 How Blackboard Students Reach This Function

After the Blackboard launch view authenticates the student and shows them the test list page, the student clicks "Go to Test" which triggers a `GET` request with `?testid=<uuid>` to the `LTILaunchView.get()`:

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
Blackboard Student clicks "Go to Test"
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
