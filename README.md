# Chalk

<p align="center">
  <img src="logo.png" alt="Chalk Logo" width="180" height="180" style="border-radius: 20%;">
</p>

<p align="center">
  <strong>A native iOS/iPadOS drawing and note-taking app built with Swift and SwiftUI</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Platform-iOS%20%7C%20iPadOS-blue" alt="Platform">
  <img src="https://img.shields.io/badge/iOS-18.2+-green" alt="iOS Version">
  <img src="https://img.shields.io/badge/Swift-5.0+-orange" alt="Swift Version">
  <img src="https://img.shields.io/badge/License-MIT-green" alt="License">
</p>

---

## Overview

Chalk is a powerful drawing and note-taking application designed for iPad and iPhone. It combines the natural feel of Apple Pencil with intelligent features like handwriting recognition and AI-powered text enhancement.

## Features

### Drawing & Canvas
- **Infinite Canvas** — 10,000 x 10,000 point drawing surface with smooth panning and zooming
- **PencilKit Integration** — Native iOS drawing with pen, pencil, and eraser tools
- **Template Overlays** — Optional grid and lined paper backgrounds for structured notes

### Apple Pencil Pro Support
- **Pressure Sensitivity** — Natural stroke variation based on pencil pressure
- **Palm Rejection** — Draw comfortably without worrying about accidental touches
- **Squeeze Gesture** — Toggle between pen and eraser instantly
- **Two-Finger Tap** — Quick undo gesture support

### Canvas Elements
- **Image Support** — Add and manipulate photos on your canvas
- **Drag, Resize & Rotate** — Full gesture control for element positioning
- **Snap Guides** — Smart alignment when positioning elements
- **Z-Order Control** — Layer management for complex compositions

### Intelligent Features
- **Handwriting Recognition (OCR)** — Convert handwritten notes to text using Vision framework
- **Apple Intelligence Integration** — On-device AI for smart text formatting and cleanup
- **Markdown Export** — Export notes as structured markdown with proper headings and formatting
- **Multi-Language OCR** — Support for 11 languages including English, French, German, Spanish, Chinese, and Japanese

### Sync & Widgets
- **iCloud Sync** — Save and sync markdown exports to iCloud Drive
- **Home Screen Widgets** — Quick access to recent notes
- **Lock Screen Widgets** — Create new notes from your Lock Screen
- **Deep Linking** — Open specific notes via `chalk://` URL scheme

### Design
- **Catppuccin Macchiato Theme** — Beautiful dark mode aesthetic throughout the app
- **iOS Human Interface Guidelines** — Native iOS design patterns and interactions

## Technical Highlights

- **SwiftUI + UIKit Interop** — UIViewRepresentable wrappers for PencilKit integration
- **SwiftData** — Modern persistence with App Group sharing for widgets
- **Foundation Models** — iOS 26+ on-device language model integration
- **Vision Framework** — Advanced text recognition with confidence scoring
- **Coordinator Pattern** — Clean separation between SwiftUI and UIKit delegate callbacks

## Requirements

- iOS/iPadOS 18.2+
- Xcode 16.2+
- Apple Pencil (recommended for full feature set)

## Architecture

See [ARCHITECTURE.md](ARCHITECTURE.md) for detailed technical documentation.

## Screenshots

*Coming soon*

## Author

**Brandon Tate**

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.
