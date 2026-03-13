# Proctortrack Technical Specifications

Technical flow documentation for the Verificient / Proctortrack platform. These specs capture **business logic, cross-file decision trees, and institutional knowledge** that cannot be easily discovered by reading individual code files.

## Why These Specs Exist

1. **Flow logic spans 4-5+ files** — a single student exam attempt touches views, models, signals, utils, and templates across multiple Django apps. These docs map the complete chain.
2. **Business rules are not in code comments** — decisions like "ProctorTA Level 5 = zero backend API calls" or "BFA requires double redirect" are implicit in code but critical to understand.
3. **User-agent based routing** is complex — which app flow runs depends on switches, test delivery mode, user-agent strings, and institution config. These docs map the decision tree.
4. **LMS integrations have unique quirks** — Canvas scopes, D2L Valence auth, Blackboard content hierarchy, Sakai privacy consent. Each documented separately.

## Folder Structure

```
specs/
├── README.md
│
├── flows/                                    # Core business flow documentation
│   ├── client-onboarding-and-config-cascade.md  # How institutions are set up, config cloning
│   ├── et1-app-flow.md                          # ET1 Electron app (default) flow
│   ├── et2-app-only-flow.md                     # ET2 Proctortrack 2.0 app flow
│   ├── et2-bfa-flow.md                          # ET2 Browser First Approach flow
│   ├── proctorta-flow.md                        # ProctorTA Level 5 (zero API) flow
│   ├── plugin-flow.md                           # Chrome extension flow
│   ├── mobile-flow.md                           # Flutter mobile onboarding + verification + monitoring route flow
│   ├── canvas-lti-flow.md                       # Canvas LTI 1.1/1.3, scopes, new quizzes
│   ├── d2l-lti-flow.md                          # D2L LTI + Valence API flow
│   ├── blackboard-lti-flow.md                   # Blackboard LTI + REST API flow
│   └── sakai-lti-flow.md                        # Sakai LTI + privacy consent flow
│
└── backend/                                  # Reference docs (listing-level, for quick lookup)
    ├── api-reference.md                         # REST API v1/v2 endpoint table
    ├── models-overview.md                       # Data model catalog (~160+ models)
    └── celery-tasks.md                          # Async task schedules
```

## How to Use These Docs

- **Debugging a student flow?** → Read the relevant flow doc first, then trace the specific code path
- **Adding a feature to an LMS integration?** → Read the LMS-specific flow doc for context
- **Debugging mobile app onboarding/routing?** → `flows/mobile-flow.md`
- **Understanding config cascade?** → `client-onboarding-and-config-cascade.md`
- **Need an API endpoint?** → `backend/api-reference.md`
- **Need a model name?** → `backend/models-overview.md`

## Common Entry Point for All LMS Flows

All LMS student flows (Canvas, D2L, Blackboard, Sakai, Moodle) converge at `direct_user_to_next_url()` in `app/lti/views.py` before reaching `best_practices_form_view`. This function handles date validation, onboarding checks, and user-agent based flow routing.

## Conventions

- All model class names use `PascalCase`
- API endpoint paths are documented relative to the base URL
- Celery task names use the `app_name.task_name` convention
- Django app names match their directory names under `app/`
- Flow docs include actual code references with file paths and line numbers
