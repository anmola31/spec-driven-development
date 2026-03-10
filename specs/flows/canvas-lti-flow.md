# Canvas LTI Integration Flow

---

## 1. Overview

Canvas is the most widely supported LMS integration in Proctortrack. The system supports both **LTI 1.1** (OAuth 1.0 signature-based) and **LTI 1.3** (OpenID Connect + JWT-based) launches. Both versions allow instructors and students to launch Proctortrack directly from Canvas course navigation or assignment links.

The Canvas flow covers:
1. **Client Onboarding** — CSM tool creates the `LTIApplication`, which triggers institution setup via signals
2. **Canvas Admin Setup** — Installing Proctortrack as an external tool in Canvas
3. **OAuth2 API Authorization** — Instructor grants Proctortrack access to Canvas APIs (quizzes, students)
4. **Instructor Dashboard** — Test fetch, roster sync, proctoring configuration
5. **Student Exam Flow** — Student launches test from Canvas, enters proctoring

---

## 2. Client Onboarding (Verificient Side)

### 2.1 CSM Tool — Creating the LTIApplication

**Endpoint**: `POST /csm_tool/api/client-onboarding/`
**View**: `ClientOnboardingView` (`app/csm_tool/apis/resources.py`)
**Serializer**: `ClientOnboardingSerializer` (`app/csm_tool/apis/serializers.py`)

The CSM (Customer Success Management) tool creates an `LTIApplication` record. The serializer accepts:

| Field | Purpose |
|-------|---------|
| `name` | Institution name — must end with `_canvas` (auto-appended if `lms_type=canvas`) |
| `consumer_key` | LTI 1.1 consumer key |
| `consumer_secret` | LTI 1.1 consumer secret |
| `lti1p3_client_id` | LTI 1.3 Client ID from Canvas Developer Key |
| `api_access_url` | Canvas API base URL (e.g., `https://myschool.instructure.com/api/v1/`) |
| `lms_home_page_url` | Canvas instance URL |
| `oauth2_client_id` | Canvas Developer Key ID for API access |
| `oauth2_client_secret` | Canvas Developer Key secret for API access |

**Name validation** (`validate_name`):
```python
lms_type = data["lms_type"].lower()
if lms_type not in name and lms_type != "api integration":
    name = name + "_" + lms_type
```
This ensures the name contains `_canvas`, which the system uses to identify the LMS type via `LTIApplication.get_lms_type()`.

### 2.2 Signal Chain — Automatic Institution Setup

When `LTIApplication` is saved, the `post_save` signal in `app/lti/signals.py` fires `create_institution_for_new_app()`, which:

1. Creates an `Institution` with the same name as the LTI app
2. Creates default waffle switches (ET1 app enabled by default)
3. Creates a default `Course` for the institution
4. Creates default `TestConfig` and `ViewAppConfiguration` for institution and course
5. Calls `enable_et_app()` to activate ET1 waffle switches

(See `specs/flows/client-onboarding-and-config-cascade.md` for full details.)

### 2.3 CSM Tool — Updating Settings

**Endpoint**: `GET/PATCH /csm_tool/api/client-onboarding/<institution_id>/`
**View**: `ClientOnboardingRetrieveUpdateView`

Used to update LTI credentials, API keys, and view computed fields like:
- `deployment_id` (from `LtiTool` if LTI 1.3)
- `issuer`, `key_set_url`, `auth_token_url`, `auth_login_url` (from `LtiTool`)
- `lti_version` (1.1 or 1.3 based on `lti1p3_client_id` presence)
- `lms_type` (derived from institution name suffix)

---

## 3. Canvas Admin Setup (Client Side)

### 3.1 LTI 1.1 Setup

The client (Canvas admin) follows these steps:

1. **Enable Proctortrack Developer Key**: Navigate to `Admin > Developer Keys > Inherited`, turn ON the Proctortrack key
2. **Add Proctortrack App to Course**:
   - Go to Course → Settings → Apps tab
   - Search for "Proctortrack" or click "+ Add App"
   - Enter the **Consumer Key** and **Consumer Secret** provided by Verificient
3. **Enable in Navigation**: Under the Navigation tab, drag Proctortrack to the top section and Save
4. **First Launch**: Click Proctortrack in course navigation → "Authorize" → Instructor Dashboard loads

**LTI 1.1 Launch URL**: `POST /lti/launch/` → handled by `launch_lti()` function

### 3.2 LTI 1.3 Setup

Two-part setup required:

#### Part 1: LTI Key Configuration

1. **Create LTI Developer Key**: `Admin > Developer Keys > + Developer Key > + LTI Key`
2. **Configure endpoints**:
   - **Redirect URIs**: `https://<server>/lti/new/canvas/`
   - **Target Link URI**: `https://<server>/lti/new/canvas/`
   - **OpenID Connect Initiation URL**: `https://<server>/lti/login/`
   - **Public JWK URL**: `https://<server>/lti/jwks/`
3. **LTI Advantage Services**: Enable required services (Names & Roles, Assignment & Grades)
4. **Additional Settings**:
   - Domain = server domain
   - Privacy Level = **Public** (required for `custom_canvas_user_id`)
   - Placement = **Course Navigation**
