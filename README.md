# TRB-HUB Mobile Companion App

> Lightweight Android companion app built to provide mobile access to the TRB-HUB document workflow system at Politeknik Maritim AMI Makassar.

![Kotlin](https://img.shields.io/badge/Kotlin-Android-purple)
![Android](https://img.shields.io/badge/Platform-Android-green)
![WebView](https://img.shields.io/badge/UI-WebView-blue)
![Backend](https://img.shields.io/badge/Backend-Laravel%2012%20%26%20Filament-red)

---

## Overview

TRB-HUB Mobile Companion App is an Android application designed to give users easier mobile access to the TRB-HUB system.

Instead of rebuilding the full platform as a native mobile product, this app uses a **WebView-based delivery approach** to provide a simple and efficient mobile experience connected to the existing Laravel backend.

This project was created to support the TRB-HUB ecosystem and make document-related workflows more accessible from Android devices.

---

## Positioning

This repository is intended as a **mobile companion app**, not a standalone core platform.

It is designed to:

- extend access to the existing TRB-HUB web system
- simplify mobile usage for document-related workflows
- provide a lightweight Android delivery layer
- support users who prefer mobile access over desktop browsing

---

## The Problem

In many internal systems, mobile access is often limited even when users need quick interactions such as:

- opening the system from a phone
- uploading required documents
- checking workflow progress
- downloading generated PDF files
- using the system without relying only on desktop access

A lightweight Android companion app helps reduce this friction.

---

## The Solution

This app solves that need by providing:

- a dedicated Android entry point for TRB-HUB
- WebView-based integration with the existing backend
- mobile-friendly access to document upload flow
- PDF download support
- lightweight packaging for easier distribution
- branded splash screen and adaptive app icon for a more polished mobile experience

---

## Key Features

- **Android WebView integration**
  - mobile access to the TRB-HUB system
- **Document upload access**
  - supports the existing backend workflow for document submission
- **PDF download support**
  - allows users to access generated report files
- **Splash screen**
  - improves branding and first-launch experience
- **Adaptive app icon**
  - cleaner Android launcher presentation

---

## Preview

> This repository focuses on the mobile implementation and build setup.  
> A full visual walkthrough of the TRB-HUB ecosystem is available in my portfolio.

### Option A — GIF Preview
![TRB-HUB Mobile Demo](docs/demo/trb-hub-mobile-preview.gif)

### Option B — Main Screenshot
<!-- ![TRB-HUB Mobile Preview](docs/screenshots/trb-hub-mobile-main.png) -->

### Portfolio & Contact
- **Portfolio:** https://your-portfolio-link.com
- **Contact:** your-email@example.com
- **Private walkthrough / collaboration:** available on request

---

## How It Fits Into the Main System

This app works as part of the broader **TRB-HUB ecosystem**:

- **Main web system** handles registration, OCR validation, document verification, cloud upload, and reporting
- **Mobile companion app** provides easier Android access to the same workflow

This makes the mobile app a practical delivery layer for users who need quick access from smartphones.

### Main Repository
- **TRB-HUB Web System:** https://github.com/Azemux26/trb-hub

---

## Technical Highlights

This project demonstrates:

- Android app packaging for an existing web-based system
- WebView-based mobile delivery strategy
- practical mobile extension of a Laravel backend
- user-access improvement without rebuilding the full backend logic
- lightweight application architecture for operational use

---

## Tech Stack

- **Kotlin**
- **Android WebView**
- **Android Studio / Gradle**
- **Laravel 12 & Filament backend** for the main system

---

## Build Requirements

Make sure your environment includes:

- Android Studio
- JDK compatible with the project Gradle setup
- Gradle sync enabled
- Android SDK installed

---

## Installation & Build

### 1. Clone Repository
```bash
git clone https://github.com/Azemux26/Trb-Hub-Mobile-App.git
cd Trb-Hub-Mobile-App
````

### 2. Open in Android Studio

Open the project folder using **Android Studio**.

### 3. Sync Gradle

Wait until all Gradle dependencies are synced successfully.

### 4. Build APK

From Android Studio:

```text
Build > Build APK(s)
```

You can also run the app directly on an emulator or physical Android device.

---

## Suggested Use Case

This type of app is useful when:

* an organization already has a web-based internal system
* users need simpler access from Android devices
* full native development is unnecessary for the current stage
* the goal is faster delivery with lower development overhead

---

## Why This Project Matters

This project demonstrates my ability to:

* extend a web platform into mobile access
* package operational systems into Android delivery
* connect frontend access strategy with an existing backend workflow
* create practical companion apps for internal/admin systems

It is especially relevant for institutions or businesses that want a **fast and practical mobile layer** for an existing system.

---

## Future Improvements

* native file picker enhancements
* better loading state and offline handling
* push notification support
* deeper integration with backend authentication flow
* improved Android UX for multi-step document workflows

---

## Author

**Rafli**
Backend Web Developer focused on Laravel-based information systems, workflow automation, and practical mobile extensions.

* GitHub: [https://github.com/Azemux26](https://github.com/Azemux26)
* Portfolio: [https://your-portfolio-link.com](https://your-portfolio-link.com)
* Email: [your-email@example.com](mailto:your-email@example.com)

---

## License

This project was developed for academic/research purposes related to the TRB-HUB ecosystem at Politeknik Maritim AMI Makassar.



[1]: https://github.com/Azemux26/Trb-Hub-Mobile-App "GitHub - Azemux26/Trb-Hub-Mobile-App: \"Aplikasi Android berbasis WebView untuk sistem TRB Hub Politeknik Maritim AMI Makassar. Mendukung fitur upload dokumen (OCR/Drive) dan download laporan PDF pendaftaran ujian TRB.\" · GitHub"
