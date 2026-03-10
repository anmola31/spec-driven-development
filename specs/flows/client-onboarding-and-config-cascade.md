# Client Onboarding & Configuration Cascade Flow

> **Common flow** — This happens for every new client regardless of LMS type.

---

## 1. Overview

When a new client is onboarded onto Proctortrack, a cascade of automated setup steps fires through Django signals. The entry point is always the **LTIApplication** model. From that single creation, the system automatically provisions an Institution, waffle switches, default configurations, a default course, course-level configs, and eventually per-test configs — all through a chain of `post_save` and `m2m_changed` signals.

The core design principle: **every entity (institution, course, test) gets its own copy of the config object**. Config objects are never shared — they are cloned from the parent level. This ensures that future changes to one course or test never accidentally affect others.

---

## 2. LTIApplication — The Entry Point

### 2.1 What Is It?

`LTIApplication` (`app/lti/models.py`) represents the LMS integration endpoint for a client. It holds the OAuth consumer key/secret (LTI 1.1) or client ID (LTI 1.3) and serves as the top-level identity for the client's LMS connection.

### 2.2 Naming Convention

The `name` field of `LTIApplication` follows a strict naming convention that encodes the LMS type:

| Suffix in Name        | LMS Type Detected   | Example Name                    | Status   |
|----------------------|--------------------|---------------------------------|----------|
| `_hosted`            | HOSTED             | `university_of_xyz_hosted`      | Active   |
| `_canvas`            | CANVAS             | `university_of_xyz_canvas`      | Active   |
| `_blackboard`        | BLACKBOARD         | `university_of_xyz_blackboard`  | Active   |
| `_blackboard_rest`   | BLACKBOARD_REST    | `university_of_xyz_blackboard_rest` | Active   |
| `_d2l`               | D2L                | `university_of_xyz_d2l`         | Active   |
| `_sakai`             | SAKAI              | `university_of_xyz_sakai`       | Active   |
| `_moodle`            | MOODLE             | `university_of_xyz_moodle`      | Active   |
| `_edx`               | EDX                | `university_of_xyz_edx`         | Active   |
| `_freshhire`         | FRESHHIRE          | `company_abc_freshhire`         | **Outdated** |
| `_proctoriq`         | PROCTORIQ          | `company_abc_proctoriq`         | **Outdated** |

### 2.3 How LMS Type Is Resolved

`LTIApplication.get_lms_type()` iterates through `LMS_TYPES` tuples and checks if the type string (lowercased) exists anywhere in the `name` field (lowercased). First match wins. If nothing matches, it defaults to `"HOSTED"`.

```python
# app/lti/models.py — LTIApplication.get_lms_type()
def get_lms_type(self):
    name = self.name.lower()
    for lms_type_tuple in self.LMS_TYPES:
        lms_type_value = lms_type_tuple[1].lower()
        if lms_type_value in name:
            return lms_type_tuple[0]
    return self.DEFAULT_LMS_TYPE  # "HOSTED"
```

> **Important**: The order of `LMS_TYPES` matters. `BLACKBOARD_REST` is checked before `BLACKBOARD` to avoid false matches.

### 2.4 Hosted vs Non-Hosted

- **Hosted** (`_hosted`): Proctortrack is the test delivery platform. Instructors create tests and register students directly within Proctortrack.
- **Non-Hosted** (all others): Proctortrack provides proctoring services only. The LMS (Canvas, D2L, etc.) handles test creation and student management. Proctortrack receives test/student data via LTI launch.

> **Deprecated Products**: `FreshHire` (`_freshhire`) and `ProctorIQ` / `RemoteDesk` (`_proctoriq`) are **outdated and no longer actively used**. Their code and product type references still exist in the codebase for backward compatibility with legacy data, but no new clients are onboarded onto these products. All active client onboarding uses the `proctortrack` product type.

---

## 3. Signal Chain — What Happens When LTIApplication Is Created

### Step 1: LTIApplication `post_save` → Create Institution

