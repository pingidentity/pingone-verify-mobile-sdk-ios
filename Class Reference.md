# VerifyTransactionCoordinator / VerifyTransactionCoordinatorDelegate — iOS Public API Reference

Two-way contract between the verification UI and the SDK core.

- **`VerifyTransactionCoordinator`** — UI calls these on core to submit data and drive the flow.
- **`VerifyTransactionCoordinatorDelegate`** — core calls these on the UI to instruct what to show next.

---

## `PingOneVerifyClient`

### SDK version

| Property | Type | Description |
|----------|------|-------------|
| `sdkVersion` | `static String` | The SDK's semantic version string (e.g. `"4.1.1"`). Reads `CFBundleShortVersionString` from the framework bundle. ObjC: `[PingOneVerifyClient sdkVersion]` |

---

## `VerifyTransactionCoordinator`

### Document submission

| Method | Signature | Description |
|--------|-----------|-------------|
| Submit email | `submitEmail(_ email: String)` | Submits an email address for OTP verification. |
| Submit phone | `submitPhone(_ phone: String)` | Submits a phone number for OTP verification 
| Submit selfie | `submitSelfie(_ result: SelfieCaptureResult)` | Submits a captured selfie to PingOne Verify. |
| Submit government ID | `submitGovernmentId(_ result: IdCaptureResult)` | Submits a captured government ID to PingOne Verify. For NFC-capable policies, submit the provider-produced result so its MRZ data is retained. |
| Submit NFC result | `submitNfc(_ result: NfcCaptureResult)` | Submits the finalized ReadID outcome — success, or failure with a reason (e.g. `"backgroundTimeout"`, `"resumeTokenExpired"`); call exactly once per attempt. |
| Report NFC result (provider-facing) | `onNfcCaptured(payload: [String: String])` | Called by `NfcCaptureProviderListener` implementations (or the retry screen abandoning the step) to report an NFC outcome without a finalized ReadID session; forwards to `didCaptureNfc` as an `NfcCaptureResult`. |
| Submit geolocation | `submitGeolocation(latitude: Double, longitude: Double)` | Submits captured geolocation coordinates. |

### OTP

| Method | Signature | Description |
|--------|-----------|-------------|
| Submit OTP | `submitOtp(passcode: String, otpType: DocumentClass)` | Submits the one-time passcode entered by the user. `otpType` must be `.EMAIL` or `.PHONE`. |
| Resend OTP | `resendOtp(for documentType: DocumentClass)` | Requests a new OTP delivery for the given document type. |

### Capture launch

| Method | Signature | Description |
|--------|-----------|-------------|
| Launch selfie capture | `captureSelfie(from navigationController: UINavigationController)` | Launches the selfie capture flow. Requires the selfie provider module. |
| Launch selfie capture (explicit settings) | `captureSelfie(from navigationController: UINavigationController, settings: DocumentCaptureSettings)` | Launches selfie capture using explicit app-facing settings, e.g. for a retake. |
| Launch ID capture | `captureGovernmentId(from navigationController: UINavigationController)` | Launches the ID capture flow. Requires the ID capture provider module. |
| Launch ID capture (explicit settings) | `captureGovernmentId(from navigationController: UINavigationController, settings: DocumentCaptureSettings)` | Launches government-ID capture using explicit app-facing settings, e.g. for a retake. |
| Launch NFC capture | `captureNfc(from viewController: UIViewController, settings: DocumentCaptureSettings)` | Launches the server-directed ReadID chip-read flow using the passed settings unchanged (e.g. the `NfcCaptureSettings` from `shouldCaptureNfc`, optionally modified — see `themeColors` below). Requires `NfcCaptureProvider.xcframework` and `ReadID_UI.xcframework`. |
| Capture geolocation | `captureGeolocation()` | Asks the geolocation provider to request the device's current location. |
| Check location permission | `isLocationPermissionGranted() -> LocationPermissionStatus` | Returns the current Core Location authorisation status without importing `CoreLocation`. |

### Flow control

