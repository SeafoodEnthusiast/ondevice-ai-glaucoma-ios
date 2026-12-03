# On-Device AI Glaucoma Screening (iOS) — Selected Personal Contributions

This repository contains **15 Swift source files that I personally authored** as part of **Glauma**, a collaborative iOS proof-of-concept for offline glaucoma screening built at the Apple Developer Academy @ BINUS, Tangerang.

> **Scope note:** The full application is a cross-functional team codebase that also includes modules built by teammates (CoreML optic disc/cup segmentation inference, OpenCV preprocessing, NFC lens-frame detection, onboarding flows, and segmentation contour rendering). Only the components I directly owned are included here for transparent code review, so this repository is a standalone code showcase rather than a self-contained runnable Xcode project.

## Problem

Early glaucoma screening relies on measuring the vertical Cup-to-Disc Ratio (`vCDR`) from retinal fundus images. Capturing usable retinal photos on an iPhone with an attached optical lens introduces strict mobile-engineering requirements:

1. **Controlled capture under clinical constraints.** Operators need manual zoom, tap-to-focus/auto-exposure, and steady torch illumination while capturing both eyes sequentially (Left Eye / OS and Right Eye / OD).
2. **Offline-first clinical record keeping.** Screening sessions, patient demographics, fundus photos, and segmentation masks must stay structured locally on-device without relying on external servers.
3. **Shareable visual output.** After on-device AI analysis, operators need a clean bilateral report image showing both eyes, optic disc/cup overlays, `vCDR` values, and an AI disclaimer.

## Owned Modules

Within the engineering team, I owned three areas of the iOS codebase:

| Module | Key Files | Responsibility |
|---|---|---|
| Camera Capture & Bilateral Scanning | `CameraService.swift`, `ScanViewModel.swift`, `ScanView.swift`, `FocusSquareView.swift`, `EyeSelectorBar.swift`, `ImageReviewView.swift` | `AVFoundation` capture pipeline, 1x–4x zoom, tap-to-focus/exposure, torch, `PhotosUI` import, and bilateral OS/OD MVVM state orchestration |
| Relational Persistence & File Storage | `PatientEntity.swift`, `ScreeningSessionEntity.swift`, `EyeExaminationEntity.swift`, `AnalysisRunEntity.swift`, `ReportEntity.swift`, `LocalFileStorage.swift` | 5-entity normalized SwiftData schema with cascade deletes and atomic on-device JPEG/binary-mask storage |
| Report Overview & JPEG Export | `ReportOverviewView.swift`, `ReportExportService.swift`, `ExportJPGsSheet.swift` | Bilateral clinical summary UI, 3× `ImageRenderer` JPEG rendering with AI overlays/disclaimer, and `Photos` library export |

## Approach

### System Flow (My Modules & Team Integration Points)

```
┌────────────────────────────────────────┐
│  ScanView + EyeSelectorBar             │
│  CameraService (glaucoscan.camera)     │  1x–4x zoom, tap-to-focus, torch
│  PhotosUI gallery picker               │
└───────────────────┬────────────────────┘
                    │ captured / imported UIImage
                    ▼
┌────────────────────────────────────────┐
│  ImageReviewView (pinch/pan review)    │
│  ScanViewModel (@MainActor MVVM)       │ ──► ImageInferenceService (team CoreML)
│  OS → OD bilateral session assembly    │ ◄── vCDR + segmentation mask
└──────────┬────────────────────┬────────┘
           │                    │
           ▼                    ▼
┌────────────────────┐  ┌────────────────────────────────────────────┐
│  SwiftData (5      │  │  ReportOverviewView +                      │
│  entities) +       │  │  ReportExportService (3x ImageRenderer)    │
│  LocalFileStorage  │  │  → ExportJPGsSheet → Photos (.addOnly)     │
│  (atomic JPG/bin)  │  └────────────────────────────────────────────┘
└────────────────────┘
```

### Camera Capture & Bilateral Scanning

1. **Off-main-thread `AVCaptureSession` (`CameraService.swift`).** Camera configuration, session start/stop, torch control, and photo capture run on a dedicated serial `DispatchQueue` (`glaucoscan.camera`), while UI state (`isReady`, `capturedImage`, `currentZoomFactor`, `errorMessage`) publishes back to the main thread.
2. **Guided retinal capture controls.** Automatically enables max available torch `0.45 s` after the capture session starts running (required for fundus illumination), clamps optical/digital zoom between `1.0x` and `4.0x`, and supports tap-to-focus with continuous auto-exposure paired with an animated `FocusSquareView`.
3. **Bilateral MVVM orchestration (`ScanViewModel.swift`).** Coordinates Left Eye (OS) and Right Eye (OD) capture—supporting both live camera capture and `PhotosPickerItem` imports—handles pinch-to-zoom/pan pre-inference inspection (`ImageReviewView`), invokes `ImageInferenceService.predict(image:)`, and transitions to `ReportOverviewView` once both eyes complete.

### Relational Persistence & Local File Storage

Designed a normalized 5-entity **SwiftData** schema with explicit `.cascade` delete rules:

```
PatientEntity ──< ScreeningSessionEntity ──< EyeExaminationEntity ── AnalysisRunEntity
                                    │                                       │
                                    └──────────< ReportEntity >─────────────┘
```

