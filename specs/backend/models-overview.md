# Data Model Catalog

## Overview
The system contains ~160+ model classes across 44 model files totaling ~17,500 lines.

## Complete Model Index

### testsessions (2,603 lines)
- `IndividualTestSession` -- central session entity (18+ custom managers)
- `IndividualTestSessionMeta` -- extended JSON metadata
- `MLAuditLog` -- ML decision audit trail
- `SessionBreakTracker` -- authorized break tracking
- `IndividualTestSessionCallbackData` -- webhook callback data
- `MyCustomTag` / `TaggedIndividualTestSession` -- session tagging

### institutions (2,240 lines)
- `Institution` -- top-level tenant entity
- `InstitutionViewAppBuildConfig` -- app build versions
- `DataExportRequest` -- export tracking
- `AuthenticationType` / `AuthenticationPoint` -- SSO config
- `ProctoringMode` -- proctoring mode definitions
- `ProductType` -- product classification
- `InstitutionDefaultConfig` -- per-institution defaults
- `InstitutionProductTypePresets` -- presets
- `SocialMedia` -- social links
- `ProctoringLevel` -- proctoring tiers
- `InstitutionProctoringLevels` -- M2M mapping
- `DataPurgeRequest` -- purge tracking
- `InstitutionObserver` -- observer assignments

### configurations (1,978 lines)
- `TestConfig` -- top-level test configuration
- `BestPractice` / `BestPracticeMembership` -- best practices
- `TestParameter` / `TestParameterMembership` -- test parameters
- `Exemption` -- student exemptions
- `Key` -- keyboard key definitions
- `ExternalApplication` -- app whitelist/blacklist
- `WhitelistURL` -- allowed URLs
- `ViewAppConfiguration` -- proctoring app behavior (100+ fields)
- `StudentExtendedConfig` -- per-student accommodations
- `ViewAppBuildConfig` -- app build management
- `Addon` -- feature addons
- `CloudStorageMetadata` -- storage config

### payments (1,728 lines)
- `Merchant` / `Buyer` / `InstitutionBuyer` -- payment entities
- `Order` / `Debit` / `Credit` / `Refund` / `Reversal` -- direct payment
- `Token` / `TokenOrder` / `TokenDebit` / `TokenCredit` / `TokenRefund` / `TokenReversal` -- token
- `InvoiceOrder` / `InvoiceDebit` / `InvoiceCredit` / `InvoiceRefund` / `InvoiceReversal` / `InvoiceDocument` -- invoice
- `DiscountBase` / `Discount` -- discounts
- `PaymentConfiguration` -- per-institution config
- `DeferredPayment` / `StaffRefundRequest` / `UserReferrer` / `ReschedulingPaymentDetail`

### itests (1,516 lines)
- `Test` -- exam definition (7+ custom managers)
- `TestSet` -- test groups
- `QuestionDataUpload` / `RegistrationDataUpload` / `RegistrationData` -- data uploads
- `TestRegistration` -- student enrollment
- `StudentTestResumeMapping` -- resume permissions
- `AssignmentSubmission` -- Turnitin submissions
- `TestViewAppBuildConfig` / `SupplementaryMaterial`

### qnas (1,028 lines)
- `Quiz` / `QuizSession` -- exam delivery
- `Question` / `QuestionChoice` / `QuestionGroup` -- question bank
- `Answer` / `CorrectAnswer` / `UserAnswer` -- answers
- `QuestionInstance` / `QuestionGroupInstance` -- per-session delivery
- `UserQuestion` -- interaction tracking
- `ProgrammingProblemQuestion` / `ProgrammingQuestionTestCases` -- code problems

### lti (960 lines)
- `LTIApplication` -- LMS connector (14 types)
- `LTIProfile` -- per-user LTI identity
- `ExternalTestMapping` -- LMS assignment mapping
- `DeferredGrade` -- grade passback queue
- `ExternalSubmissionTypes` / `ExternalTestSpecificUserDetails`
- `CLEPSQSmessage` / `ExternalJWTLaunchLog` / `StudentExternalVoucher`

### students (801 lines)
- `Student` -- User + Institution binding
- `TnCAcceptance` -- terms acceptance
- `StudentExtensionIdMapping` -- external ID mappings

### profiles (576 lines)
- `UserProfile` -- one-to-one User extension
- `ProfilePicture` -- avatar
- `UserSession` / `UserOtp` -- session/2FA
- `Supervisor` / `MLWarrior` / `TeachingAssistant` -- role models

### logs (466 lines)
16 models: `KeystrokeLog`, `MonitoringEventLog`, `MotionLog`, `FaceCountLog`, `ScreencastOCRLog`, `FaceRecConfidenceLog`, `ProcessLog`, `KeyboardLog`, `MouseLog`, `ScreenLog`, `AudioLog`, `AnamolyScoreLog`, `SystemCheckLog`, `AppStatusLog`, `DesktopEventLog`, `PresenceDetectionEventLog`

### media (442 lines)
- `Stream` / `Video` / `Image` / `Screencast` -- media assets
- `SnapshotImage` / `SnapshotImageSecondary` / `SessionSnapshotImage` -- snapshots
- `LiveTestSessionImage` / `LiveTestSessionWatermark` / `LiveTestSessionScreencast` -- live media

### proctoring (343 lines)
- `Incident` / `IdentityIncident` -- violations
- `ReviewNote` -- annotations
- `TestAnswerExportLog` -- export audit

### ip_monitoring (329 lines)
- `IPSharingConfig` / `IPSharingIncident` / `IPBlacklist` / `IPWhitelist`

### Other Apps
- **courses**: `Course`, `CourseProductType`, `Department`, `LMSAccount`, `CourseProctoringLevels`
- **workflows**: `WorkFlow`, `Task`, `Requirement`
- **scheduler**: `UserCalendar`, `ExamEvent`
- **identities**: `Identity`, `IdentityDocument`
- **event_notifications**: `Action`, `NotificationSetting`, `Notification`, `Feed`, `ReviewedTestSession`, `ReminderSchedule`, `ReminderEmailDetail`
- **webhooks**: `WebhookEvents`, `WebhookTransactions`, `WebhookSettings`
- **screencasts**: `Screencast`, `ScreencastUploadChunk`
- **uploads**: `Upload`, `ChunkRecord`
- **notifications**: `Notification`
- **visiontasks**: `TrainingFaceData`
- **identity_verification**: `IdentityVerification`
- **chats**: `CannedMessage`
- **curations**: `TestSessionMlWarriorAssignment`
- **taxonomy**: `Taxonomy` (MPTT tree)
- **ip_restrict**: `Rule`
- **super_admin**: `SuperAdminEventLog`
- **support**: `Helppage`, `Slide`, `Slideshow`, `Slideorder`, `Video`, `Videoshow`, `Videoorder`, `Link`, `Linkshow`, `Linkorder`
