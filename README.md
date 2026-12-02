# ModelHealthCapture

The Model Health camera for your iOS app. A phone pairs with a Model Health session by QR code, records when
the session starts a trial and uploads every recording, with the recording settings Model Health's 3D
reconstruction needs. You build the UI.

## Requirements

- iOS 15+ (iPhone or iPad)
- Xcode 16+
- A physical device for recording (the simulator has no camera)

## Installation

### Swift Package Manager

In Xcode: **File > Add Package Dependencies**, enter:

```
https://github.com/model-health/model-health-capture-swift
```

Or add it to your `Package.swift`:

```swift
dependencies: [
    .package(url: "https://github.com/model-health/model-health-capture-swift",
             .upToNextMinor(from: "0.1.0"))
]
```

Then add the `ModelHealthCapture` product to your target.

## What your app must do

1. Add usage texts to Info.plist: `NSCameraUsageDescription` (recording and scanning the session QR code) and
   `NSMicrophoneUsageDescription` (the audio track of each recording). Without camera access `prepare()`
   throws; without microphone access recordings have no sound.
2. Call `CaptureCamera.cleanUpOnLaunch()` once at launch, before creating the camera.
3. Forward universal links to `handleIncomingURL(_:)` (it returns `false` for links that are not for the SDK).
4. Keep the screen awake (`isIdleTimerDisabled`) while connected or recording, lock the capture screen to
   portrait, and stay in the foreground while videos upload.

## Quick start

```swift
import ModelHealthCapture

// At launch, on the main actor:
CaptureCamera.cleanUpOnLaunch()
let camera = try CaptureCamera()  // keep one camera for the app's lifetime

Task { @MainActor in
    try await camera.prepare()  // camera and microphone permission, capture session
    view.layer.insertSublayer(camera.previewLayer, at: 0)
    camera.previewLayer.frame = view.bounds

    for await code in camera.detectedQRCodes {  // the QR code shown by the Model Health web app
        try? await camera.connect(qrCode: code)
    }
}

Task { @MainActor in
    for await state in camera.states { print(state) }  // idle, connected, recording, expired
}
```

Recording is driven by the session: once connected, the phone starts and stops with each trial and uploads the
video on its own. `events`, `uploadProgress` and `pendingVideos` report what happens. The SDK is a binary built
with library evolution, so add `@unknown default` when you switch over its enums.

## Documentation

Full documentation: [sdk.modelhealth.io/docs/camera-sdk](https://sdk.modelhealth.io/docs/camera-sdk/overview), with the
[API reference](https://sdk.modelhealth.io/capture-swift/documentation/modelhealthcapture/). Release notes are in
[CHANGELOG.md](CHANGELOG.md).

## License

Apache License 2.0. See [LICENSE](LICENSE).
