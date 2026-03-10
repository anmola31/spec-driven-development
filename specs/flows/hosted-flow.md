# Hosted Flow — Self-Managed Proctoring

## 1. Overview

Hosted flow is Proctortrack's **self-managed proctoring mode** where institutions manage their own tests, courses, and student registrations directly — without any LMS integration. Unlike Canvas/D2L/Blackboard/Sakai flows, there is no LTI launch. Users log in via email/password through the Proctortrack login page.

**Key Difference from LMS Flows:**
- No LTI launch — users login directly at `/login/`
- Tests and courses are created by instructors in the Proctortrack dashboard
- Students are registered by instructors (bulk upload or manual)
- LMS type = `"HOSTED"` (determined from `LTIApplication.name`)

**File**: `app/lti/models.py`
```python
HOSTED = "HOSTED"
DEFAULT_LMS_TYPE = "HOSTED"
HOSTED_LMS_TYPES = (
    (HOSTED, "HOSTED"),
    (PROCTORIQ, "PROCTORIQ"),
    (FRESHHIRE, "FRESHHIRE"),
)
```

---

## 2. Login Flow

**URL**: `/login/` → redirects to `GenericLoginFormView` at `/login/`

**File**: `app/dashboards/views.py`, line ~2402

### 2.1 Login Steps

```
User visits login page
    │
    ▼
GenericLoginFormView (generic_anonymous_dashboard.html)
    │
    ├── Mobile device (Android/iOS)? → "Incompatible device" error
    │
    ├── Already authenticated? → redirect to home
    │
    ├── POST with credentials
    │       │
    │       ├── ML Warrior (non-internal, DMV)? → 2FA (two_f_auth)
    │       │
    │       ├── Role = instructor/observer/proctor/reviewer
    │       │   AND institution.skip_mfa = False?
    │       │       └── 2FA (two_f_auth)
    │       │
    │       └── Otherwise → auth_login() → redirect to "home"
    │
    └── Invalid credentials → error / blocked account
```

### 2.2 After Login → `dashboard_dispatcher`

After successful login, user is redirected to `/` which maps to `dashboard_dispatcher`:

**File**: `app/iproctor/urls.py`, line 90
```python
path("", dashboard_dispatcher, name="home"),
```

`dashboard_dispatcher` does:
1. Session save (handle concurrent logout)
2. Password reset check (if `profile.reset_password = True`)
3. Calls `dashboard_view(request)`

---

## 3. Role-Based Dashboard Routing — The Core Decision Tree

**File**: `app/dashboards/views.py`, line ~151 (`dashboard_view`)

This is the most important function. It determines which dashboard to show based on user role and special object checks.

### 3.1 Priority Order (Top to Bottom)

```
dashboard_view(request)
    │
    ├── 1. IDV Reviewer group? → idv_dashboard
    │
    ├── 2. hasattr(user, 'ml_warrior') AND role != 'instructor'?
    │       └── ML Curation Dashboard (mint_curation_view)
    │
    ├── 3. role == 'auditor'? → institution_auditor_dashboard
    │
    ├── 4. role == 'instructor'? → Instructor Dashboard (see Section 4)
    │
    ├── 5. role == 'observer'? → observer_dashboard_20.html
    │
    ├── 6. role == 'support_staff'? → support_staff_dashboard
    │
    ├── 7. role == 'super_admin' / 'sub_admin' / 'analyst'?
    │       └── Super Admin Dashboard (ngx-dashboard Angular SPA)
    │
    ├── 8. role == 'proctor'?
    │       ├── DIY proctor? → ngx-vt proctors view
    │       └── Otherwise → proctor_dashboard.html (Firebase + plugin)
    │
    ├── 9. role == 'teaching_assistant' (approved)?
    │       └── ngx-vt proctors view
    │       (Note: TA is created for ProctorTA Level 6 case — Level 6 is OUTDATED)
    │
    ├── 10. role == 'csm_user'? → CSM Tool (ngx-csm-tool Angular SPA)
    │
    └── 11. Default (student / anonymous) → Student flow (see Section 5)
```

### 3.2 How Role Is Determined

**File**: `app/dashboards/helper.py`, line ~726

```python
class DashboardHelper:
    def get_user_role(self):
        role = "anonymous"
        if self.request.user.is_authenticated:
            if self.request.user.groups.filter(name="Verificient_Support_Staff_Group") and not self.request.user.is_staff:
                role = "support_staff"
            else:
                role = self.request.user.profile.role  # from UserProfile.role
        return role
```