5. **Save** and **Turn ON** the key
6. **Install**: Go to Account Settings → Apps → View App Configurations → + App → By Client ID
7. **Share Deployment ID and Client ID** with Verificient team

#### Part 2: API Key for Canvas API Access

1. **Create API Developer Key**: `Admin > Developer Keys > + API Key`
2. **Redirect URI**: `https://<server>/lti/canvas/oauthredirect/`
3. **Turn ON** and share the **Application ID** and **Key** with Verificient

**LTI 1.3 Launch URL**: `POST /lti/new/canvas/` → handled by `CanvasLTI1P3LaunchView`

---

## 4. LTI Launch Flow — How It Works in Code

### 4.1 LTI 1.1 Launch (`launch_lti`)

**File**: `app/lti/views.py`, line ~1061
**URL**: `POST /lti/launch/`

When Canvas sends the LTI POST:

1. **OAuth validation**: `is_valid_lti_launch(request, app)` verifies the OAuth 1.0 signature
2. **Find LTIApplication**: `LTIApplication.objects.get(consumer_key=consumer_key_from_POST)`
3. **Extract LTI params**: user_id, email, first/last name, roles, test_id, course_id from POST body
4. **Canvas-specific**: Extracts `custom_canvas_user_id` (requires Privacy = Public)
5. **Get or create User**: Uses `canvas_user_id + institution` to find existing users
6. **Create LTIProfile**: Associates user with institution, stores `institution_user_id`
7. **Role-based routing**:

**Instructor path**:
- Extracts `custom_canvas_course_id` and `custom_canvas_api_domain` from POST
- Sets `app.api_access_url` if not already set
- Tests if API token is valid for this course (`test_canvas_with_course()`)
- If no valid token → redirects to `canvas_auth` (OAuth2 authorization)
- If valid → redirects to `home` (Instructor Dashboard)
- Stores `course_id` in session

**Student path**:
- If `test_id` available and not new canvas flow → `create_test_if_needed()` creates/gets the test
- Checks VeriPass requirements
- If `is_using_new_canvas_flow` (no test_id per quiz) → redirects to `canvas_student_dashboard`
- If test_id present → `direct_user_to_next_url()` → sends student to exam flow

### 4.2 LTI 1.3 Launch (`CanvasLTI1P3LaunchView`)

**File**: `app/lti/views.py`, line ~2706
**URL**: `POST /lti/new/canvas/`

1. **OIDC Login** (happens before POST):
   - Canvas calls `GET/POST /lti/login/` → `lti_login()` → `DjangoOIDCLogin.redirect(target_link_uri)`
   - Redirects back to Canvas for authentication
   
2. **Message Launch**:
   - Canvas POSTs JWT to `/lti/new/canvas/`
   - `pre_authentication_checks()`:
     - Creates `ExtendedDjangoMessageLaunch` using `pylti1p3` library
     - Extracts `launch_data` from JWT
     - Finds `LTIApplication` by `lti1p3_client_id` from JWT's `aud` claim
     - Parses Canvas roles into standardized format via `get_relevant_role_for_canavs()`
   - `authenticate()`: Creates/finds user, sets up LTIProfile (same as LTI 1.1)

3. **Canvas-specific post()**:
   - Stores session data: `course_id`, `lms_course_id`, `context_title`, `user_id`
   - Sets `lti1p3launch = True` in session
   - Routes to `launch_instructor()` or `launch_student()` based on role

4. **Instructor launch**:
   - Same API token check as LTI 1.1
   - If no token → `canvas_auth` / `canvas_auth_redirect`
   - Creates test if test_id present and not new canvas flow
   - Redirects to `home` (Instructor Dashboard)

5. **Student launch**:
   - Same VeriPass checks
   - Same new canvas flow vs direct test routing
   - If no test_id or new canvas flow → `canvas_student_dashboard`

### 4.3 OIDC & JWKS Endpoints

| Endpoint | Function | Purpose |
|----------|----------|---------|
| `POST/GET /lti/login/` | `lti_login()` | OIDC initiation — redirects to Canvas for auth |
| `GET /lti/jwks/` | `get_jwks()` | Returns Proctortrack's public JWK set for JWT verification |
| `POST /lti/new/canvas/` | `CanvasLTI1P3LaunchView.post()` | Receives and validates the LTI 1.3 launch JWT |

---

## 5. Canvas OAuth2 API Authorization

First-time instructors must authorize Proctortrack to access Canvas APIs. This is required for fetching quizzes/assignments and student rosters.

### 5.1 Authorization Flow

**Step 1: Check** — When instructor lands on dashboard, system checks if API token works for the course:
```python
result = test_canvas_with_course(lti_userprofile.get_api_access_token(), app.api_access_url, course_id)
if not result:
    next_url = "canvas_first_run"
```

**Step 2: Redirect** — If no valid token:
- If refresh token exists → `CanvasAuthRedirect` (try refresh first)
- If no refresh token → `CanvasAuth` (full OAuth2 flow)

