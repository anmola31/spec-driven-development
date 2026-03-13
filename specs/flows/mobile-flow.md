# Mobile Flow

Proctortrack Flutter mobile app flow — from launch through pre-verification to final proctoring mode.

---

## 1. App Launch (Splash)

**File:** `features/splash/presentation/splash_screen.dart`

1. Check `SecureStorageService` for existing `sessionId`.
2. If no session → 2 s delay → `PrivacyPolicyScreen`.
3. If session exists → check for pending uploads via `UploadNotifier.hasPendingUploads()`.
   - Pending uploads → `UploadScreen(isFromSplash: true)`.
   - No pending → `PrivacyPolicyScreen`.

---

## 2. Onboarding Screens

### Privacy Policy
**File:** `features/privacy/presentation/privacy_policy_screen.dart`  
User accepts terms → navigates to `PermissionsScreen`.

### Permissions
**File:** `features/permissions/presentation/permissions_screen.dart`  
Requests camera + microphone permissions → on grant → `QrScannerScreen`.

---

## 3. QR Code Scanning

**Files:**
- `features/qr_scanner/presentation/qr_scanner_screen.dart`
- `features/qr_scanner/presentation/notifier/qr_scanner_notifier.dart`
- `features/qr_scanner/utils/qr_code_validator.dart`
- `features/qr_scanner/utils/encrypt_decrypt_xor.dart`

### Decoding
- Raw barcode bytes XOR-decrypted with key `@`.
- Debounce interval: **2 seconds** between scans.

### Required QR Parameters
`accessToken`, `sessionID`, `serverUrl`, `qr_created_at` — all must be non-null and non-empty.

### Optional QR Parameters
`session_uuid`, `is_crash`, `app_type`, `is_face`, `is_id`, `is_room`, `is_voice`, `face_source`, `id_source`, `room_source`, `media_server_url`, `is_streaming`, `test_duration`.

### Validation Codes

| Code | Constant | Meaning |
|------|----------|---------|
| 1 | `VALID_QR_CODE` | Valid, proceed to system check |
| 2 | `INVALID_QR_CODE` | Missing required params |
| 3 | `EXPIRED_QR_CODE` | QR older than 15 min |
| 4 | `ERROR_SCANNING_QR_CODE` | Parse/decode failure |
| 5 | `VALID_QR_CODE_SAME_SESSION_CRASH` | Crash recovery |

### Expiry
- Release: **15 minutes** from `qr_created_at` (millisecond epoch).
- Debug: 15 000 000 minutes (effectively disabled).
- Special UUID `e54bbe58d89f4fc58fa8377c003da90f` bypasses expiry (store testing).

### Crash Recovery Detection
If stored `session_uuid` == incoming `session_uuid` AND `is_crash == "true"`:
- Firebase app state updated to `11`.
- If `mobileMonitoringLevel == 2` or `testProctoringLevel == 4` → direct to **CVM screen**.
- If `mobileMonitoringLevel == 3` or `testProctoringLevel == 4` → direct to **DualCam screen**.

### Post-Validation
- All QR params saved to `SecureStorageService`.
- Desktop app notified via UDP (see Desktop Notification Codes below).
- On error/expired/invalid → show error, auto-restart scanning after **5 seconds**.

---

## 4. System Check & Configuration Fetch

**Files:**
- `features/screens/system_check/presentation/notifier/system_check_notifier.dart`
- `features/screens/system_check/utils/system_check_util.dart`

### Initialization Sequence
1. Read `serverUrl`, `accessToken`, `sessionId` from secure storage.
2. Fetch test configuration:  
   **GET** `{baseUrl}/614e76646a47455568375419/api/v-2/browser/get/mobile/configuration?testsession_id={id}`  
   Response is AES-encrypted (decrypted with `session_uuid`; fallback key `0123456789ABCDEF`).
3. Save `TestConfiguration` to secure storage; clear previous config.
4. If `is_firebase_enabled == true`:
   - Fetch Firebase token: **GET** `{baseUrl}/614e76646a47455568375419/api/v-2/users/me/`
   - Initialize Firebase with platform-specific config from `android_fb_conf` / `ios_fb_conf`.
   - Authenticate with custom token.
   - Update app state to `1`.
5. Run device checks sequentially (400 ms between start, 1 s between result and next):

### Device Check Thresholds