- **`PatientEntity`** tracks demographics and computes `age` dynamically from `dateOfBirth`.
- **`ScreeningSessionEntity`** groups bilateral examinations and generated reports under a dated session.
- **`EyeExaminationEntity` & `AnalysisRunEntity`** record eye side, quality status, model version, `verticalCDR`, `cdrCategory`, error metadata, and relative paths to stored artifacts.
- **`LocalFileStorage.swift`** writes captured fundus photos as 90%-quality JPEGs (`.jpg`) and segmentation masks as raw byte arrays (`.bin`) to the Documents directory using `.atomic` writes, keeping SwiftData rows lightweight by storing only relative file paths.

### Report Overview & JPEG Export

- **`ReportOverviewView.swift`** displays bilateral screening results and clinical context in SwiftUI.
- **`ReportExportService.swift`** renders `SingleReportExportPage` offscreen using SwiftUI's `ImageRenderer` at `scale = 3` (`compressionQuality: 0.92`), compositing each eye's retinal image with its disc/cup segmentation overlay, `CDR` label, and AI disclaimer footer.
- **`ExportJPGsSheet.swift`** previews generated `ExportItem` payloads and saves selected JPEGs via `PHPhotoLibrary.requestAuthorization(for: .addOnly)` and `PHAssetCreationRequest`.

## Preview

<!-- Opsional: upload screenshot app ke repo lalu aktifkan blok di bawah -->
<!--
<p align="center">
  <img src="scan_screen.PNG" width="28%" alt="Glauma Scan Screen" />
  <img src="report_screen.PNG" width="28%" alt="Glauma Report Screen" />
</p>
-->

## Repository Structure

```
├── Portfolio_Swift_Files/
│   ├── CameraService.swift          # AVFoundation session, zoom, tap-to-focus, torch, photo capture
│   ├── ScanViewModel.swift          # @MainActor MVVM bilateral scan flow & inference handoff
│   ├── ScanView.swift               # Live camera & navigation container
│   ├── FocusSquareView.swift        # Animated tap-to-focus reticle
│   ├── EyeSelectorBar.swift         # Left/right eye switcher with capture status
│   ├── ImageReviewView.swift        # Pinch/pan pre-inference image review screen
│   ├── PatientEntity.swift          # SwiftData patient entity with computed age
│   ├── ScreeningSessionEntity.swift # SwiftData screening session entity
│   ├── EyeExaminationEntity.swift   # SwiftData per-eye examination entity
│   ├── AnalysisRunEntity.swift      # SwiftData ML inference metadata & mask paths
│   ├── ReportEntity.swift           # SwiftData exported report reference
│   ├── LocalFileStorage.swift       # Atomic FileManager storage for JPEGs and .bin masks
│   ├── ReportOverviewView.swift     # Bilateral clinical report UI
│   ├── ReportExportService.swift    # 3x ImageRenderer JPEG export & Photos saving
│   └── ExportJPGsSheet.swift        # Export preview & selection sheet
├── .gitignore
└── README.md
```

## Notes on Some Decisions

I kept binary payloads (high-resolution fundus JPEGs and 512×512 `[UInt8]` segmentation masks) out of SwiftData and stored only relative file paths pointing to `LocalFileStorage`. Writing files atomically to the Documents directory avoids bloating the SQLite store and prevents partial writes if the app terminates mid-save.

For photo export, `ReportExportService` requests `.addOnly` authorization from `PHPhotoLibrary` rather than full library access. Clinicians only need to save generated screening overviews, so requesting write-only access follows least-privilege privacy practices on iOS.

Looking back at this project, these are the things I would change first:

- **Dispatch `setZoom` and `focus(at:)` onto the camera serial queue.** In `CameraService.swift`, session lifecycle, torch, and photo capture all execute on `glaucoscan.camera`, while `setZoom` and `focus` currently lock `currentDevice` directly on the caller's thread. Routing every `AVCaptureDevice` mutation through `queue` removes any chance of a race with `session.stopRunning()`.
- **Inject `ImageInferenceService` and run CoreML prediction off the main actor.** `ScanViewModel.analyzeCurrentImage()` currently creates `try ImageInferenceService()` inside a `@MainActor` method on each eye scan. Injecting a shared protocol-backed service and moving inference to a background task avoids reloading the model per eye and keeps the UI thread completely free.
- **Wire `ScanViewModel` directly into SwiftData persistence with disk cleanup.** `saveCurrentSession()` currently builds in-memory POC structs; persisting directly via `ModelContext` and calling `LocalFileStorage.deleteFile` when entities cascade-delete would prevent orphaned `.jpg` and `.bin` files on disk.
- **Throw typed errors from `LocalFileStorage`.** Right now `saveImage` and `saveMask` log errors and return `nil`. Propagating typed `LocalizedError` values would let the UI surface storage failures explicitly.
- **Add protocol boundaries for unit testing.** Decoupling `ScanViewModel` from concrete `CameraService` and `ImageInferenceService` types would make bilateral state transitions (OS → OD, retake, error recovery) testable via `XCTest` without physical camera hardware.

## Tech Stack

Swift · SwiftUI · AVFoundation · Photos · PhotosUI · SwiftData · UIKit · MVVM · Xcode

## Context

Extracted personal iOS contributions from Challenge 7 (**Glauma**) at the Apple Developer Academy @ BINUS, Tangerang, October–November 2026.

Alessandro Moreno Lawadinata
[LinkedIn](https://www.linkedin.com/in/alessandro-moreno-lawadinata/) · [GitHub](https://github.com/SeafoodEnthusiast)
