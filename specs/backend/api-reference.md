# API Reference

## Overview

Proctortrack exposes two API versions:
- **v-1**: Legacy REST API with ~150+ endpoints (flat URL structure)
- **v-2**: Modern API with namespaced includes per app

Base path: `/614e76646a47455568375419/api/` (internal) and `/api/` (external)

## API Authentication
All API endpoints require one of:
- Django session cookie
- OAuth2 Bearer token
- JWT token (for integration endpoints)
- LTI launch signature

## V1 API Endpoints

### Test Management
| Method | Endpoint | View | Description |
|---|---|---|---|
| POST | `v-1/test/` | `TestCreate` | Create new test |
| GET | `v-1/test/<uuid>/` | `TestRetrieve` | Retrieve test |
| PUT | `internal/test/<uuid>/update/` | `TestUpdateAPIView` | Update test |
| GET | `v-1/test/list/` | `TestListView` | List tests |
| GET | `v-1/d2l/test/list/` | `D2LTestListView` | D2L test list |

### Session Management
| Method | Endpoint | View | Description |
|---|---|---|---|
| POST | `v-1/testsession/` | `IndividualTestSessionListCreate` | Create session |
| GET | `v-1/testsession/det/<uuid>/` | `IndividualTestSessionDetail` | Session detail |
| POST | `v-1/testsession/<id>/begin/` | `BeginTestSession` | Begin session |
| POST | `v-1/testsession/<id>/close/` | `CloseTestSession` | Close session |
| GET | `v-1/testsession/<id>/started/` | `IsTestSessionStarted` | Check if started |
| GET | `v-1/testsession/<id>/access_code/` | `TestAccessCode` | Access code check |
| POST | `v-1/testsession/<uuid>/upload/done/` | `VideoUploadComplete` | Finalize upload |
| POST | `v-1/allow/resume/session/` | `CreateStudentTestResumeMapping` | Allow resume |

### Session Data
| Method | Endpoint | View | Description |
|---|---|---|---|
| GET | `v-1/testsession/<uuid>/monitoring_snapshots/` | `SnapshotImageList` | Monitoring snapshots |
| GET | `v-1/testsession/<uuid>/screencast_snapshots/` | `ScreencastImageList` | Screencasts |
| GET | `v-1/testsession/<uuid>/infractions/` | `IncidentList` | Incidents |
| GET | `v-1/testsession/<uuid>/identitydocuments` | `IdentityDocumentList` | ID documents |
| GET | `v-1/testsession/<uuid>/facescanvideo_snapshots/` | `FaceScanVideoImageList` | Face scan |
| GET | `v-1/testsession/<uuid>/monitoring_video_stream_name` | `GetStreamNames` | Stream names |
| GET | `v-1/testsession/<uuid>/break/details/` | `GetSessionBreakDetails` | Break details |
| GET | `v-1/session/<uuid>/media_url/` | `GetSessionMediaURLS` | Media URLs |

### Session Logs
| Method | Endpoint | View | Description |
|---|---|---|---|
| GET | `v-1/testsessions/<uuid>/process-logs-summary/` | `SessionProcessLogsDetail` | Process logs |
| GET | `v-1/testsessions/<uuid>/keys-logs-summary/` | `SessionKeysLogsDetail` | Keystroke logs |
| GET | `v-1/testsessions/<uuid>/system-logs/` | `SystemCheckLogsDetail` | System check logs |
| GET | `v-1/testsessions/<uuid>/ip-address/statistics/` | `TestSessionIPAddressStatistics` | IP stats |
| POST | `v-1/log/message/` | `LogMessages` | Log messages |
| POST | `v-1/log/machine_learning/` | `LogMachineLearningStatus` | ML status |

### Configuration
| Method | Endpoint | View | Description |
|---|---|---|---|
| GET | `v-1/testconfig/test/<uuid>/` | `GetTestConfigView` | Get config |
| PUT | `v-1/updateconfig/` | `UpdateConfigDataView` | Update config |
| POST | `v-1/resetconfig/` | `ResetDefaultConfigView` | Reset defaults |
| POST | `v-1/createpreset/<uuid>/` | `CreatePresetConfigView` | Create preset |
| POST | `v-1/applypreset/<uuid>/` | `ApplyPresetConfigView` | Apply preset |