| Check | Index | Pass Criteria |
|-------|-------|---------------|
| Camera | 0 | Available and accessible |
| Microphone | 1 | Available and accessible |
| Internet | 2 | Download ≥ 200 Kbps, Upload ≥ 200 Kbps (3 attempts, 10 s / 15 s timeout) |
| Storage | 3 | ≥ 500 MB free |
| Battery | 4 | ≥ 50% (discharging) or ≥ 10% (charging) |
| System | 5 | Android SDK ≥ 29, iOS ≥ 12 |

If any check fails → stop, show error. Config fetch failure → "Problem in receiving test configurations."

### TestConfiguration Model
Key fields from API: `mobile_monitoring_level`, `test_proctoring_level`, `is_onboarding`, `is_using_mobile_as_dual_cam`, `is_firebase_enabled`, `requires_live_scans`, `camera_fps`, `chunk_upload_url_request_interval_seconds`, `offline_modechunkupload_interval`, `is_note_required`, `is_onscreen_calculator_allowed`, `is_stream_auto_renaming_enabled`, `is_microservice_enabled`, `mobile_periodic_monitoring_interval`, `stream_urls` (monitoring/roomscan mobile/desktop URLs + tokens).

---

## 5. Pre-Verification Scans

**Files:**
- `features/screens/system_check/presentation/screens/scans_required.dart`
- `core/navigation/scan_navigation_utils.dart`

### Scan Order (fixed priority)
1. **Face Scan** (if `is_face == "true"` and not completed)
2. **ID Scan** (if `is_id == "true"` and not completed)
3. **Room Scan** (if `is_room == "true"` and not completed)

Each scan checks its `source` field (`face_source`, `id_source`, `room_source`):
- `"mobile"` → in-app scan screen.
- `"web"` → `DesktopScanWaitingScreen` (polls every **5 s** via `VerificationScanPollingService`).

If no scans required → skip directly to completion logic.

### Scan Polling (Desktop Waiting)
**GET** `{baseUrl}/api/v2/screencasts/session/{sessionUuid}/verification-scans/mobile/`  
Polls every 5 seconds. On completion → `navigateToNextRequiredScan()`.

---

### 5a. Face Scan

**Files:** `features/face_scan/presentation/notifier/face_scan_notifier.dart`, `face_scan_preview_notifier.dart`

**Firebase app state:** `2`

**Camera:** Front camera, `ResolutionPreset.medium`, `ImageFormatGroup.yuv420`.

**ML Kit:** `google_mlkit_face_detection` (accurate mode, landmarks enabled), checked every **1500 ms**.

**Recording Steps:**
- Front scan: **10 s** → Left scan: **3 s** → Right scan: **3 s**.
- Video saved to `{mediaDir}/facescanfiles/facescan_{timestamp}.mp4`.
- Previous face scan videos cleaned before each recording.

**Error Thresholds:**
- No face detected for **5 consecutive frames** → error.
- Multiple faces for **5 consecutive frames** → error.
- App backgrounded during recording → cancel scan with message.

**Preview & Submit:**
- Video compressed (`VideoQuality.MediumQuality`).
- Frame extracted at 1 s (`maxWidth: 640`, `quality: 85`) → base64.
- **POST** `{baseUrl}/614e76646a47455568375419/api/v-2/identities/session/{sessionUuid}/document/`
  - Payload: `doc_type: "vfs"`, `image_code`, `device_type: "mobile"`, `is_face_verification_activated`, `is_onboarding_flow`.
- After upload: **PUT** verification scan → **poll** status (max 10 attempts, 10 s delay).
- After **3 failed attempts** → OTP flow:
  - Request: **GET** `{baseUrl}/614e76646a47455568375419/api/v-2/identities/otp/`
  - Verify: **POST** same URL with `{otp, test_session}`.
  - OTP is 4 digits, resend timer: **120 s**.

---

### 5b. ID Scan

**Files:** `features/id_scan/presentation/notifier/id_scan_notifier.dart`, `id_scan_service.dart`, `id_verification_notifier.dart`

**Firebase app state:** `3`

**Camera:** Back camera, `ResolutionPreset.medium`, `ImageFormatGroup.jpeg`. Flash toggle supported.

**Capture:** Single photo saved to `{mediaDir}/idscanfiles/idscan_{timestamp}.jpg`.