**Step 3: CanvasAuth** (`app/lti/views.py`, line ~305):
- Builds Canvas OAuth2 authorization URL:
  ```
  https://<canvas_url>/login/oauth2/auth?client_id=...&response_type=code&state=...&redirect_uri=...
  ```
- Uses institution-specific `oauth2_client_id` and `oauth2_client_secret` (or defaults)
- If `enable_canvas_scopes` is True, sends specific API scopes

**Step 4: CanvasAuthRedirect** (`app/lti/views.py`, line ~212):
- Canvas redirects back with `code` parameter
- Exchanges code for `access_token` and `refresh_token`:
  ```
  POST <canvas_url>/login/oauth2/token
  ```
- Stores tokens on `LTIProfile`:
  - `lti_profile.api_access_token`
  - `lti_profile.api_refresh_token`
- Redirects to `home` (Instructor Dashboard)

### 5.2 Token Refresh

When the access token expires, `CanvasAuthRedirect` is called without a `code` parameter, triggering the refresh flow:
```python
response = requests.post(self.canvas_install_url + "/login/oauth2/token", data={
    "grant_type": "refresh_token",
    "client_id": self.client_id,
    "client_secret": self.client_secret,
    "refresh_token": self.lti_profile.api_refresh_token,
})
```

### 5.3 Canvas API Scopes

Defined in `CANVAS_API_SCOPES` (`app/lti/canvas.py`):
```
GET  /api/v1/courses/:id
GET  /api/v1/courses/:course_id/quizzes
GET  /api/v1/courses/:course_id/users
PUT  /api/v1/courses/:course_id/quizzes/:id
GET  /api/v1/courses/:course_id/assignments
POST /api/v1/courses/:course_id/assignments
GET  /api/v1/courses/:course_id/assignment_groups
POST /api/v1/courses/:course_id/assignment_groups
DELETE /api/v1/courses/:course_id/assignments/:id
GET  /api/v1/courses/:course_id/quizzes/:id
```

---

## 6. Instructor Dashboard

### 6.1 Dashboard View

**File**: `app/dashboards/views.py` → `InstructorDashboardView` (line ~750+)
**Template**: `ui/templates/dashboards/instructor_dashboard_20.html`
**URL**: `/home/` (name: `home`)

The template is an AngularJS SPA (`ng-app="instructorDashboardApp"`) that:
- Initializes with backend data passed via `ng-init` directives
- Shows exam list, onboarding status, student list, proctoring settings
- Provides buttons: Troubleshoot (Canvas), Sync Tests, Manually Add Tests, Data Export, etc.

### 6.2 Test Fetching — How Quizzes Are Synced from Canvas

There are two paths for fetching Canvas quizzes:

#### Path A: Automatic on Dashboard Load (Legacy)

When `instructor_dash_20` is NOT enabled or `is_fetch_internal_test_lms` is True:

1. Dashboard view calls `DashboardHelper.get_external_tests_json()` or `get_internal_lms_tests()`
2. For Canvas: calls `get_external_tests_canvas_new()` (`app/lti/canvas.py`, line ~817)
3. This function:
   - Gets the instructor's `api_access_token` from `LTIProfile`
   - Calls Canvas API: `GET /api/v1/courses/{course_id}/quizzes?per_page=200` via `get_quizzes_by_course()`
   - If course has `quizzes_next` enabled, also fetches assignments: `GET /api/v1/courses/{course_id}/assignments?per_page=200` and filters for `external_tool` submissions
   - For each quiz/assignment:
     - `create_test_if_needed()` — creates or finds the local `Test` + `ExternalTestMapping`
     - Sets start/end times from `unlock_at`/`lock_at`
     - Marks quiz type (classic quiz vs New Quizzes)
     - Syncs access codes
4. Returns serialized test list for the dashboard

#### Path B: Celery Background Task (When Data is Stale)

For `is_fetch_internal_test_lms` institutions, if cache is empty (no recent fetch):

1. `update_blackboard_test.apply_async([user_id, lms_course_id, local_tz])` is called
2. This Celery task (`app/testsessions/tasks.py`, line ~3787):
   - Creates a fake request with user session
   - Sets `lms_course_id` in session
   - Creates `DashboardHelper(request, lms_course_id)`
   - Calls `dash_helper.get_external_tests_json(institution, lms_type, "instructor")`
   - Sets cache key `{institution_name}-{course_id}_canvas_last_fetched` for 12 hours

#### Path C: Manual Refresh from UI

The instructor clicks the **"Sync Tests"** or **"Fetch Latest Tests"** button:

1. **Angular controller** `TroubleshootController.update_test_data()` calls:
   ```javascript
   fetchUpdatedTestDataResource.get({lms_course_id: backendData.lms_course_id})
   ```
2. This hits: `GET /api/v-1/externaltestdata/?fetch_updated_data&lms_course_id=...`
3. Backend view `GetExternalTestMappingData` calls `DashboardHelper.get_external_tests_json()` with `fetch_updated_data=True`