The `role` field is set in `UserProfile.role` — values include: `instructor`, `student`, `observer`, `super_admin`, `sub_admin`, `analyst`, `proctor`, `csm_user`, `auditor`, `teaching_assistant`.

### 3.3 Special Object Checks (Override Role-Based Routing)

Some dashboard redirects depend not just on `role` but on specific model objects:

| Check | Model | Condition | Redirect |
|-------|-------|-----------|----------|
| ML Warrior | `MLWarrior` (via `user.ml_warrior`) | `hasattr(user, 'ml_warrior')` AND role != instructor | `mint_curation_view` |
| IDV Reviewer | `Group` | `user.groups.filter(name="idv_reviewer")` | `idv_dashboard` |
| CSM User | `CsmUser` (via `user.csm_user`) | role == `csm_user` | `csm_tools_view` |
| Institution Observer | `InstitutionObserver` (via `user.observer`) | `user.observer.is_active` | `observer_dashboard_20.html` |
| DIY Proctor | `Proctor` | `user.proctor.is_diy` | ngx-vt proctors |
| Teaching Assistant | `TeachingAssistant` | role == `teaching_assistant` + approved | ngx-vt proctors (**Created for ProctorTA Level 6 — OUTDATED**) |

---

## 4. Instructor Dashboard (Hosted)

When `role == 'instructor'` and `lms_type in hosted_test_types` (`["HOSTED", "PROCTORIQ", "OFFLINE", "FRESHHIRE"]`):

### 4.1 Template Selection

**File**: `app/dashboards/helper.py`, line ~718

```python
def get_template_name(self, role, is_hosted):
    if role == "instructor":
        return "dashboard_instructors.html" if is_hosted else "dashboard_instructors_integrated.html"
```

- **Hosted** → `dashboard_instructors.html` (self-managed test list with pagination)
- **Integrated (LMS)** → `dashboard_instructors_integrated.html` (LMS test sync)

### 4.2 New UI Override

If the institution has `is_using_new_ui = True` AND lms_type is in `["D2L", "CANVAS", "BLACKBOARD", "BLACKBOARD_REST", "EDX", "MOODLE", "SAKAI"]`:
- Redirects to `NewDashboardView` → `dashboards/instructor_dashboard_20.html` (AngularJS-powered)

**Note**: Hosted does NOT get the new UI path — it stays on the Django template `dashboard_instructors.html`.

### 4.3 Hosted Instructor Dashboard Features

The hosted instructor dashboard includes:
- **Upcoming tests** (paginated, 10 per page) via `get_instructors_upcoming_tests_json()`
- **Past tests** (paginated) via `get_instructor_past_tests_json()`
- **Archived tests** (paginated) via `get_instructor_archived_tests_json()`
- **Onboarding alert** — shows if no onboarding test exists and institution doesn't use veripass
- **Test creation** — instructors can create tests directly
- **Student registration** — bulk upload via CSV or manual
- **Course management** — instructors manage their own courses
- **CLEP/Accuplacer** — special handling for these associated institutions
- **Proctor/Supervisor links** — if DIY proctoring is enabled

### 4.4 Role Switching

Instructors can switch roles (e.g., instructor ↔ student preview) via `change_role`:

**File**: `app/dashboards/views.py`, line ~960

```python
def change_role(request):
    if request.user.profile.is_institution_observer or (request.user.instructor and request.user.student):
        profile.role = role  # POST data
        profile.save()
        return HttpResponseRedirect(reverse("home"))
```

Available switches:
- `instructor` → `student` (for preview/testing — sets `request.session["student_preview"] = True`)
- `observer` → `instructor` or `csm_user`

---

## 5. Student Dashboard (Hosted)

When role == student and LMS type is HOSTED:

### 5.1 Student Flow Path

```
dashboard_view() → role = "student"
    │
    ├── [OUTDATED] Veripass required? (session-based or regular)
    │       └── Not approved? → veripass_student.html
    │
    ├── LMS type == "HOSTED" + role == "student"?
    │       └── Age verification check
    │
    ├── LMS type == "FRESHHIRE"? [OUTDATED]
    │       └── redirect to test_list
    │
    ├── DMV domain?
    │       └── Special DMV flow (MVProctor browser check)
    │
    └── Default hosted student
            └── redirect to "test_list" (TestListView)
```

> **Note**: Veripass flow is **OUTDATED**. The code still exists in `dashboard_view` but is no longer actively used for new clients.

### 5.2 TestListView — Student Test List

**File**: `app/itests/views.py`, line ~4195

```python
class TestListView(TemplateView):
    # Template: itests/proctortrack/dashboard_student_new.html
```