**Submit:**
- Image converted JPG → PNG (level 6) → base64.
- **POST** `{baseUrl}/614e76646a47455568375419/api/v-2/identities/session/{sessionUuid}/document/`
  - Payload: `type: "vid"`, `image_code`, `device_type: "mobile"`, `validate_it`, `is_baseline`, `save_id_scan`, `scan_attempt`.
- After upload: **PUT** verification scan → **poll** (max 10 × 10 s).

**Verification Errors (normalized):** `name does not match`, `face not clear`, `no id capture`, `id card is expired`, `expiration date not visible`, `face does not match id photo`, `unaccepted id type`.

**Retry Logic:**
- After 3 attempts (onboarding): show "Having trouble?" with retry + manual review.
- After 3 attempts (non-onboarding): auto-submit for manual review (`save_id_scan: true`).
- On success (onboarding) → `OnboardingCompleteScreen` → next scan.
- On success (non-onboarding) → `navigateToNextRequiredScan()`.

---

### 5c. Room Scan

Room scan variant depends on `mobileMonitoringLevel`:
- Level `2` → **Online** (WebRTC live stream).
- Otherwise → **Offline** (local recording + upload).

**Firebase app state:** `4`

#### Online Room Scan
**Files:** `features/room_scan_online/presentation/notifier/room_scan_notifier.dart`

- Camera: back camera via WebRTC (`getUserMedia`, `facingMode: environment`, `640×480`, `30 fps`).
- Streams to AntMedia. Connection timeout: **15 s**.
- Room scan duration: **20 s**, desk scan duration: **10 s**.
- `RotationDetectionService` tracks 360° phone rotation.
- `ObjectDetectionService` (YOLO) captures frames every **2 s** for prohibited object detection.
- Firebase updated: `roomscan_monitoring_socket_url`, `room_scan_stream_names`, object detection summary in `communications` collection.

**Review:** Proctor reviews live. Status polled every **30 s**:
- **PATCH/GET** `{baseUrl}/api/v1/testsession/{sessionId}/started/`
- Statuses: `0` RESTART, `1` UNDER_REVIEW, `2` REJECTED, `3` ACCEPTED.
- On ACCEPTED → submit verification scan → poll → mark complete → navigate after **2 s**.

#### Offline Room Scan
**Files:** `features/room_scan_offline/presentation/notifier/room_scan_offline_notifier.dart`

- Camera: back camera, `ResolutionPreset.medium`, audio enabled.
- Video saved to `{mediaDir}/roomscanfiles/roomscan_{timestamp}.mp4`.
- Object detection every **5 s** via `takePicture()`.
- Rotation detection for 360° completion.
- Compression skipped if file < 5 MB.
- After preview submit: `submitVerificationScan()` → poll (max 10 × 10 s) → `uploadRoomScan()` → mark complete.

---

## 6. Scans Completion Logic

**File:** `core/navigation/scan_navigation_utils.dart` → `_executeScansCompletedLogicAndNavigate()`

When all required scans are done:
1. Firebase app state → `6`.
2. `updateScansCompletedFlag(sessionId)` → sets `secondary_stream.is_all_scans_completed` in Firestore.
3. If desktop app type is `"et"` → `updatePreVerificationCompleteStatus(status: 5)` in `desktop_applications` collection.
4. Pre-verification API: **POST** `{baseUrl}/screencasts/session/self/set/preverification/done/` with `testsession_id` (form-encoded).
5. Navigate based on monitoring levels.

---

## 7. Final Route Selection

**File:** `core/navigation/scan_navigation_utils.dart` → `navigateBasedOnMonitoringLevels()`

```
if isOnboarding                                        → Offline
else if isDualCamEnabled && mobileMonitoringLevel == 1  → Offline
else if isDualCamEnabled && mobileMonitoringLevel == 2  → CVM
else if !isDualCamEnabled                               → Lock Mode
else                                                    → Lock Mode (fallback)
```

---

## 8. CVM (Continuous Video Monitoring)

**Files:**
- `features/online_flow/presentation/notifier/cvm_notifier.dart`
- `features/online_flow/data/services/stream_service.dart`

**Firebase app state:** `7` (active), `20` (background), `0` (dispose).

### Streaming
- WebRTC via `AntMediaFlutter` (Publish mode). STUN: `stun:stun.l.google.com:19302`.
- Stream token fetched from:
  - Microservice enabled: **GET** `{baseUrl}/614e76646a47455568375419/api/v-1/session/{sessionUuid}/media_url/?stream_name={name}`
  - Legacy: **GET** `{baseUrl}/testsessions/stream/name/?stream_name={name}`