For Blackboard-type LMS flow, there's an additional step:
1. `fetch_blackboard_test()` first calls `UpdatedTestDataResource` → `GET /api/v-1/blackboardtestdata/`
2. This triggers `update_blackboard_test` Celery task
3. Then calls `fetchUpdatedTestDataResource` to get the updated list

### 6.3 Student Roster / Onboarding Status

The instructor dashboard shows student onboarding status:

- **Canvas/D2L**: `using_roster_api = True` → calls `GET /api/v-1/student_ob_list/` (`StudentListFromCourse`)
  - This uses the Canvas API to fetch enrolled students: `GET /api/v1/courses/{course_id}/users?enrollment_type=student`
  - Merges with local Proctortrack student data (onboarding status, session counts)

- **Other LMS**: `using_roster_api = False` → calls `GET /api/v-1/studentsobstatus/` (`StudentOBStatus`)
  - Uses only local Proctortrack data (students who have already launched Proctortrack)

### 6.4 Canvas-Specific Dashboard Features

| Feature | Implementation |
|---------|---------------|
| **Troubleshoot** button | `TroubleShootQuizzesFactory` → calls backend to check quiz configurations |
| **New Quizzes** toggle | Enables `quizzes_next` on the Course → fetches assignments-as-quizzes |
| **View as Student** | `change_role()` → switches instructor to student view |
| **Whitelist Courses** | For institutions with `is_proctortrack_restricted_at_course_level` |

---

## 7. Student Exam Flow in Canvas

### 7.1 Student Dashboard (New Canvas Flow)

If `is_using_new_canvas_flow` is True or no `test_id` is passed in the LTI launch:

1. Student lands on `CanvasStudentDashboardView` (`app/lti/views.py`, line ~1959)
2. Template: `itests/proctortrack/dashboard_student_new.html`
3. Shows all proctored tests for the course
4. Onboarding check: if `identity_pre_approval_mode == INSTITUTE_APPROVES_BASED_ON_BOARDING_QUIZ`, only shows onboarding test until approved

### 7.2 Direct Test Launch (Per-Quiz LTI Launch)

If `test_id` is present in the LTI launch data:

1. `create_test_if_needed()` creates/gets the local Test object
2. `direct_user_to_next_url()` routes the student:
   - Checks if student is in Proctortrack browser (ET2) → redirects accordingly
   - Otherwise → `best_practices_form_view` → standard proctoring flow (ET1/ET2/Plugin)

### 7.3 VeriPass Requirements

Before reaching the test list or exam, students may need to complete VeriPass identity verification:

1. **Session-based VeriPass**: `institution.is_session_based_veripass_flow` → checks `get_onboarding_status()`, redirects to veripass scan page if not approved
2. **Standard VeriPass**: `institution.requires_veripass` → checks `get_veripass_data`, shows veripass scan page if profile not approved

### 7.4 Cookie-based Test Identification

For Canvas new flow, when a student clicks a specific quiz that has Proctortrack enabled:
1. Canvas opens an iframe or new tab with the LTI launch
2. The `proctortrack_test_id` is set as a cookie
3. On LTI launch, the code reads this cookie:
   ```python
   proctortrack_test_id = request.COOKIES.get("proctortrack_test_id", None)
   if proctortrack_test_id:
       _test = Test.objects.get(id=proctortrack_test_id)
       test_id = _test.reference_data.custom_test_id
   ```

---

## 8. Canvas API Functions

**File**: `app/lti/canvas.py`

### 8.1 Core API Helper Functions

| Function | Canvas API Endpoint | Purpose |
|----------|-------------------|---------|
| `get_headers(api_access_token)` | — | Creates auth headers with Bearer token + User-Agent |
| `get_all_pages(url, headers)` | Any paginated endpoint | Handles Canvas pagination via Link headers |
| `course_details(api_token, base_url, course_id)` | `GET /courses/{id}` | Fetch course metadata |
| `get_course_features(api_token, base_url, course_id)` | `GET /courses/{id}/features/enabled` | Check if quizzes_next is enabled |
| `get_enrolled_students_count(api_token, base_url, course_id)` | `GET /courses/{id}/?include[]=total_students` | Get total student count |
| `test_api_token_valid(api_token, base_url)` | `GET /users/self/profile` | Verify token is valid |
| `test_api_token_has_access_to_course(api_token, base_url, course_id)` | `GET /courses/{id}` | Verify token has course access |

### 8.2 Quiz/Assignment Functions

| Function | Canvas API Endpoint | Purpose |
|----------|-------------------|---------|
| `get_quizzes_by_course(base_url, access_token, course_id)` | `GET /courses/{id}/quizzes?per_page=200` | Fetch all classic quizzes |
| `get_assignments_by_course(base_url, course_id, access_token)` | `GET /courses/{id}/assignments?per_page=200` | Fetch all assignments (for New Quizzes) |
| `api_get_tests_from_course(institution, profile, course_id, ...)` | Quizzes + Assignments | Fetch and merge classic quizzes and New Quizzes |
| `get_external_tests_canvas_new(request, course_id, ...)` | Multiple | Full test sync — fetch, create, merge, serialize |
| `api_get_quizzes(course_id, test_id, test_name, profile, institution)` | `GET /courses/{id}/quizzes?per_page=200` | Simple quiz fetch |