| Method | Signature | Description |
|--------|-----------|-------------|
| Skip step | `skipDocument(type: DocumentClass)` | Skips the current optional step. The server must mark the step optional or the call fails. |
| End flow | `endVerification()` | Ends the verification flow, cancels any active NFC chip read, and releases observers. |

---

## `VerifyTransactionCoordinatorDelegate`

### Theme and language pack (triggerred before the first `shouldCaptureDocument`)

| Method | Signature | Description |
|--------|-----------|-------------|
| App theme ready | `coordinator(_:didReceiveAppTheme appTheme: AppThemeResponse?, error: Error?)` | Server theme fetched. `appTheme` is non-nil on success; `error` is non-nil on failure. |
| Language pack ready | `coordinator(_:didReceiveLanguagePack languagePackProvider: LanguagePackProviderContract?, error: Error?)` | Language pack fetched. Use `error` (non-nil on failure) to fall back to bundled strings. Fires at `build` completion, before `start()`. |

### Capture lifecycle

| Method | Signature | Description |
|--------|-----------|-------------|
| Should capture | `coordinator(_:shouldCaptureDocument settings: DocumentCaptureSettings)` | Core needs the user to capture a document or provide OTP/geolocation. Read `settings.documentType` to determine the screen to show. |
| Should capture NFC | `coordinator(_:shouldCaptureNfc settings: NfcCaptureSettings)` | **Required** custom-UI callback. Server-directed follow-up after government-ID submission; show NFC instructions and call `captureNfc(from:settings:)` with this settings instance (or a modified copy). Not delivered on a resumed transaction without retained MRZ data — the SDK reports the attempt as failed (`resumeTokenExpired`) instead. |
| Did capture NFC | `coordinator(_:didCaptureNfc result: NfcCaptureResult)` | ReadID chip read finished (successfully or with a failure reason). Show a processing state, then call `submitNfc(result)` exactly once. |
| Should retry | `coordinator(_:shouldRetryCapture feedback: RetryFeedback, settings: DocumentCaptureSettings)` | The previous capture attempt failed and the user may retry. Covers document quality retries and NFC retries (`settings.documentType == .NFC`, feedback e.g. `"backgroundTimeout"`); the Retry action calls `captureNfc(from:settings:)` for NFC or the regular capture call otherwise. |
| Did submit document | `coordinator(_:didSubmitDocument response: DocumentSubmissionResponse)` | Document submitted successfully. |
| Did capture selfie | `coordinator(_:didCaptureSelfie result: SelfieCaptureResult)` | Selfie camera finished. Show preview if desired, then call `submitSelfie(result)` or `captureSelfie(...)` to retake. |
| Did capture ID | `coordinator(_:didCaptureGovernmentId result: IdCaptureResult)` | ID scan finished. Show preview if desired, then call `submitGovernmentId(result)` or `captureGovernmentId(...)` to retake. |
| Did capture geolocation | `coordinator(_:didCaptureGeolocation latitude: Double, longitude: Double)` | Geolocation captured. Optionally show a confirmation, then call `submitGeolocation(...)`. |

### OTP

| Method | Signature | Description |
|--------|-----------|-------------|
| Did submit OTP | `coordinator(_:didSubmitOtp success: Bool)` | OTP verification result. `true` if the passcode was accepted. |
| OTP session updated | `coordinator(_:didUpdateOtpSession settings: OtpCaptureSettings)` | OTP session state changed (e.g. after a resend acknowledgement). Refresh the OTP entry screen with the new state. |

### Completion / failure

| Method | Signature | Description |
|--------|-----------|-------------|
| Did complete | `coordinator(didCompleteSubmission coordinator: VerifyTransactionCoordinator)` | All required documents submitted. Navigate to your completion screen and release your reference to the coordinator. |
| Did fail | `coordinator(_:didFailWith error: DocumentSubmissionError)` | Unrecoverable error. Use `error.getErrorCode()` / `error.getErrorMessage()` for details. |

---

## Data Model

### `DocumentStatus` — Server-reported per-document status

Used as values inside `DocumentSubmissionResponse.documentStatus`.