### Student / Onboarding
| Method | Endpoint | View | Description |
|---|---|---|---|
| GET | `v-1/student_list/all/` | `GetStudentList` | All students |
| GET | `v-1/student_ob_list/` | `StudentListFromCourse` | OB student list |
| GET | `v-1/studentsobstatus/` | `StudentOBStatus` | OB status |
| GET | `v-1/student_ob_history/` | `StudentOBHistoryFromCourse` | OB history |
| GET | `v-1/student_live_search/` | `StudentLiveSearch` | Live search |

### Notifications / Email
| Method | Endpoint | View | Description |
|---|---|---|---|
| POST | `v-1/emailnotify/<operation_type>` | `SendEmailNotification` | Send email |
| GET | `v-1/student_notifications/<user_id>/` | `StudentNotificationListView` | Notifications |

### Payments
| Method | Endpoint | View | Description |
|---|---|---|---|
| POST | `v-1/course/<id>/payment/diy/` | `PaymentDIYCreateAPIView` | DIY payment |
| POST/GET | `v-1/test/<id>/<op>/coupon/` | `DiscountCoupon` | Discount management |

### Quiz / QnA
| Method | Endpoint | View | Description |
|---|---|---|---|
| GET | `v-1/testsession/<uuid>/question/` | `UserQuestionViewSet` | Question list |
| POST | `v-1/testsession/<uuid>/submit` | `TestsAPI.submit_test` | Submit test |
| POST | `v-1/testsession/<uuid>/question/<id>/answer/submit` | `AnswersAPI.submit_answer` | Submit answer |
| POST | `v-1/runprogrammingquestion/` | `RunSubmission` | Code compilation |

## V2 API Namespaces

| Path | App | Description |
|---|---|---|
| `v-2/institutions/` | institutions | Institution management |
| `v-2/courses/` | courses | Course management |
| `v-2/sessions/` | testsessions | Session management |
| `v-2/tests/` | itests | Test management |
| `v-2/instructors/` | instructors | Instructor management |
| `v-2/proctors/` | proctors | Proctor management |
| `v-2/students/` | students | Student management |
| `v-2/users/` / `v-2/profiles/` | profiles | User/profile management |
| `v-2/configurations/` | configurations | Configuration management |
| `v-2/scheduler/` | scheduler | Scheduling |
| `v-2/reviewers/` | reviewers | Reviewer management |
| `v-2/proctoring/` | proctoring | Proctoring operations |
| `v-2/identities/` | identities | Identity management |
| `v-2/webhooks/` | webhooks | Webhook management |
| `v-2/lti/` | lti | LTI management |
| `v-2/idv/` | idv | Identity verification |
| `v-2/media/` | media | Media management |
| `v-2/csm_tool/` | csm_tool | CSM tooling |
| `v-2/reports/` | reports | Report management |
| `v-2/browser/` | browser | Browser/app management |
| `v-2/superadmin/` | super_admin | Super admin operations |

## JWT / Integration Endpoints

| Method | Endpoint | View | Description |
|---|---|---|---|
| POST | `/<account_id>/jwt/access_token` | `GenericJWTAPIView` | Get JWT token |
| GET/POST | `/<account_id>/setup/assignment` | `GenericJWTAssignmentServiceView` | Setup exam |
| GET/POST | `/<account_id>/attempt` | `GenericJWTAssignmentAttemptServiceView` | Student attempt |
| GET | `/<account_id>/review` | `GenericJWTAssignmentReviewServiceView` | Instructor review |
| GET | `/<account_id>/assignment/stats` | `GenericJWTAssignmentStatisticsServiceView` | Exam stats |
| POST | `/<account_id>/provision/user` | `GenericJWTAssignmentRegisterView` | Register student |
| GET | `/<account_id>/dashboard/<client_id>` | `GenericDashboardRedirectView` | Dashboard SSO |
| POST | `/<account_id>/sign-on/user` | `GenericJWTSSOView` | Generic SSO |

## Routers

- `session_incident_router` (SimpleRouter) -- `v-1/testsessions/<pk>/incidents/`
- `question_router` (DefaultRouter) -- `v-1/testsession/<uuid>/question/`
- `inst_router` (DefaultRouter) -- `v-1/institution/`
- `review_router` (DefaultRouter) -- `v-1/review_note/`
- `session_process_log_router` (SimpleRouter) -- `v-1/process/logs/`