### 8.3 Quiz Modification Functions

| Function | Canvas API Endpoint | Purpose |
|----------|-------------------|---------|
| `add_access_code_to_canvas_quiz(...)` | `PUT /courses/{id}/quizzes/{id}` | Set access code + Proctortrack description on quiz |
| `remove_access_code_from_canvas_quiz(...)` | `PUT /courses/{id}/quizzes/{id}` + `DELETE assignments` | Remove proctoring from quiz |
| `get_assignments_for_test_canvas(...)` | `GET /courses/{id}/assignments` | Find assignment linked to a quiz |

### 8.4 Pagination

Canvas uses Link header pagination. `get_all_pages()` follows `rel="next"` links:
```python
def get_all_pages(url, headers):
    next_page = True
    content = []
    while next_page:
        response = requests.get(url, headers=headers)
        content.extend(response.json())
        link_headers = parse_link_header(response.headers["Link"])
        if "next" in link_headers:
            url = link_headers["next"]
        else:
            next_page = False
    return content
```

Canvas User-Agent requirement:
```python
CANVAS_USER_AGENT = "Proctortrack/1.0 (https://proctortrack.com/support/)"
```

---

## 9. Complete Flow Diagram

```
┌─────────────────────────────────────────────────────────────────────┐
│                    CANVAS LTI FLOW — COMPLETE                       │
└─────────────────────────────────────────────────────────────────────┘

                    ┌──────────────────────┐
                    │  CSM Tool creates     │
                    │  LTIApplication       │
                    │  (name: xyz_canvas)   │
                    └──────────┬───────────┘
                               │
                    signal: create_institution_for_new_app()
                               │
                    ┌──────────▼───────────┐
                    │  Institution created  │
                    │  + Default Course     │
                    │  + Default Configs    │
                    │  + ET1 Switches       │
                    └──────────┬───────────┘
                               │
                    Canvas Admin installs Proctortrack
                               │
              ┌────────────────┴────────────────┐
              │                                 │
         LTI 1.1                           LTI 1.3
    POST /lti/launch/              POST /lti/new/canvas/
              │                                 │
              │                    ┌────────────┘
              │                    │ OIDC: /lti/login/
              │                    │ JWKS: /lti/jwks/
              │                    └────────────┐
              │                                 │
              └────────────┬────────────────────┘
                           │
                  launch_lti() / CanvasLTI1P3LaunchView
                           │
            ┌──────────────┼──────────────┐
            │              │              │
       INSTRUCTOR      STUDENT       STUDENT
       (first time)    (with test_id) (no test_id / new flow)
            │              │              │
    CanvasAuth →      create_test →  canvas_student_
    OAuth2 flow       direct_user_   dashboard
            │         to_next_url        │
    CanvasAuthRedirect     │         shows test list
    (access_token saved)   │              │
            │              │         click "Go to Test"
            ▼              │              │
    ┌── Instructor ────────┘──────────────┘
    │   Dashboard          │
    │   (home)             │
    │                      │
    │  Angular SPA         │
    │  ┌─────────────────┐ │
    │  │ Quiz List       │ │
    │  │ Student List    │ │
    │  │ Sync Tests btn  │ │
    │  │ Troubleshoot    │ │
    │  └────────┬────────┘ │
    │           │          │
    │    "Sync Tests"      │
    │    click              │
    │           │          │
    │  GET externaltestdata│
    │    ?fetch_updated    │
    │           │          │
    │  Canvas API calls:   │
    │  GET /quizzes        │
    │  GET /assignments    │
    │           │          │
    │  create_test_if_     │
    │  needed() for each   │
    │  quiz                │
    └──────────────────────┘

                    STUDENT EXAM PATH
                           │
              ┌────────────┴────────────────┐
              │                             │
         has test_id                   new canvas flow
              │                             │
    best_practices_form_view        canvas_student_dashboard
              │                        (test list)
              │                             │
    ┌─────────┤                    click specific test
    │         │                             │
  Plugin   App Download          best_practices_form_view
  Flow     (ET1/ET2/BFA)                   │
    │         │                    (same as left)
    ▼         ▼                             │
  (see plugin-flow.md)              ┌───────┤
  (see et1/et2/bfa docs)           │       │
                                 Plugin  App Download
```

---

## 10. Key Code Files Reference