| Case | Raw value | Description |
|------|-----------|-------------|
| `REQUIRED` | `"REQUIRED"` | Must be collected before the transaction can complete. |
| `OPTIONAL` | `"OPTIONAL"` | May be collected but can be skipped. |
| `COLLECTED` | `"COLLECTED"` | Received by the server. |
| `PROCESSED` | `"PROCESSED"` | Processed by the server. |
| `SKIPPED` | `"SKIPPED"` | Skipped by the user or the SDK. |

### `DocumentSubmissionStatus` — Overall collection status

Returned in `DocumentSubmissionResponse.documentSubmissionStatus`.

| Case | Raw value | Description |
|------|-----------|-------------|
| `NOT_STARTED` | `"NOT_STARTED"` | Document collection has not yet begun. |
| `STARTED` | `"STARTED"` | Document collection is in progress. |
| `COMPLETED` | `"COMPLETED"` | All required documents have been collected. |
| `PROCESS` | `"PROCESS"` | Documents are being processed by the server. |

### `OtpStatus` — OTP delivery / verification status (inside `OtpSession`)

| Case | Raw value | Description |
|------|-----------|-------------|
| `REQUESTED` | `"REQUESTED"` | OTP requested; delivery has not yet started. |
| `IN_PROGRESS` | `"IN_PROGRESS"` | OTP delivery in progress. |
| `OTP_SENT` | `"OTP_SENT"` | OTP delivered to the user. |
| `SUCCESS` | `"SUCCESS"` | Delivery and verification successful. |
| `FAIL` | `"FAIL"` | Delivery or verification failed; not retryable. |
| `OTP_RETRYABLE` | `"OTP_RETRYABLE"` | Delivery failed; the user may request a new code. |
| `OTP_VERIFIED` | `"OTP_VERIFIED"` | User successfully verified the OTP. |

### `SelfieCaptureResult`

Returned by `didCaptureSelfie` and consumed by `submitSelfie`.

| Field | Type | Description |
|-------|------|-------------|
| `selfie` | `let selfie: String` | Base64-encoded JPEG selfie image. |
| `iadPayload` | `let iadPayload: String?` | Base64-encoded liveness payload from the Selfie Capture SDK, or `nil` if unavailable. |

### `IdCaptureResult`

Returned by `didCaptureGovernmentId` and consumed by `submitGovernmentId`.

| Field | Type | Description |
|-------|------|-------------|
| `documentData` | `let documentData: [String: String]` | Key-value map of OCR fields and base64-encoded images extracted from the document. For NFC-capable policies include MRZ document number, DOB/expiry (`yyMMdd`), code, type, and issuer/country. |
| `idType` | `let idType: String` | The scanned document type as a `DocumentClass` raw value string (e.g. `"driverLicense"`, `"passport"`, `"governmentId"`). |

### `NfcCaptureResult`

Returned by `didCaptureNfc` and consumed by `submitNfc`.

| Field | Type | Description |
|-------|------|-------------|
| `readIdSessionId` | `let readIdSessionId: String` | The finalized ReadID session identifier. Empty when the read failed before a session existed (the failure reason still travels separately). |
| `failed` | `let failed: Bool` | `true` when the chip read failed on-device but the attempt should still be submitted so the server can decide the next step. |
| `failureReason` | `let failureReason: String?` | Server failure reason (e.g. `"backgroundTimeout"`, `"resumeTokenExpired"`), when failed. |

### `NfcCaptureSettings`

Delivered by the required `shouldCaptureNfc` callback after a government-ID response includes `otherData.nfcSessionData`. This app-facing settings object contains only the capture-step options. ReadID credentials, the PingOne transaction ID, and MRZ values are held by the SDK-owned `NfcProviderConfiguration` and passed directly to `NfcCaptureProvider`; they are never exposed through the UI callback. MRZ birth and expiry dates use ICAO `yyMMdd`.

Pass this instance (or a modified copy) to `captureNfc(from:settings:)` to launch the chip read. Set `themeColors` on it beforehand to theme ReadID's own screens (backgrounds, text, primary/secondary buttons) — see `CaptureThemeColors` below. ReadID's screen *text* localizes separately, driven by `Builder.setLanguageCode(_:)` (falling back to device language) — there's no app-facing override for that today.

### `DocumentSubmissionResponse`