**File**: `app/lti/signals.py` — `create_institution_for_new_app()`

When an `LTIApplication` is saved, the signal checks if an `Institution` with the same name already exists. If not, it creates one:

```
LTIApplication(name="nyu_production_canvas")
    ↓ post_save signal
Institution.objects.create_institution(
    name="nyu_production_canvas",   # same name as LTIApplication
    lms=<the LTIApplication>,
    user_type=Institution.STUDENTS,
    ...
)
```

After institution creation, the signal also:
1. Creates default **waffle switches** for the institution (dashboard versions, plugin, chat, etc.)
2. Creates **LMS-specific switches** (e.g., `_roster_api_available` for Blackboard REST, `_emails_disabled_in_roster_api` for D2L, `_lms_notification_available` for Moodle)
3. Calls `enable_et_app(institution)` to enable the ET app by default with the latest available version
4. Calls `institution.enable_new_whitelist_blacklist_app_flow()` to enable the new whitelist/blacklist flow

### Step 2: Institution `post_save` → Create Default Config + Default Course

**File**: `app/institutions/signals.py` — `create_config_and_course_for_institution()`

This signal fires when the Institution is created (Step 1 triggered it). It does two major things:

#### 2a. Default Configuration Setup

1. Determines the **product type** — `proctortrack` (default) or `freshhire` (if `_freshhire` in institution name)
2. Gets the **product type's default TestConfig** (global template)
3. **Clones** the config using `DefaultConfig` utility:
   - Clones the `ViewAppConfiguration` (sets `id=None`, saves → new DB row)
   - Deep-copies the `TestConfig` (sets `id=None`, saves → new DB row)
   - Clones all `BestPracticeMembership` records
   - Clones all `TestParameterMembership` records
4. Creates an `InstitutionDefaultConfig` linking the institution to the product type
5. Creates an `InstitutionViewAppBuildConfig` with the Light/normal app build
6. Creates `InstitutionProductTypePresets` (the default preset + any VT-SYS presets)

#### 2b. Default Course + Proctoring Levels

1. Creates **proctoring levels** for the institution (copies all global `ProctoringLevel` objects, with level 3 as default)
2. Creates a **default course** named `DEFAULT_<institution_name>_<institution_id>`
3. Adds the course to the institution's `courses` M2M relationship

### Step 3: Course Added to Institution (`m2m_changed`) → Create Course Config

**File**: `app/institutions/signals.py` — `courses_changed()`

When a course is added to an institution (Step 2b triggered this via `instance.courses.add(course)`), this signal:

1. Gets the institution's **default product type preset config** (`InstitutionProductTypePresets` where `is_default=True`)
2. **Clones** the config again using `DefaultConfig`:
   - New `ViewAppConfiguration` object (clone)
   - New `TestConfig` object (clone)
   - New `BestPracticeMembership` records (clone)
   - New `TestParameterMembership` records (clone)