| File | Class/Function | Role |
|------|---------------|------|
| `app/lti/views.py` | `launch_lti()` | LTI 1.1 entry point |
| `app/lti/views.py` | `CanvasLTI1P3LaunchView` | LTI 1.3 entry point |
| `app/lti/views.py` | `LTI1P3LaunchView` | Abstract base for all LTI 1.3 launches |
| `app/lti/views.py` | `CanvasAuth` | OAuth2 authorization redirect to Canvas |
| `app/lti/views.py` | `CanvasAuthRedirect` | OAuth2 callback — stores tokens |
| `app/lti/views.py` | `CanvasStudentDashboardView` | Student test list for new Canvas flow |
| `app/lti/views.py` | `lti_login()` | OIDC initiation for LTI 1.3 |
| `app/lti/views.py` | `get_jwks()` | Public JWK set endpoint |
| `app/lti/canvas.py` | `get_external_tests_canvas_new()` | Full quiz sync from Canvas API |
| `app/lti/canvas.py` | `api_get_tests_from_course()` | Fetch quizzes + assignments from Canvas |
| `app/lti/canvas.py` | `get_quizzes_by_course()` | Fetch classic quizzes |
| `app/lti/canvas.py` | `get_assignments_by_course()` | Fetch assignments (New Quizzes) |
| `app/lti/canvas.py` | `add_access_code_to_canvas_quiz()` | Set proctoring on a quiz |
| `app/lti/utils.py` | `create_test_if_needed()` | Create/find local Test + ExternalTestMapping |
| `app/lti/utils.py` | `canvas_extract_course_id()` | Extract course ID from Canvas URL |
| `app/lti/utils.py` | `canvas_extract_api_domain()` | Extract API domain from Canvas URL |
| `app/lti/signals.py` | `create_institution_for_new_app()` | Auto-create institution on LTIApplication save |
| `app/lti/models.py` | `LTIApplication` | Core model — stores LTI credentials |
| `app/lti/models.py` | `LTIProfile` | Per-user model — stores API tokens, institution link |
| `app/lti/external_urls.py` | URL patterns | All LTI launch/auth URL routes |
| `app/dashboards/views.py` | `InstructorDashboardView` | Instructor dashboard view |
| `app/dashboards/helper.py` | `DashboardHelper` | Test fetch orchestration |
| `app/testsessions/tasks.py` | `update_blackboard_test()` | Celery task for background test fetch |
| `app/csm_tool/apis/serializers.py` | `ClientOnboardingSerializer` | CSM tool — LTIApplication creation |
| `app/csm_tool/apis/resources.py` | `ClientOnboardingView` | CSM tool — create endpoint |
| `app/csm_tool/apis/resources.py` | `ClientOnboardingRetrieveUpdateView` | CSM tool — update endpoint |
| `app/api/urls.py` | API URL patterns | `externaltestdata`, `blackboardtestdata`, `student_ob_list` |
| `ui/templates/dashboards/instructor_dashboard_20.html` | Template | AngularJS instructor dashboard |
| `ui/static/proctortrack/js/instructor_dashboard_lms/controllers.js` | Angular controllers | `QuizListController`, `TroubleshootController` |
| `ui/static/proctortrack/js/instructor_dashboard_lms/services.js` | Angular services | `fetchUpdatedTestDataResource`, `UpdatedTestDataResource`, `fetchTestByCelery` |

---

## 11. LTI 1.1 vs 1.3 Comparison

| Aspect | LTI 1.1 | LTI 1.3 |
|--------|---------|---------|
| **Authentication** | OAuth 1.0 signature | OpenID Connect + JWT |
| **Launch URL** | `/lti/launch/` | `/lti/new/canvas/` |
| **Handler** | `launch_lti()` function | `CanvasLTI1P3LaunchView` class |
| **Credentials** | `consumer_key` + `consumer_secret` | `client_id` + deployment via `LtiTool` model |
| **App Lookup** | `LTIApplication.objects.get(consumer_key=...)` | `LTIApplication.objects.get(lti1p3_client_id=...)` |
| **Role Parsing** | `role.split("/")[-1]` | `get_relevant_role_for_canavs()` on IMS URN roles |
| **OIDC Required** | No | Yes — `/lti/login/` initiates, Canvas authenticates |
| **JWKS Required** | No | Yes — `/lti/jwks/` serves public keys |
| **Security** | Shared secret (symmetric) | Public/private key (asymmetric) |
| **Canvas Setup** | Consumer key in App config | Developer Key + Client ID install |

---

## 12. Important Canvas-Specific Settings

| Setting / Switch | Location | Purpose |
|-----------------|----------|---------|
| `is_using_new_canvas_flow` | `Institution` property | Students see test list instead of direct quiz launch |
| `enable_published_feature` | `Institution` | Only sync published quizzes from Canvas |
| `quizzes_next` | `Course` model | Enable New Quizzes (assignments-based) support |
| `enable_canvas_scopes` | `Institution` | Send specific API scopes during OAuth |
| `autofetch_tests` | `Institution` | Auto-fetch tests on dashboard load |
| `is_fetch_internal_test_lms` | `Institution` | Use internal test mapping instead of API fetch |
| `instructor_dash_20` | `Institution` | Use v2.0 Angular dashboard template |
| `student_dash_20` | `Institution` | Use v2.0 student dashboard template |
| `supports_quizzes_next` | `Institution` | Enable New Quizzes toggle on dashboard |
| `roster_api_available` | `Institution` | Use Canvas API for student roster |

---

## 13. Canvas New Quizzes (quizzes_next) — Detailed

### 13.1 What Are New Quizzes?