Server response delivered to `didSubmitDocument`.

| Field | Type | Description |
|-------|------|-------------|
| `document` | `public var document: [String: String]?` | The submitted document data as a key-value dictionary (e.g. `["email": "user@example.com"]`). Used internally to derive the OTP destination for `EMAIL` / `PHONE` flows. |
| `documentStatus` | `public var documentStatus: [String: DocumentStatus]?` | Per-document verification status, keyed by document type string. Values are typed `DocumentStatus` enum cases. |
| `documentSubmissionStatus` | `public var documentSubmissionStatus: DocumentSubmissionStatus?` | Overall status of the document collection session. |
| `createdAt` | `public var createdAt: String?` | ISO 8601 timestamp when the session was created on the server. |
| `updatedAt` | `public var updatedAt: String?` | ISO 8601 timestamp of the most recent server-side update. |
| `expiresAt` | `public var expiresAt: String?` | ISO 8601 timestamp after which the session is no longer valid. |

### `RetryFeedback`

Server feedback for a failed capture, delivered to `shouldRetryCapture`.

| Field | Type | Description |
|-------|------|-------------|
| `code` | `let code: String` | Server error code (e.g. `"QUALITY_CHECK_FAILED"`). |
| `message` | `let message: String` | Human-readable fallback message from the server. |
| `languagePackKey` | `let languagePackKey: String?` | Language-pack key for the localised error string. `nil` when no language-pack key was provided by the server. |

### `CaptureThemeColors`

Defined in `NeoInterfaces` (`NeoInterfaces/Types/CaptureThemeColors.swift`). Generic theme colours computed from the app theme configuration, exposed via `DocumentCaptureSettings.themeColors` so any capture provider can theme its own UI without depending on `PingOneVerify`. All fields are `let` — to change one, construct a new instance (optionally copying the others from the existing `themeColors` value) rather than mutating in place.

| Field | Type | Description |
|-------|------|-------------|
| `backgroundColor` | `let backgroundColor: UIColor?` | Screen background colour. |
| `textColor` | `let textColor: UIColor?` | Body text colour. |
| `titleTextColor` | `let titleTextColor: UIColor?` | Title/heading text colour. |
| `primaryButtonColor` | `let primaryButtonColor: UIColor?` | Primary (solid) button background colour. |
| `primaryButtonTextColor` | `let primaryButtonTextColor: UIColor?` | Primary button text colour. |
| `primaryButtonBorderColor` | `let primaryButtonBorderColor: UIColor?` | Primary button border colour. |
| `secondaryButtonColor` | `let secondaryButtonColor: UIColor?` | Secondary (bordered) button background colour. |
| `secondaryButtonTextColor` | `let secondaryButtonTextColor: UIColor?` | Secondary button text colour. |
| `secondaryButtonBorderColor` | `let secondaryButtonBorderColor: UIColor?` | Secondary button border colour. |

### `CaptureRedactionMode`

Defined in `NeoInterfaces`. Controls BlinkID's redaction (masking) of captured ID document images and fields through `DocumentCaptureSettings.redactionMode`.

| Case | Description |
|------|-------------|
| `none` | Disables BlinkID redaction so the unmasked capture is used. This is the default. |
| `vendorDefault` | Uses BlinkID's built-in per-document redaction defaults. Some document classes, including Singapore documents, can have masked image regions. Set this before launching ID capture to restore vendor masking. |

### `DocumentCaptureSettings`

Common base **class** (`open class`, defined in `NeoInterfaces`) for every capture step. Concrete subtypes — `IdCaptureSettings`, `SelfieCaptureSettings`, `EmailCaptureSettings`, `PhoneCaptureSettings`, `OtpCaptureSettings`, `NfcCaptureSettings` — carry additional fields specific to their step. Geolocation steps do not have a dedicated subtype; they are constructed via the same factory's default case.