3. Creates a `CourseProductType` linking the course to the product type with the **new cloned config** as `default_test_config`
4. Creates `CourseProctoringLevels` for the course (copies from institution's proctoring levels)

### Step 4: Test Created (`pre_save`) → Create Test Config

**File**: `app/itests/signals.py` — `attach_default_config()`

When a test is created (either via LTI launch or manually in hosted flow):

1. Determines the `potential_course` for the test
2. Gets the course's `default_product_type_mapping` → gets its `default_test_config`
3. Calls `test.generate_new_test_config(old_config)` which **clones** the course config:
   - New `ViewAppConfiguration` object (clone)
   - New `TestConfig` object (clone)
   - New `BestPracticeMembership` records (clone)
   - New `TestParameterMembership` records (clone)
4. Sets `instance.config = new_config` on the test

---

## 4. Configuration Cascade Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│                    ProductType.default_test_config               │
│                    (Global Template - "proctortrack")            │
└──────────────────────────┬──────────────────────────────────────┘
                           │ CLONE (on Institution creation)
                           ▼
┌─────────────────────────────────────────────────────────────────┐
│              InstitutionProductTypePresets.test_config           │
│              (Institution-Level Default Config)                  │
│              e.g., config for "nyu_production_canvas"            │
└──────────────────────────┬──────────────────────────────────────┘
                           │ CLONE (on Course added to Institution)
                           ▼
┌─────────────────────────────────────────────────────────────────┐
│              CourseProductType.default_test_config               │
│              (Course-Level Default Config)                       │
│              e.g., config for "DEFAULT_nyu_production_canvas_42" │
└──────────────────────────┬──────────────────────────────────────┘
                           │ CLONE (on Test creation)
                           ▼
┌─────────────────────────────────────────────────────────────────┐
│              Test.config (TestConfig)                            │
│              (Test-Level Config — unique per test)               │
│              e.g., config for "Midterm Exam Fall 2025"           │
└─────────────────────────────────────────────────────────────────┘
```

**Key principle**: At every level, the config is **cloned** (new DB object with `id=None` then `.save()`). This means:

- Changing a **course config** does NOT affect other courses or the institution default
- Changing a **test config** does NOT affect other tests or the course default
- If you want to change something for all future tests in a course, change the **course-level config** — only new tests will pick it up
- If you want to change something for all future courses in an institution, change the **institution-level config** — only new courses will pick it up

---

## 5. Waffle Switches Created at Onboarding

### From `lti/signals.py` (on LTIApplication save):

| Switch Name                                        | Default | Purpose                                  |
|---------------------------------------------------|---------|------------------------------------------|
| `{id}_instructor_dash_20`                          | True    | Enable instructor dashboard v2.0         | Active   |
| `{id}_student_dash_20`                             | True    | Enable student dashboard v2.0            | Active   |
| `{id}_onboarding_data_tab_show`                    | True    | Show onboarding data tab                 | Active   |
| `{id}_notifications_tab_show`                      | True    | Show notifications tab                   | Active   |
| `{id}_student_settings_tab_30`                     | True    | Student settings tab v3.0                | Active   |
| `{id}_whitelist_tab_30`                            | True    | Whitelist tab v3.0                       | Active   |
| `{id}_requires_plugin`                             | False   | Force plugin flow                        | Active   |
| `{id}_export_data_on_dashboard`                    | False   | Enable data export on dashboard          | Active   |
| `{id}_download_40`                                 | False   | Download page v4.0                       | Active   |
| `{id}_chrome_os_support`                           | False   | Enable Chrome OS support                 | Active   |
| `{id}_roster_api_available`                        | False   | *Blackboard REST only*                   | Active   |
| `{id}_emails_disabled_in_roster_api`               | False   | *D2L only*                               | Active   |
| `{id}_lms_notification_available`                  | False   | *Moodle only*                            | Active   |

### From `enable_et_app()` (called during onboarding):

| Switch Name                                        | Default | Purpose                                  |
|---------------------------------------------------|---------|------------------------------------------|
| `{id}_use_fs_enabled_download_page`                | True    | ET1 app download page enabled            | Active   |
| `{id}_enabled_firestore`                           | True    | Firestore real-time state                | Active   |
| `{id}_requires_electron_app`                       | True    | Institution requires ET app              | Active   |
| `{id}_using_new_antmedia_flow`                     | True    | New Ant Media WebRTC flow                | Active   |
| `{id}_using_new_chat_fs_2`                         | True    | New Firestore-based chat                 | Active   |
| `{id}_using_new_chat`                              | True    | New chat system enabled                  | Active   |

> By default, **ET1 app flow switches are enabled** for every new client. This means every new institution starts with the ET1 Electron app as the default student proctoring application.

---

## 6. ET App Enablement at Onboarding

The `enable_et_app(institution)` function (`app/institutions/utils.py`) does the following:

1. Finds the latest active `ViewAppBuildConfig` of type `"Electron app"`
2. Creates/activates an `InstitutionViewAppBuildConfig` linking the institution to that build
3. Updates **all configs at every level** (institution presets, course defaults, test configs):
   - `is_live_plugin_required = False` (not using plugin, using ET app)
   - `is_new_app_design_enabled = True`
   - `is_ram_check_required = True`
   - `minimum_ram_required = 3` (GB)
4. Enables the ET-related waffle switches (listed above)

---

## 7. Complete Signal Chain Diagram

```
LTIApplication.save()     name = "nyu_production_canvas"
        │
        ▼
┌─ lti/signals.py ──────────────────────────────────────────────┐
│  create_institution_for_new_app()                              │
│    1. Create Institution (same name)                           │
│    2. Create waffle switches                                   │
│    3. Create LMS-specific switches (BB, D2L, Moodle)           │
│    4. enable_et_app(institution)                               │
│    5. enable_new_whitelist_blacklist_app_flow()                 │
└───────────┬────────────────────────────────────────────────────┘
            │ Institution.save() triggers...
            ▼
┌─ institutions/signals.py ─────────────────────────────────────┐
│  create_config_and_course_for_institution()                    │
│    1. Clone global ProductType config → Institution config     │
│    2. Create InstitutionDefaultConfig                          │
│    3. Create InstitutionViewAppBuildConfig (Light version)      │
│    4. Create InstitutionProductTypePresets                      │
│    5. Create InstitutionProctoringLevels (all levels)          │
│    6. Create default course: DEFAULT_<name>_<id>               │
│    7. Add course to institution.courses (M2M)                  │
│                                                                │
│  create_default_department_for_institution()                   │
│    → Create DEFAULT_DEPARTMENT_<name>_<id>                     │
└───────────┬────────────────────────────────────────────────────┘
            │ institution.courses.add() triggers m2m_changed...
            ▼
┌─ institutions/signals.py ─────────────────────────────────────┐
│  courses_changed()                                             │
│    1. Get institution's default preset config                  │
│    2. Clone it → new course-level config                       │
│    3. Create CourseProductType (course ↔ product type ↔ config)│
│    4. Create CourseProctoringLevels (copy from institution)    │
└───────────────────────────────────────────────────────────────┘
            │
            │ Later, when a Test is created (LTI launch or manual)...
            ▼
┌─ itests/signals.py ───────────────────────────────────────────┐
│  attach_default_config() [pre_save]                            │
│    1. Get course's default_test_config                         │
│    2. Clone it → new test-level config                         │
│    3. Assign to test.config                                    │
│                                                                │
│  add_exam_to_course() [post_save]                              │
│    → course.tests.add(test)                                    │
│                                                                │
│  create_external_test_mapping() [post_save]                    │
│    → Create ExternalTestMapping with LMS reference data        │
└───────────────────────────────────────────────────────────────┘
```

---

## 8. LMS-Specific Behavior Summary

| LMS Type       | Test Delivery        | Test Created By     | Student Registration | Grade Passback   |
|---------------|---------------------|--------------------|--------------------|-----------------|
| **Hosted**     | Proctortrack        | Instructor (PT UI) | Manual / CSV       | N/A             | Active   |
| **Canvas**     | Canvas LMS          | LTI Launch         | LTI Launch         | LTI Outcome     | Active   |
| **Blackboard** | Blackboard LMS      | LTI Launch         | LTI Launch         | LTI Outcome     | Active   |
| **BB REST**    | Blackboard LMS      | LTI Launch         | LTI + Roster API   | LTI Outcome     | Active   |
| **D2L**        | D2L Brightspace     | LTI Launch         | LTI Launch         | LTI Outcome     | Active   |
| **Sakai**      | Sakai LMS           | LTI Launch         | LTI Launch         | LTI Outcome     | Active   |
| **Moodle**     | Moodle LMS          | LTI Launch         | LTI Launch         | LTI Outcome     | Active   |
| **edX**        | edX Platform        | LTI Launch         | LTI Launch         | LTI Outcome     | Active   |

---

## 9. Config Isolation Guarantee — Why Each Level Gets Its Own Copy

The `DefaultConfig` class (`app/configurations/utils.py`) ensures isolation by:

1. **ViewAppConfiguration clone**: Sets `id = None` on the existing object and saves → Django creates a new row with a new auto-increment ID. All M2M relations (external_applications, whitelist_urls, keys) are re-attached to the new object.

2. **TestConfig clone**: Uses `deepcopy()` to copy all fields, sets `id = None`, saves → new DB row. The cloned `ViewAppConfiguration` is attached to this new config.

3. **BestPracticeMembership / TestParameterMembership clone**: Iterates through all memberships of the old config and creates new membership objects pointing to the new config.

This means:
- **Institution A's config change** → only affects new courses created after the change
- **Course X's config change** → only affects new tests created in Course X after the change
- **Test 1's config change** → only affects Test 1, nothing else

---

## 10. Key Models Involved

| Model                          | App              | Role                                                    |
|-------------------------------|------------------|---------------------------------------------------------|
| `LTIApplication`              | `lti`            | LMS connection endpoint, entry point for client setup   | Active   |
| `Institution`                 | `institutions`   | Client/tenant entity, linked to LTIApplication          | Active   |
| `InstitutionDefaultConfig`    | `institutions`   | Links institution to a product type                     | Active   |
| `InstitutionProductTypePresets` | `institutions` | Holds institution-level default TestConfig              | Active   |
| `InstitutionViewAppBuildConfig` | `institutions` | Links institution to app build versions (ET/Light/etc.) | Active   |
| `InstitutionProctoringLevels` | `institutions`   | Available proctoring levels for the institution         | Active   |
| `Course`                      | `courses`        | Logical grouping of tests                               | Active   |
| `CourseProductType`           | `courses`        | Links course to product type + course-level config      | Active   |
| `CourseProctoringLevels`      | `courses`        | Available proctoring levels for the course              | Active   |
| `Department`                  | `courses`        | Organizational unit within institution                  | Active   |
| `Test`                        | `itests`         | Individual exam/assessment                              | Active   |
| `TestConfig`                  | `configurations` | Full test configuration (rules, proctoring settings)    | Active   |
| `ViewAppConfiguration`        | `configurations` | App-level settings (face scan, plugin, RAM check, etc.) | Active   |
| `ViewAppBuildConfig`          | `configurations` | Specific app version/build metadata                     | Active   |
| `ProductType`                 | `institutions`   | Product category (proctortrack, freshhire, etc.)        | Active   |
| `Switch` (Waffle)             | `waffle`         | Feature flags keyed by `{institution_id}_<feature>`     | Active   |

---

## 11. Key Code Files

| File                                  | Relevance                                              |
|--------------------------------------|--------------------------------------------------------|
| `app/lti/models.py`                  | `LTIApplication` model, `LMS_TYPES`, `get_lms_type()` | Active   |
| `app/lti/signals.py`                 | Creates Institution from LTIApplication, creates switches, enables ET app | Active   |
| `app/institutions/models.py`         | `Institution` model, waffle switch properties, `get_lms_type()` delegation | Active   |
| `app/institutions/signals.py`        | Creates default config, course, dept; handles course M2M signal | Active   |
| `app/institutions/utils.py`          | `create_waffles()`, `enable_et_app()`, `disable_et_app()` | Active   |
| `app/configurations/utils.py`        | `DefaultConfig` class — config cloning logic           | Active   |
| `app/configurations/models.py`       | `TestConfig`, `ViewAppConfiguration`, `ViewAppBuildConfig` | Active   |
| `app/itests/signals.py`              | Test pre_save: clones course config for the test       | Active   |
| `app/itests/models.py`               | `Test` model, `generate_new_test_config()`             | Active   |
| `app/courses/models.py`              | `Course`, `CourseProductType`, `CourseProctoringLevels` | Active   |