- Connection timeout: **15 s**. 2-minute total failure timeout.
- Reconnection: max **50 retries** (20 in test mode), token refresh every 5 attempts, max 5 API calls, 2-3 s delays.
- On `ConnectionOpen`: update Firebase with `monitoring_stream_names`, `secondary_stream.name`, `secondary_stream.started_at`, `secondary_stream.websocket_url`.

### Firebase Listeners (Firestore `sessions/{sessionUUID}`)
- `is_ended` → session end dialog → `TestCompletedScreen`.
- `secondary_stream.is_monitoring_screen_grab_requested` → capture screenshot → upload → clear flag.
- `secondary_stream.is_requested` / `is_finalized` → stream state transitions (start/stop streaming).
- `configs.is_mobile_as_webcam_supported` → MAW flow flag.
- Debounce: **3 s** between Firebase trigger processing.

### Screenshot Capture
- Captures UI via `RepaintBoundary` (pixelRatio 1.0, PNG).
- Compressed with `image` package.
- **POST** `{baseUrl}/614e76646a47455568375419/api/v-2/media/secondary_snapshots/` (multipart: `test_session` + `image`).
- Periodic auto-capture interval from config (`mobile_periodic_monitoring_interval`); 0 disables.

### Violation Detection
- `ViolationDetectionService`: face detection every **1500 ms**.
- No person threshold: **3 frames**. Multiple people threshold: **3 frames**.
- Camera block: dark pixel threshold **70%**.
- Violation cooldown: **60 s**.
- Violations written to `sessions/{sessionUUID}/violations` and `communications` sub-collections.

### Mobile Positioning
- `MobilePositioningService`: auto-approval via rolling window of **10 frames**.
- Learner minimum hits: **4**. System device minimum hits: **5**.
- System devices: laptop, tv, keyboard, mouse.
- On approval: Firestore `mobile_positioning_approved`, `mobile_positioning_approved_at`, `mobile_positioning_auto_approved`.

### Lifecycle
- **Paused:** Pause camera, update Firebase to background state (`20`), start repeating notification.
- **Resumed:** Reinitialize camera + restart streaming, update Firebase to foreground, stop notification.
- Notification body: "Please resume the Proctortrack App, otherwise it will be marked as a violation." (fires after **10 s**).

---

## 9. DualCam Mode

**File:** `features/online_flow/presentation/notifier/dual_cam_notifier.dart`

Functionally identical to CVM with the same streaming, Firebase, screenshot, violation detection, and lifecycle behavior. Uses separate Riverpod provider (`dualCamProvider`). Firebase app state: `7`.

Camera: WebRTC `getUserMedia`, min 320×240, 30 fps.

---

## 10. Offline Monitoring

**File:** `features/offline/presentation/notifier/offline_notifier.dart`

### Recording
- Front camera, `ResolutionPreset.medium`, audio enabled.
- Orientation locked: iOS `landscapeRight`, Android `landscapeLeft`.
- Chunk duration: **30 seconds**.
- Chunk filename: `monitoring_{chunkNumber}_{timestamp}_{testSessionId}_.mp4`.
- Storage: `{mediaDir}/monitoringfiles/`.
- Chunk transition delay: **500 ms**. Camera reinit delay: **500 ms**.

### Upload (per chunk)
- Each completed chunk → `UploadService.instance.addVideoChunkUpload()`.
- Tracked via `SecureStorageService.addPendingVideoChunk()`.

### Lifecycle
- **Paused/Inactive:** Stop recording (delete corrupted partial file), start repeating notification.
- **Resumed:** Stop notification, reinitialize camera, restart recording.
- Camera recovery delay: **2 s**.

### Session End
- `showSessionEndDialog()` → navigate to `UploadScreen`.

---

## 11. Onboarding Mode

**File:** `features/onboarding/presentation/notifier/onboarding_notifier.dart`

Same as Offline but triggered by Firebase listeners for `recording_requested` / `recording_finished` state changes. Front camera, `ResolutionPreset.medium`, landscape orientation. Chunks uploaded identically. Exit → `UploadScreen`.

---

## 12. Lock Mode

**File:** `features/lockscreen/screen/lock_mode.dart`

Minimal screen with:
- **Calculator** (if `is_onscreen_calculator_allowed`).
- **Upload Notes** (if `is_note_required`).
- **End Proctoring** → confirmation dialog → `UploadScreen`.
- **Contact Support** → Freshchat (app ID `727f8765-bb21-43ba-b66c-dda037b4296a`, host `msdk.freshchat.com`).