| Field | Type | Description |
|-------|------|-------------|
| `documentType` | `var documentType: DocumentClass` | The data type this step collects. |
| `optional` | `var optional: Bool` | When `true`, the user may skip this step. |
| `isAuthflow` | `var isAuthflow: Bool` | `true` when the flow is authentication rather than first-time verification. |
| `isRetry` | `var isRetry: Bool` | `true` when this step is a retry of a previously failed attempt. |
| `payloadSize` | `var payloadSize: PayloadSize` | Compression level applied to the upload payload. |
| `collectionOptions` | `var collectionOptions: [CaptureCollectionOption]?` | Capture options the user may choose from for this step, if any. |
| `collectionSessions` | `var collectionSessions: [CaptureCollectionSession]?` | Sessions previously generated for options that required a prior generate-session call. |
| `themeColors` | `var themeColors: CaptureThemeColors?` | Theme colours computed from the fetched app theme (see `CaptureThemeColors` below). `nil` until the app theme fetch completes. A generic field on the base class so any capture provider can read it; **`NfcCaptureProvider` is currently the only consumer** (it maps this onto ReadID's own colour roles). Mutate it before calling `captureNfc(from:settings:)` to override specific colours for that attempt — the SDK does not recompute this field once you pass the modified instance back in. |
| `redactionMode` | `var redactionMode: CaptureRedactionMode` | Controls BlinkID masking for ID captures. Defaults to `.none`, which returns the unmasked capture. Set to `.vendorDefault` to restore BlinkID's built-in per-document masking. Apply the setting to the `DocumentCaptureSettings` instance passed to `captureGovernmentId(from:settings:)`; it is not used by other capture providers. |

### `OtpCaptureSettings` (conforms to `DocumentCaptureSettings`)

Subtype delivered to `shouldCaptureDocument` and `didUpdateOtpSession` for OTP steps.

| Field | Type | Description |
|-------|------|-------------|
| `destination` | `var destination: String` | Email address or phone number to which the OTP was sent. |
| `otpSession` | `var otpSession: OtpSession?` | Typed OTP session state — contains expiry, resend availability, and ticker instances. |
| `otpExpiryTicker` | `var otpExpiryTicker: OtpTicker { get }` | Countdown to OTP expiry. Subscribe to `onTick` / `onExpire`. |
| `requirements` | `var requirements: RequirementsProtocol?` | Server-defined constraints on the destination field. |

### `OtpSession` (embedded in `OtpCaptureSettings.otpSession`)

| Field | Type | Description |
|-------|------|-------------|
| `otpStatus` | `OtpStatus` | Current delivery/verification status (see [OtpStatus](#otpstatus--otp-delivery--verification-status-inside-otpsession)). |
| `expiresAt` | `String?` | ISO 8601 OTP expiry timestamp. |
| `canResend` | `Bool?` | Whether the server permits another OTP delivery. |
| `resendCooldown` | `String?` | Seconds the caller must wait before another resend. |
| `remainingDeliveries` | `Int?` | Number of remaining OTP delivery attempts. |
| `otpLength` | `Int?` | Expected length of the OTP code. |

### `OtpTicker`

Countdown ticker owned by the SDK core; instances are exposed on `OtpCaptureSettings`.

| Member | Type | Description |
|--------|------|-------------|
| `onTick` | `((TimeInterval) -> Void)?` | Fires every second on main with the remaining seconds (clamped at zero). |
| `onExpire` | `(() -> Void)?` | Fires once on main when remaining time reaches zero. |
| `remaining` | `TimeInterval` | Read-only current remaining seconds. |
| `start(expiresAt:)` | `func start(expiresAt: String)` | Starts (or restarts) the ticker, counting down to the given UTC timestamp. Normally driven automatically by the SDK. |
| `stop()` | `func stop()` | Stops the ticker. |

### `DocumentSubmissionTimer` — session expiry countdown

Singleton countdown for the whole document-collection session, owned by the SDK core. It is started automatically when document collection begins and drives the built-in UI's "Session expires in N min N sec" label. Custom UIs read `timeRemaining` and poll it on their own cadence (e.g. once per second) — see the README's *Session expiry timer (custom UI)* section for a full example.

| Member | Type | Description |
|--------|------|-------------|
| `shared` | `static let` | Shared singleton. |
| `timeRemaining` | `TimeInterval?` | Seconds left before session expiry, already net of the SDK's 30-second server-side safety margin. `nil` until document collection begins; ticks down once per second; treat `0` as the effective deadline. |
| `updateTime()` | `func` | Re-derives `timeRemaining` from the server expiry timestamp. Call it when the app returns to the foreground (`UIApplication.willEnterForegroundNotification`) so the countdown stays accurate. |
| `reset()` | `func` | Stops the countdown and clears its state. Called internally by the SDK when the transaction ends; custom UIs normally have no reason to call it. |
| `TIME_EXPIRED_NOTIFICATION_CENTER_KEY` | `static let String` | Name of the notification posted once when the countdown reaches zero. At that point the SDK also delivers `coordinator(_:didFailWith:)` with the error code `"doc_timeout"`. |

### `AppThemeResponse`

Delivered to `didReceiveAppTheme`.

| Field | Type | Description |
|-------|------|-------------|
| `companyName` | `var companyName: String?` | Configured company name, if any. |
| `template` | `var template: String` | Template identifier (e.g. `"default"`). |
| `defaultTheme` | `var defaultTheme: Bool` | `true` when the server returned the default PingOne theme. |
| `configuration` | `var configuration: ThemeConfig` | Full set of colour, button, and logo configuration values. |

### `VerifyTransaction` (exposed via `currentTransaction`)

Live transaction state read from `coordinator.currentTransaction`.

| Field | Type | Description |
|-------|------|-------------|
| `transactionId` | `String` | Server-assigned transaction identifier. |
| `verificationCode` | `String` | Short code the end user enters/scans to begin the transaction. |
| `environmentId` | `String?` | PingOne environment ID owning the transaction, if provided. |
| `keyVersion` | `String` | API contract version. Currently `"v1"`. |
| `requiredDocuments` | `[String: DocumentStatus]` | Map of document type strings to their current status. |
| `url` | `VerifyApiLinks` | API endpoint links for submit, poll, etc. |

### `LocationPermissionStatus`

Returned by `isLocationPermissionGranted()`. Abstracts `CLAuthorizationStatus` so callers don't need to import `CoreLocation`.

| Case | Description |
|------|-------------|
| `authorizedWhenInUse` | Authorised to use location while the app is in the foreground. |
| `authorizedAlways` | Authorised to use location at all times. |
| `denied` | The user has denied location access. |
| `restricted` | Location access is restricted by parental controls or a device policy. |
| `notDetermined` | The user has not yet been asked for location permission. |

### `DocumentSubmissionError`

Delivered to `didFailWith` on unrecoverable failures.

| Member | Type | Description |
|--------|------|-------------|
| `code` | `public var code: String!` | Machine-readable error code (e.g. `"tx_failed"`, `"doc_timeout"`). |
| `localizedDescription` | `public var localizedDescription: String!` | Human-readable description, suitable for logging. |
| `getErrorCode()` | `func getErrorCode() -> String` | Accessor for `code`. |
| `getErrorMessage()` | `func getErrorMessage() -> String` | Accessor for `localizedDescription`. |

**`SubmissionError` enum cases**: `initiateDocumentTransactionError`, `submissionError`, `noDocumentToSubmitError`, `missingDocumentType`, `invalidKeyMap`, `documentCaptureError`, `documentSubmissionTimoutError`, `missingOtpDestination`, `missingOtp`, `failedOtp`, `transactionError`, `userCanceledError`, `encryptionError`.

## Canonical Flow

```
shouldCapture<X>    Core → UI    (UI shows the capture screen)
capture<X>          UI → Core    (UI launches the capture provider)
didCapture<X>       Core → UI    (UI shows preview / confirm)
submit<X>           UI → Core    (UI shows progress screen)
didSubmitDocument   Core → UI    (UI hides progress, advances)
```

Where `<X>` is one of `GovernmentId`, `Selfie`, `Geolocation`, `Nfc`. For email/phone/OTP steps the UI shows a text-entry screen instead of a capture provider and skips the `capture<X>` / `didCapture<X>` legs.

**Progress screen lifecycle**:
- Show after `submit<X>`.
- Hide on `didSubmitDocument`, `didCompleteSubmission`, or the next `shouldCapture<X>`.