This renders the student dashboard showing:
- Registered tests (from `TestRegistration`)
- Test status (upcoming, in-progress, completed)
- "Go to Test" button → triggers exam flow

### 5.3 Student Exam Entry (Same as LMS)

When student clicks a test, same `direct_user_to_next_url()` logic applies:
1. Date validation
2. Onboarding check
3. `check_test_flow_by_user_agent()` → BFA/ProctorTA → `proctortrack_browser_view`
4. Default → `best_practices_form_view` (Plugin vs App decision)

---

## 6. Observer Dashboard

When `role == 'observer'`:

**File**: `app/dashboards/views.py`, line ~510

```python
elif role == "observer":
    return render(request, "dashboards/observer_dashboard_20.html", return_dict)
```

### 6.1 Observer Model

**File**: `app/institutions/models.py`, line ~2204

```python
class InstitutionObserver(models.Model):
    user = models.OneToOneField(AUTH_USER_MODEL, related_name="observer")
    _associated_institutions = models.ManyToManyField("institutions.Institution")
    is_active = models.BooleanField(default=False)
```

### 6.2 Observer Features

- Can view multiple institutions (via `_associated_institutions` M2M)
- Can switch institution context via POST
- `allow_session_reviews_for_institution_observer` — controls session review access
- `"only session reviewer role on admin dashboard"` group — restricts to review-only
- Can switch role to instructor/csm_user via `change_role`

### 6.3 How Observer Is Detected

```python
# profiles/models.py
@cached_property
def is_institution_observer(self):
    return hasattr(self.user, "observer") and self.user.observer.is_active
```

---

## 7. Super Admin Dashboard

When `role == 'super_admin'` or `'sub_admin'` or `'analyst'`:

**File**: `app/dashboards/views.py`, line ~537

```python
elif role == "super_admin" or role == "sub_admin" or role == "analyst":
    return redirect('super_admin_view')
```

### 7.1 Super Admin View

**File**: `app/super_admin/views.py`

```python
class SuperAdminDashboardView(TemplateView):
    @method_decorator(super_admin_or_sub_admin_or_or_analyst_instructor_required)
    def dispatch(self, *args, **kwargs):
        return super().dispatch(*args, **kwargs)

    def get_template_names(self):
        self.template_name = "ngx-super-admin-index-{}.html".format(settings.ENVIRONMENT_NAME)
```

This loads the **ngx-dashboard** Angular SPA — the full admin panel with:
- Institution management
- User management
- System configuration
- Analytics
- All cross-institution operations

---

## 8. ML Warrior Dashboard

When `hasattr(user, 'ml_warrior')` AND `role != 'instructor'`:

**File**: `app/dashboards/views.py`, line ~191

```python
if request.user.is_authenticated and hasattr(request.user, "ml_warrior") and request.user.profile.role != "instructor":
    return redirect("mint_curation_view")
```

### 8.1 ML Warrior View

**File**: `app/curations/views.py`

```python
class MintCurationView(generic.TemplateView):
    template_name = "curations/mint_curation.html"
```

ML Warriors review AI-flagged sessions and curate machine learning decisions.

**Priority Note**: ML Warrior check happens BEFORE role-based checks (line 191 vs line 264 for instructor). So if a user has both `ml_warrior` object AND instructor role, the `role != 'instructor'` guard ensures instructors don't get sent to ML dashboard.

---

## 9. CSM Tool Dashboard

When `role == 'csm_user'`:

**File**: `app/dashboards/views.py`, line ~568

```python
elif role == "csm_user":
    redirect_url = reverse("csm_tools_view")
    return HttpResponseRedirect(redirect_url)
```

### 9.1 CSM Tool View

**File**: `app/csm_tool/views.py`

```python
class CsmToolView(CsmUserPermissionMixins, TemplateView):
    template_name = "ngx-csm-tools-index.html"
```

### 9.2 CSM User Model

**File**: `app/csm_tool/models.py`

```python
class CsmUser(models.Model):
    user = models.OneToOneField(User, related_name="csm_user")
    is_active = models.BooleanField(default=True)
    is_supervisor = models.BooleanField(default=False)
```

CSM Tool is used by Customer Success Managers to:
- Create and manage LTI applications (`ClientOnboardingSerializer`)
- Configure institution switches
- Manage institution settings
- View institution analytics

---

## 10. Proctor Dashboard

When `role == 'proctor'`:

**File**: `app/dashboards/views.py`, line ~539