---

## 13. Upload Flow

**Files:**
- `data/services/upload_service.dart`
- `features/offline/presentation/notifier/upload_notifier.dart`
- `features/offline/presentation/screen/upload_screen.dart`

### Upload Mechanism
1. **GET** `{baseUrl}/screencasts/session/self/chunkupload?fmt={ext}&type={type}&chunk_num={n}&length={bytes}&time_captured={ts}&is_device=true&testsession_id={id}` → returns signed upload URL.
2. **PUT** to signed URL with `Content-Type: application/octet-stream`.

### Upload Types & Format
| Type | Extension | Desktop UDP Code on Complete |
|------|-----------|------------------------------|
| `roomscan` | mp4 | `40_` |
| `idscan` | jpg | `41_` |
| `facescan` | mp4 | `42_` |
| `monitoring` | mp4 | — |

### Queue & Retry
- Max concurrent uploads: **2**.
- Max retries per file: **3**.
- Queue priority: ID scan → room/face scans → video chunks (by chunk number).
- Periodic retry: **30 s**. Failed retry delay: **5 s**.
- Timeouts: connect **60 s**, send/receive **120 s**, URL fetch **10 s**.

### Firebase
- On upload start: app state → `10`.

### Completion
- All uploads done → **2 s** delay → `TestCompletedScreen` (or `SplashScreen` if `isFromSplash`).
- Network restore → `onInternetRestored()` retries.

---

## 14. Test Completed

**File:** `features/test_completed/presentation/screen/test_completed_screen.dart`

1. `LogsUploadService.instance.uploadLogsOnce()`.
2. `FirebaseService.instance.dispose()`.
3. `SecureStorageService.instance.clearAll()`.
4. `InAppReview.instance.requestReview()` if available.
5. `FlutterExitApp.exitApp()` (iOS: force exit enabled).

---

## 15. Desktop App Communication (UDP)

**File:** `core/utils/udp_message_util.dart`

Broadcast to `255.255.255.255:5118`. Format: `{code}_{sessionId}`.

| Code | Event |
|------|-------|
| `37_` | QR scan error |
| `38_` | QR expired |
| `40_` | Room scan uploaded |
| `41_` | ID scan uploaded |
| `42_` | Face scan uploaded |
| `43_` | Face scan completed |
| `44_` | ID scan completed |
| `45_` | Room scan completed |
| `46_` | QR invalid |
| `47_` | QR valid/success |
| `48_` | Pre-verification failed |
| `49_` | Pre-verification success |

---

## 16. Firebase App State Codes

Written to Firestore field `mobile_app_state` in `sessions/{sessionUUID}`:

| Code | Meaning |
|------|---------|
| 0 | Inactive / disposed |
| 1 | System check started |
| 2 | Face scan active |
| 3 | ID scan active |
| 4 | Room scan active |
| 6 | All scans completed |
| 7 | CVM / DualCam active |
| 10 | Uploading chunks |
| 11 | Crash recovery |
| 20 | App backgrounded |

---

## 17. Logging & Observability

### Local Logs
**File:** `core/logging/log_event.dart`  
Format: `[timestamp] [level] [platform] message` → `{logDir}/Logs.txt`.

### Kibana
**POST** `https://logapi.verificient.com:7002/.` (Basic auth, 15 s timeout).

### Log Upload
**File:** `data/services/logs_upload_service.dart`  
- Upload interval: **60 s**. Min cooldown: **500 s**. Max retries: **3**. Retry delay: **5 s**.
- Max log file: **50 MB**. Min: **100 bytes**.
- **GET** `{baseUrl}/screencasts/session/self/log-chunkupload/` → signed URL → **PUT** file.

---

## 18. Screen Cast Detection

**File:** `core/ScreenCastDetector.dart`  
- Android: `MethodChannel('screen_cast_detector')`, event `onCastingChanged`.
- iOS: `EventChannel('screen_cast_detector')`, broadcasts boolean.

---

## 19. Network Monitoring

**File:** `core/network/network_connectivity_service.dart`, `core/widgets/global_network_listener.dart`  
Uses `connectivity_plus`. On loss → shows blocking dialog. Auto-dismiss on restore after **1500 ms**.

---

## 20. App Store Info

