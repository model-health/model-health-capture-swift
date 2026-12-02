# Changelog

## 0.1.1

### Fixed

- Packaging fixes so the framework builds reliably in Xcode projects.

## 0.1.0

### Added

- First release of ModelHealthCapture, the Model Health camera for your iOS app. You build the UI; the SDK
  records and uploads the videos Model Health needs for its 3D analysis.
- `CaptureCamera`, the entry point: `prepare()` asks for camera and microphone access and sets up the capture
  session, `previewLayer` shows the camera, and `states` / `events` / `uploadProgress` report what happens.
- Pairing with a Model Health session from the QR code shown by the Model Health web app (`detectedQRCodes` and
  `connect(qrCode:)`), from a universal link (`handleIncomingURL(_:)`), or from a session status URL your
  backend provides (`connect(statusURL:)`). `disconnect()` leaves the session.
- Recording driven by the session: once connected, the phone starts and stops with each trial within about a
  second. Capture settings (resolution, frame rate, focus, stabilisation, orientation) are fixed to the values
  Model Health's 3D reconstruction needs. Videos have an audio track when microphone access is granted.
- Automatic uploads: every recording is stored on the phone and uploaded one at a time while your app is in the
  foreground, calibration videos first. Uploads resume after the app is relaunched and when the network comes
  back. `pendingVideos`, `retryUpload(_:)`, `stopUpload(_:)` and `deleteVideo(_:)` manage videos that need
  attention.
- `CaptureEvent.sessionUnavailable`: the session the camera is connected to no longer exists or does not accept
  your app. The camera keeps trying; call `disconnect()` and connect to another session.
- `CaptureConfiguration`: `allowedHosts`, `allowsInsecureSessionLinks` (local development only) and `logger`.
  The SDK logs nothing unless you pass a `CaptureLogger`, such as `OSCaptureLogger()`.
- `CaptureCamera.cleanUpOnLaunch()`, to call once at launch before creating the camera.
- A privacy manifest (`PrivacyInfo.xcprivacy`) that Xcode merges into your app's privacy report.
- Distributed as a binary XCFramework through Swift Package Manager. Requires iOS 15 or later.