```python
elif role == "proctor":
    if hasattr(request.user, "proctor") and request.user.proctor.is_diy:
        return redirect(dash_helper.get_ngx_proctor_url())
    # Legacy proctor dashboard with Firebase
    return render(request, "dashboards/proctor_dashboard.html", {...})
```

- **DIY Proctor** → ngx-vt Angular SPA (`/ngx-vt/proctors/`)
- **Legacy Proctor** → Django template with Firebase chat integration

---

## 11. Complete Dashboard Routing Diagram

```
User Login (email/password)
    │
    ▼
dashboard_dispatcher()
    │
    ├── Password reset required? → /account/password/
    │
    ▼
dashboard_view()
    │
    ├── [1] IDV Reviewer group?
    │       └── idv_dashboard
    │
    ├── [2] ML Warrior object + role != instructor?
    │       └── mint_curation_view (ML curation)
    │
    ├── [3] role == 'auditor'?
    │       └── institution_auditor_dashboard
    │
    ├── [4] role == 'instructor'?
    │       ├── Hosted? → dashboard_instructors.html
    │       │               (self-managed tests, courses, students)
    │       └── LMS + new UI? → NewDashboardView
    │               (instructor_dashboard_20.html / AngularJS)
    │
    ├── [5] role == 'observer'?
    │       └── observer_dashboard_20.html
    │           (multi-institution view, session reviews)
    │
    ├── [6] role == 'support_staff'?
    │       └── support_staff_dashboard
    │
    ├── [7] role == 'super_admin' / 'sub_admin' / 'analyst'?
    │       └── ngx-dashboard (Angular SPA — full admin)
    │
    ├── [8] role == 'proctor'?
    │       ├── DIY? → ngx-vt proctors
    │       └── Legacy → proctor_dashboard.html (Firebase)
    │
    ├── [9] role == 'teaching_assistant' (approved)?
    │       └── ngx-vt proctors
    │
    ├── [10] role == 'csm_user'?
    │        └── ngx-csm-tool (Angular SPA)
    │
    └── [11] Default (student)
            ├── [OUTDATED] Veripass required + not approved? → veripass_student.html
            ├── [OUTDATED] FRESHHIRE? → test_list
            ├── DMV? → special DMV flow
            └── HOSTED student → test_list (TestListView)
                    │
                    ▼
                Student clicks test → direct_user_to_next_url()
                    → best_practices_form_view
                    → (Plugin vs App Download)
```

---

## 12. Hosted vs LMS — Key Differences

| Feature | Hosted | LMS (Canvas/D2L/BB/Sakai) |
|---------|--------|---------------------------|
| Login | Email/password at `/login/` | LTI launch from LMS |
| LMS Type | `"HOSTED"` | `"CANVAS"` / `"D2L"` / `"BLACKBOARD"` etc. |
| Test Creation | Instructor creates in dashboard | Synced from LMS quiz API |
| Student Registration | Instructor uploads CSV / manual | Auto-created on LTI launch |
| Course Creation | Instructor creates in dashboard | Auto-created from LTI `context_id` |
| Instructor Dashboard Template | `dashboard_instructors.html` | `dashboard_instructors_integrated.html` or `instructor_dashboard_20.html` |
| Student Dashboard | `TestListView` → `dashboard_student_new.html` | `TestListView` (generic) for all LMS **except D2L** which uses `D2LTestListView` (syncs quiz data from Valence API) |
| MFA | Required for instructor/observer/proctor (unless `skip_mfa`) | Not applicable (LTI handles auth) |
| Role Switching | Supported (instructor ↔ student, observer ↔ instructor) | Limited |
| Test Sync | N/A (tests are local) | Fetched from LMS API |
| Grade Passback | N/A | LTI grade passback / API |

---

## 13. Key Files Reference

| File | Purpose |
|------|---------|
| `app/dashboards/views.py` | `dashboard_dispatcher`, `dashboard_view`, `NewDashboardView`, `GenericLoginFormView`, `change_role` |
| `app/dashboards/helper.py` | `DashboardHelper` — role detection, template selection, institution |
| `app/super_admin/views.py` | `SuperAdminDashboardView` — ngx-dashboard SPA |
| `app/curations/views.py` | `MintCurationView` — ML curation dashboard |
| `app/csm_tool/views.py` | `CsmToolView` — CSM tool SPA |
| `app/csm_tool/models.py` | `CsmUser` model |
| `app/institutions/models.py` | `InstitutionObserver` model |
| `app/profiles/models.py` | `UserProfile.role`, `is_institution_observer`, `is_ml_warrior` |
| `app/itests/views.py` | `TestListView` — student test list |
| `app/lti/models.py` | `LTIApplication` — LMS types, hosted detection |
