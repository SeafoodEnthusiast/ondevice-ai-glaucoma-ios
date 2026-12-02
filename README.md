# On-Device AI Glaucoma Screening (iOS) — Selected Personal Contributions

This repository contains **15 Swift source files that I personally authored** as part of a larger cross-functional team project (**Glauma** — an iOS proof-of-concept for on-device AI glaucoma screening) built at the **Apple Developer Academy @ BINUS, Tangerang**.

> **Scope note:** The full application is a collaborative team codebase that also includes modules built by teammates (CoreML segmentation inference, OpenCV image preprocessing, onboarding flows, and detailed contour overlays). I extracted only the components I owned into this repository for transparent code review.

---

## Project Context

Early glaucoma screening relies on measuring the vertical Cup-to-Disc Ratio (`vCDR`) from retinal fundus images. Our team built an iOS proof-of-concept that captures bilateral retinal photos (Left Eye / OS and Right Eye / OD), runs an on-device CoreML segmentation model offline, and outputs a structured clinical overview report.

Within the engineering team, I owned three areas of the iOS codebase:
1. **Camera Capture & Bilateral Scanning Flow (`AVFoundation` + `MVVM`)**
2. **Relational Local Persistence & File Storage (`SwiftData` + `FileManager`)**
3. **Report Overview UI & JPG Export Pipeline (`SwiftUI` + `Photos`)**

## What I Built

### 1. Camera Capture & Guided Bilateral Scanning
- **`CameraService.swift`**: Encapsulates `AVCaptureSession` and `AVCapturePhotoCaptureDelegate` on a dedicated serial dispatch queue (`glaucoscan.camera`). Handles device lifecycle, 1x–4x optical/digital zoom bounds, focus adjustments, torch control, and photo capture state publishing.
- **`ScanViewModel.swift`**: `@MainActor` MVVM state manager orchestrating the bilateral (OS → OD) screening workflow—supporting both live camera capture and `PhotosUI` gallery imports, photo review/retake states, async handoff to the team's `ImageInferenceService`, error recovery, and `ScreeningSession` assembly.
- **`ScanView.swift`**, **`FocusSquareView.swift`**, **`EyeSelectorBar.swift`**, **`ImageReviewView.swift`**: SwiftUI views for live scanning, left/right eye switching, tap-to-focus feedback, and pre-inference photo verification.

### 2. Relational Local Persistence & On-Device Image Storage
Designed a normalized **SwiftData** hierarchy with explicit `.cascade` delete rules to keep clinical session records structured offline: each `PatientEntity` owns multiple `ScreeningSessionEntity` records, which branch into per-eye `EyeExaminationEntity` records (each linked to an `AnalysisRunEntity` storing `verticalCDR` and mask paths) and exported `ReportEntity` files.

- **`PatientEntity.swift`**: Stores patient demographics with computed `age` and cascading session relationships.
- **`ScreeningSessionEntity.swift`**, **`EyeExaminationEntity.swift`**, **`AnalysisRunEntity.swift`**, **`ReportEntity.swift`**: Track multi-eye examinations, AI inference metadata (`modelVersion`, `verticalCDR`, `cdrCategory`, error codes/messages), and exported report references.
- **`LocalFileStorage.swift`**: Singleton file manager that atomically writes captured retinal photos and exported images as 90%-quality JPEGs into the app's Documents directory, storing only relative file paths inside SwiftData to keep the database lightweight.

### 3. Clinical Report Presentation & Export
- **`ReportOverviewView.swift`**: Presents bilateral screening results and clinical summaries in a clean SwiftUI overview.
- **`ReportExportService.swift`** & **`ExportJPGsSheet.swift`**: Renders screening overview reports into shareable JPEG payloads (`ExportItem`) and exposes a native iOS export/save sheet.

## Repository Structure

```text
├── Portfolio_Swift_Files/
│   ├── CameraService.swift          # AVFoundation camera & capture
│   ├── ScanViewModel.swift          # Scan flow & inference handoff
│   ├── ScanView.swift               # Camera UI
│   ├── FocusSquareView.swift        # Tap-to-focus overlay
│   ├── EyeSelectorBar.swift         # Left/right eye switcher
│   ├── ImageReviewView.swift        # Photo review screen
│   ├── PatientEntity.swift          # SwiftData entities
│   ├── ScreeningSessionEntity.swift
│   ├── EyeExaminationEntity.swift
│   ├── AnalysisRunEntity.swift
│   ├── ReportEntity.swift
│   ├── LocalFileStorage.swift       # Local JPEG file storage
│   ├── ReportOverviewView.swift     # Report overview UI
│   ├── ReportExportService.swift    # JPEG export logic
│   └── ExportJPGsSheet.swift        # Share/export sheet
└── README.md
```

## Tech Stack

`Swift` · `SwiftUI` · `AVFoundation` · `PhotosUI` · `SwiftData` · `MVVM`

## Context

Extracted personal contributions from Challenge 7 at the **Apple Developer Academy @ BINUS, Tangerang** (2026).

---

**Alessandro Moreno Lawadinata**
[LinkedIn](https://linkedin.com/in/alessandro-moreno-lawadinata) · [GitHub](https://github.com/SeafoodEnthusiast)