Canvas has two quiz engines:
- **Classic Quizzes** — accessed via `/api/v1/courses/{id}/quizzes` endpoint, have their own quiz objects
- **New Quizzes (quizzes_next)** — powered by a separate LTI tool (Quizzes.Next), stored as **assignments** with `submission_types: ["external_tool"]`

Proctortrack needs special configuration to fetch New Quizzes because they don't appear in the classic quizzes API.

### 13.2 Configuration Requirements

For New Quizzes support, **three things must be configured**:

#### 1. `LTIApplication.quizzes_next_url` — Must Be Set

**Model**: `app/lti/models.py`
```python
quizzes_next_url = models.CharField(
    max_length=1024, null=True, blank=True,
    help_text="LTI url for quizzes_next. This will determine if canvas institution "
              "supports quizzes_next enabled assignments.",
)
```

This is the LTI URL of the Quizzes.Next tool on the client's Canvas instance. It is used to **identify** which assignments are New Quizzes by matching the `external_tool_tag_attributes.url` on assignments:

```python
# app/lti/canvas.py — api_get_tests_from_course()
for test in assignments:
    if test["submission_types"] == ["external_tool"]:
        if (
            test.get("external_tool_tag_attributes", None)
            and institution.lms.quizzes_next_url in test["external_tool_tag_attributes"]["url"]
        ):
            test["title"] = test["name"]
            test["quiz_type"] = "quizzes_next"
            quizzes_next_tests.append(test)
```

Without `quizzes_next_url` set on the `LTIApplication`, the system cannot distinguish New Quizzes assignments from regular assignments.

**Institution property check**:
```python
# app/institutions/models.py
@property
def supports_quizzes_next(self):
    return bool(self.lms.quizzes_next_url)
```

This property controls whether the **"New Quizzes"** toggle button appears on the instructor dashboard.

#### 2. `Course.quizzes_next` — Must Be True for the Course

**Model**: `app/courses/models.py`
```python
quizzes_next = models.BooleanField(default=False)
```

Even if `quizzes_next_url` is set on the LTI app, each **individual course** must have `quizzes_next = True` for New Quizzes to be fetched. This is toggled by the instructor from the dashboard via the "New Quizzes" button.

In the test fetch logic:
```python
# app/lti/canvas.py — get_external_tests_canvas_new()
if internal_course:
    quizzes_next = internal_course.quizzes_next

external_tests_json, link_header = api_get_tests_from_course(
    institution, lti_profile, course_id, request_url=request_url, quizzes_next=quizzes_next
)
```

If `quizzes_next` is False, `api_get_tests_from_course()` only fetches classic quizzes (not assignments).

#### 3. CSM Tool Field

`quizzes_next_url` is configurable via `ClientOnboardingSerializer`:
```python
quizzes_next_url = serializers.CharField(required=False, allow_null=True, allow_blank=True)
```

### 13.3 How New Quizzes Fetch Works

When `quizzes_next=True`:

1. Fetch **classic quizzes**: `GET /api/v1/courses/{id}/quizzes?per_page=200`
2. Fetch **all assignments**: `GET /api/v1/courses/{id}/assignments?per_page=200`
3. Filter assignments where:
   - `submission_types == ["external_tool"]` (it's an LTI assignment)
   - `external_tool_tag_attributes.url` contains `institution.lms.quizzes_next_url` (it's specifically a New Quizzes tool)
4. Mark matching assignments as `quiz_type = "quizzes_next"`
5. Merge classic quizzes + New Quizzes assignments into one list

### 13.4 New Quizzes vs Classic Quizzes — Differences in Processing

| Aspect | Classic Quiz | New Quiz |
|--------|-------------|----------|
| **API source** | `/quizzes` endpoint | `/assignments` endpoint |
| **quiz_type** | `"assignment"` / `"practice_quiz"` / etc. | `"quizzes_next"` |
| **Callback URL** | `test["html_url"] + "/take/"` | `test["html_url"]` (no `/take/`) |
| **ExternalTestMapping.content_type** | `QUIZ` | `ASSIGNMENT` |
| **Access code sync** | Syncs from Canvas quiz `access_code` field | Not applicable (no access_code field) |
| **Question count** | `test["question_count"]` | Empty (`""`) |
| **Title field** | `test["title"]` | `test["name"]` (mapped to `title`) |

---

## 14. Canvas OAuth2 Scopes — Critical Mismatch Issue

### 14.1 The Problem

Canvas supports **scoped API tokens**. When scopes are enforced on the Developer Key (Canvas side), the OAuth2 authorization request **must** include a matching `scope` parameter. 

**The critical rule**: The `enable_canvas_scopes` switch on Proctortrack side and the scope enforcement on Canvas side **must match**. A mismatch causes a **500 error**.

### 14.2 The Switch

**Waffle switch**: `{institution_id}_enable_canvas_scopes`
**Property**: `institution.enable_canvas_scopes`

```python
# app/institutions/models.py
@property
def enable_canvas_scopes(self):
    return waffle.switch_is_active(str(self.id) + "_enable_canvas_scopes")
```

### 14.3 How It Affects OAuth2 Authorization

In `CanvasAuth.make_authorization_url()` (`app/lti/views.py`):

```python
if self.institution.enable_canvas_scopes:
    params = {
        "client_id": self.client_id,
        "response_type": "code",
        "state": state,
        "redirect_uri": self.client_url,
        "scope": CANVAS_API_SCOPES,       # ← scopes sent
    }
else:
    params = {
        "client_id": self.client_id,
        "response_type": "code",
        "state": state,
        "redirect_uri": self.client_url,
        # "scope": CANVAS_API_SCOPES       # ← scopes NOT sent
    }
```

### 14.4 Mismatch Scenarios

| Proctortrack `enable_canvas_scopes` | Canvas Developer Key Scopes | Result |
|------|------|--------|
| **OFF** | Not enforced | Works — full access token, no scope restrictions |
| **ON** | Enforced with matching scopes | Works — scoped access token with correct permissions |
| **OFF** | **Enforced** | **500 ERROR** — Canvas expects scoped request but Proctortrack sends no scope, Canvas rejects the token or returns limited token that fails on API calls |
| **ON** | **Not enforced** | Usually works — Canvas ignores the scope parameter and grants full access |

### 14.5 The Scopes That Are Sent

When `enable_canvas_scopes` is True, `CANVAS_API_SCOPES` is sent:

```python
CANVAS_API_SCOPES = (
    "url:GET|/api/v1/courses/:id "
    "url:GET|/api/v1/courses/:course_id/quizzes "
    "url:GET|/api/v1/courses/:course_id/users "
    "url:PUT|/api/v1/courses/:course_id/quizzes/:id "
    "url:GET|/api/v1/courses/:course_id/assignments "
    "url:POST|/api/v1/courses/:course_id/assignments "
    "url:GET|/api/v1/courses/:course_id/assignment_groups "
    "url:POST|/api/v1/courses/:course_id/assignment_groups "
    "url:DELETE|/api/v1/courses/:course_id/assignments/:id "
    "url:GET|/api/v1/courses/:course_id/quizzes/:id"
)
```

### 14.6 Resolution

**Always ensure both sides match:**
- If client has scopes enforced on their Canvas Developer Key → enable `{id}_enable_canvas_scopes` switch
- If client does NOT have scopes enforced → do NOT enable the switch
- When onboarding a new Canvas client, verify their scope configuration first

---

## 15. Student Exam Entry — `direct_user_to_next_url()` (Common for All LMS)

For all LMS types (Canvas, D2L, Blackboard, Sakai, Moodle), when a student selects a specific test to attempt, the flow **always** passes through `direct_user_to_next_url()` before reaching `best_practices_form_view`. This is the critical routing function.

**File**: `app/lti/views.py`, line ~1830

### 15.1 How Students Reach This Function

| LMS | Entry Point | How |
|-----|------------|-----|
| Canvas (direct launch) | `launch_lti()` / `CanvasLTI1P3LaunchView.launch_student()` | When `test_id` is present in LTI launch |
| Canvas (student dashboard) | `CanvasStudentDashboardView` → student clicks test | Via serializer `next_step_url` logic |
| D2L | `D2LLaunchView.get(?testid=...)` | Student clicks test from test list |
| Blackboard | `launch_blackboard()` → student test list page | Student clicks "Go to Test" |
| Sakai | `launch_sakai()` → student dashboard | Student clicks test from list |
| Default LTI | `DefaultLTILaunchView.launch_student_individual_test()` | `GET ?testid=<uuid>` |

### 15.2 What `direct_user_to_next_url()` Does — Step by Step

```python
def direct_user_to_next_url(request, test, next_scheduled_test, institution):
```

**Step 1: Date Validation**
- If test has `start_datetime` in the future (and no student extension) → "Oops, too early" error
- If test has `end_datetime` in the past (and no student extension) → "This test is expired" error
- Checks `StudentExtendedConfig` for per-student date extensions

**Step 2: Onboarding Check**
- If test is an onboarding test:
  - BFA/ProctorTA check → `proctortrack_browser_view`
  - Otherwise → directly to `best_practices_form_view`
- If test requires onboarding (`INSTITUTE_APPROVES_BASED_ON_BOARDING_QUIZ`):
  - Checks `student.check_onboarding_status(institution)`
  - If not approved → shows error/message, doesn't let student proceed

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

### 15.3 Flow Diagram

```
Student clicks test in any LMS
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

### 15.4 Also Used by `DefaultLTILaunchView`

`DefaultLTILaunchView` (`/lti/default/`) is a generic fallback LTI launch view. It extends `LTILaunchView` and uses `launch_student_individual_test()` which calls `direct_user_to_next_url()`:

```python
class LTILaunchView(View, metaclass=ABCMeta):
    def launch_student_individual_test(self, request, testid):
        test = Test.objects.get(uuid=testid)
        lti_profile = LTIProfile.objects.get(user=request.user)
        return direct_user_to_next_url(request, test, test, lti_profile.institution)
```

This is the common entry point used by D2L, Blackboard, Sakai, and any LMS that routes students through `GET ?testid=<uuid>`.
