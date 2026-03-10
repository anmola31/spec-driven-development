# Celery Task Architecture

## Configuration

- **App**: `iproctor.celeryapp` (`Celery("iproctor")`)
- **Broker**: Redis (`settings.BROKER_URL`)
- **Result Backend**: Redis (`settings.CELERY_RESULT_BACKEND`)
- **Worker Settings**:
  - `prefetch_multiplier = 1` (one task at a time)
  - `max_tasks_per_child = 1` (restart worker after each task)
  - `acks_late = True` (acknowledge after completion)
  - `visibility_timeout = 43200` (12 hours)
  - `hijack_root_logger = False`
- **Auto-discovery**: `app.autodiscover_tasks()`
- **Cassandra**: Connection managed via `beat_init` / `worker_process_init` / `worker_shutdown` signals

## Task Modules (24)

| Module | Key Tasks |
|---|---|
| `testsessions` | abandon, reissue, force_complete, cleanup, curation alerts, GDPR delete, DMV tasks |
| `workflows` | initiate_session_processing, populate_queue_with_missing_sessions |
| `event_notifications` | send_queued_emails, reminders, upload notifications, OB expiration |
| `institutions` | data_purging, purge_admin_requested, status_report, CLEP SQS, app_version |
| `dashboards` | data_export, weekly/monthly reports, billing, duplicate IP reports |
| `itests` | registration processing, Turnitin, live test reminders, upcoming exams |
| `lti` | sync_external_test_dates |
| `datachecker` | data checks, purge audit, product metrics, trend analysis |
| `scheduler` | humber_live_exam_reminder, kallaco_daily_scheduling_report |
| `webhooks` | dmv_batch_retry_report |
| `reports` | institutions_session_weekly_report, monthly_report, DMV reports |
| `media` | media processing |
| `identities` | identity processing |
| `screencasts` | screencast processing |
| `uploads` | upload processing |
| `visiontasks` | vision/face training |
| `payments` | payment processing |
| `curations` | curation processing |
| `logs` | log processing |
| `audit_logs` | audit log processing |
| `csm_tool` | CSM tool tasks |
| `super_admin` | super admin tasks |
| `ip_monitoring` | IP monitoring tasks |
| `proctorcall` | proctor call tasks |

## Celery Beat Schedule (60+ tasks)

### High-Frequency (< 30 min)
| Task | Interval | Purpose |
|---|---|---|
| `institutions.clep_sqs_messages` | 2 min | CLEP SQS polling |
| `testsessions.auto_mark_incomplete_dmv_sessions` | 3 min | DMV session cleanup |
| `institutions.clep_sqs_dead_queue_messages` | 5 min | CLEP dead queue |
| `workflows.populate_queue_with_missing_sessions` (DMV) | 7 min | DMV queue catch-up |
| `workflows.initiate_session_processing` | 11 min | Start session processing |
| `testsessions.reissue_onboarding_sessions` | 13 min | Retry OB sessions |
| `testsessions.reissue_dmv_sessions_crossing_sla` | 15 min | DMV SLA retry |
| `event_notifications.send_onboarding_tests_upload_email_reminder` | 15 min | OB upload reminder |
| `event_notifications.send_queued_emails` | 17 min | Process email queue |
| `testsessions.dmv_ml_ready_sessions_alert` | 20 min | DMV curation alert |
| `itests.process_student_registration_data` | 25 min | Student enrollment |
| `itests.process_instructor_registration_data` | 25 min | Instructor processing |
| `event_notifications.send_non_ob_tests_upload_email_reminder` | 30 min | Upload reminder |
| `dmv_non_ob_alerts` | 30 min | DMV session alerts |

### Medium-Frequency (30 min - 8h)
| Task | Interval | Purpose |
|---|---|---|
| `testsessions.need_attention_session_clenup` | 31 min | Queue cleanup |
| `testsessions.auto_finalize_last_chunk` | 59 min | Finalize uploads |
| `dashboards.issue_data_export_singleton_task` | 60 min | Data export |
| `event_notifications.reminder_emails` | 1h | CLEP reminders |
| `institutions.clep_check_pending_tickets_in_sqs_queue` | 1h | SQS health check |
| `testsessions.send_curation_email_alerts` (ob) | 2h | OB curation alerts |
| `testsessions.identify_students_with_ob_issues` | 2h | OB issue detection |
| `event_notifications.send_lti_non_ob_tests_upload_email_reminder` | 3h | LTI upload reminder |
| `event_notifications.retry_sending_failed_emails` | 6h | Email retry |
| `testsessions.pending_ai_data_extraction` | 6h | AI extraction |
| `testsessions.abandon_test_sessions` | 7h | Abandon sessions |
| `testsessions.send_curation_email_alerts` (normal) | 8h | Normal alerts |

### Daily Tasks
| Task | Time | Purpose |
|---|---|---|
| `datachecker.run_all_checks` | 00:00 | Data integrity |
| `institutions.test_status_report` | 00:01 | Test status |
| `institutions.purge_admin_requested_data` | 00:00 | Admin purge |
| `institutions.status_report` | 03:30 | Status report |
| `dashboards.vpn_proxy_detection_api_billing_report` | 03:00 | VPN billing |
| `tests.today_test_reminder` | 04:00 | Today's tests |
| `institutions.issue_institution_data_purging_singleton_task` | 05:00 | Data purging |
| `institutions.data_purging_reminder_emails` | 05:15 | Purge reminders |
| `institutions.edx_daily_veripass_report` | 06:30 | edX report |
| `dashboards.clep_session_daily_report` | 08:20 | CLEP report |
| `dashboards.accuplacer_session_daily_report` | 09:20 | Accuplacer report |
| `tests.live_test_reminder` | 10:00 | Live test reminder |

### Weekly Tasks
| Task | Day/Time | Purpose |
|---|---|---|
| `testsessions.weekly_cleanup` | Mon 00:00 | Maintenance |
| `datachecker.product_metrics_weekly_report` | Mon 03:30 | Product metrics |
| `dashboards.duplicate_ip_address_weekly_report` | Mon 05:30 | IP report |
| `reports.institutions_session_weekly_report` | Mon 05:00 | Session report |
| `dashboards.lti_sessions_weekly_report` | Sat 09:10 | LTI report |
| `event_notifications.ob_profile_expiration_reminder` | Mon/Thu 09:00 | OB expiry |

### Monthly Tasks
| Task | Day/Time | Purpose |
|---|---|---|
| `testsessions.monthly_acl_report` | 1st 00:00 | ACL audit |
| `testsessions.near_realtime_processing_report` | 1st 15:05 | NRTP report |
| `dashboards.accuplacer_institutions_monthly_billing_report` | 1st 09:30 | Billing |
| `reports.institutions_session_monthly_report` | 6th 06:00 | Monthly session report |
| `datachecker.ml_monthly_trend_analysis_report` | 1st 00:30 | ML trends |
| `institutions.get_app_version_for_client` | 1st 06:35 | App version |

## Cluster-Specific Scheduling

Tasks are distributed across clusters via `CELERY_CLUSTER_TASKS` dict:
- `us`: 40+ tasks (full set including CLEP, Accuplacer)
- `eu`: 30+ tasks
- `ca`: 30+ tasks (URegina, Humber specific)
- `dmv-us`: 20+ tasks (DMV-specific workflows)
- `cn`: 3 tasks (minimal)
- `dmv-preprod`: 15+ tasks

Timezone conversion via `fetch_celery_task_schedule(cluster, server_url)` which adjusts crontab hours to cluster-local time.