- iOS App ID: `6746848237`
- Android package: `com.verificient.proctortrack.flutter`
- Base URL: `https://testing.verificient.com/`

---

## API Endpoints Summary

| Method | Path | Purpose |
|--------|------|---------|
| GET | `/614e76646a47455568375419/api/v-2/browser/get/mobile/configuration` | Test configuration (encrypted) |
| GET | `/614e76646a47455568375419/api/v-2/users/me/` | Firebase token |
| POST | `/614e76646a47455568375419/api/v-2/identities/session/{uuid}/document/` | Face scan / ID scan upload |
| GET | `/614e76646a47455568375419/api/v-2/identities/otp/` | Request face OTP |
| POST | `/614e76646a47455568375419/api/v-2/identities/otp/` | Verify face OTP |
| GET | `/614e76646a47455568375419/api/v-1/session/{uuid}/media_url/` | AntMedia stream token (microservice) |
| GET | `/testsessions/stream/name/` | Stream token (legacy) |
| POST | `/614e76646a47455568375419/api/v-2/media/secondary_snapshots/` | Screenshot upload |
| PATCH | `/api/v1/testsession/{id}/started/` | Set room scan review status |
| GET | `/api/v1/testsession/{id}/started/` | Get room scan review status |
| POST | `/screencasts/session/self/set/preverification/done/` | Pre-verification complete |
| GET | `/api/v2/screencasts/session/{uuid}/verification-scans/{platform}/` | Get scan status |
| PUT | `/api/v2/screencasts/session/{uuid}/verification-scans/{platform}/` | Submit scan completion |
| GET | `/screencasts/session/self/chunkupload` | Get signed upload URL |
| GET | `/screencasts/session/self/log-chunkupload/` | Get log upload URL |

---

## Key Source Files

| Area | File |
|------|------|
| Splash | `features/splash/presentation/splash_screen.dart` |
| Privacy | `features/privacy/presentation/privacy_policy_screen.dart` |
| Permissions | `features/permissions/presentation/permissions_screen.dart` |
| QR Scanner | `features/qr_scanner/presentation/notifier/qr_scanner_notifier.dart` |
| QR Validation | `features/qr_scanner/utils/qr_code_validator.dart` |
| System Check | `features/screens/system_check/presentation/notifier/system_check_notifier.dart` |
| System Check Utils | `features/screens/system_check/utils/system_check_util.dart` |
| Scan Navigation | `core/navigation/scan_navigation_utils.dart` |
| Face Scan | `features/face_scan/presentation/notifier/face_scan_notifier.dart` |
| Face Preview | `features/face_scan/presentation/notifier/face_scan_preview_notifier.dart` |
| ID Scan | `features/id_scan/presentation/notifier/id_scan_notifier.dart` |
| ID Verification | `features/id_scan/presentation/notifiers/id_verification_notifier.dart` |
| ID Service | `features/id_scan/services/id_scan_service.dart` |
| Room Scan Online | `features/room_scan_online/presentation/notifier/room_scan_notifier.dart` |
| Room Scan Offline | `features/room_scan_offline/presentation/notifier/room_scan_offline_notifier.dart` |
| CVM | `features/online_flow/presentation/notifier/cvm_notifier.dart` |
| DualCam | `features/online_flow/presentation/notifier/dual_cam_notifier.dart` |
| Offline Recording | `features/offline/presentation/notifier/offline_notifier.dart` |
| Onboarding | `features/onboarding/presentation/notifier/onboarding_notifier.dart` |
| Lock Mode | `features/lockscreen/screen/lock_mode.dart` |
| Upload Service | `data/services/upload_service.dart` |
| Upload Screen | `features/offline/presentation/screen/upload_screen.dart` |
| Firebase Service | `data/services/firebase_service.dart` |
| API Service | `data/services/api_service.dart` |
| Secure Storage | `data/services/secure_storage_service.dart` |
| Stream Service | `features/online_flow/data/services/stream_service.dart` |
| Violation Detection | `features/online_flow/data/services/violation_detection_service.dart` |
| Positioning | `features/online_flow/data/services/mobile_positioning_service.dart` |
| Test Completed | `features/test_completed/presentation/screen/test_completed_screen.dart` |
| App Config | `core/constants/app_config.dart` |
| UDP Messages | `core/utils/udp_message_util.dart` |
| Notifications | `core/notification_manager.dart` |
| Logging | `core/logging/log_event.dart` |
