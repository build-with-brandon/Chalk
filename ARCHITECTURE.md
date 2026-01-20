# Architecture

## Overview

Chalk is built with SwiftUI as the primary UI framework, with UIKit integration for PencilKit drawing capabilities. The app follows a clean architecture pattern with clear separation between views, models, services, and utilities.

## Technology Stack

| Layer | Technology |
|-------|------------|
| UI Framework | SwiftUI + UIKit (PencilKit) |
| Persistence | SwiftData |
| OCR | Vision Framework |
| AI Enhancement | Foundation Models (iOS 26+) |
| Widget | WidgetKit + App Intents |
| Sync | iCloud Drive |

## Project Structure

```
Chalk/
├── ChalkApp.swift              # App entry point with SwiftData container
├── ContentView.swift           # Main navigation with note list
│
├── Models/
│   ├── NoteModel.swift         # SwiftData @Model for notes
│   ├── CanvasElement.swift     # Image element data model
│   └── WidgetData.swift        # Shared widget data structures
│
├── Views/
│   ├── NoteListView.swift      # Grid view of all notes
│   ├── NoteDetailView.swift    # Note editor with canvas
│   ├── NoteCanvasView.swift    # PKCanvasView wrapper
│   ├── SettingsView.swift      # App settings
│   └── Components/
│       ├── ToolbarView.swift       # Drawing tools UI
│       ├── ColorPickerView.swift   # Color palette
│       ├── ElementsOverlayView.swift   # Image overlay container
│       ├── DraggableImageView.swift    # Draggable image element
│       └── ResizeHandle.swift          # Corner resize handles
│
├── Services/
│   ├── OCRService.swift        # Vision framework OCR
│   ├── MarkdownConverter.swift # OCR to markdown conversion
│   ├── IntelligentProcessor.swift  # AI text enhancement
│   ├── ExportService.swift     # Markdown export with assets
│   └── CloudSyncService.swift  # iCloud Drive sync
│
├── Utilities/
│   ├── DeepLinkHandler.swift   # URL scheme handling
│   ├── PencilInteraction.swift # Apple Pencil gestures
│   ├── SnapGuideManager.swift  # Element alignment guides
│   └── ThemeManager.swift      # Catppuccin color palette
│
└── Resources/
    └── Assets.xcassets         # Colors, icons, images

ChalkWidgetExtension/
├── ChalkWidget.swift           # Home screen widgets
├── ChalkIntents.swift          # App Intents for widgets
└── WidgetUtilities.swift       # Shared widget helpers
```

## Core Components

### Canvas System

The drawing canvas is the heart of the app, implemented as a `UIViewRepresentable` wrapper around `PKCanvasView`.

```
┌─────────────────────────────────────────┐
│           NoteDetailView                │
│  ┌───────────────────────────────────┐  │
│  │         NoteCanvasView            │  │
│  │  ┌─────────────────────────────┐  │  │
│  │  │    UIView (container)       │  │  │
│  │  │  ┌───────────────────────┐  │  │  │
│  │  │  │    PKCanvasView       │  │  │  │
│  │  │  │   (drawing layer)     │  │  │  │
│  │  │  └───────────────────────┘  │  │  │
│  │  │  ┌───────────────────────┐  │  │  │
│  │  │  │ ElementsOverlayView   │  │  │  │
│  │  │  │  (images, clipped)    │  │  │  │
│  │  │  └───────────────────────┘  │  │  │
│  │  └─────────────────────────────┘  │  │
│  └───────────────────────────────────┘  │
└─────────────────────────────────────────┘
```

**Key characteristics:**
- Content size: 10,000 x 10,000 points (infinite canvas feel)
- Throttled auto-save: 500ms delay to avoid performance issues during drawing
- Coordinator pattern for delegate callbacks between SwiftUI and UIKit

### Coordinate System

Canvas elements use a dual-coordinate system:

- **Content Space** (0–10,000): Where elements are stored and persisted
- **Viewport Space**: What the user sees on screen

**Transformation formula:**
```
viewport_position = (content_position × zoom) - scroll_offset
```

This allows elements to scale and move correctly as the user pans and zooms the canvas.

### Elements Overlay

Canvas elements (images) are managed through a UIKit overlay above the PKCanvasView:

```
ElementsOverlayView (clipsToBounds: true)
├── DraggableImageView
│   ├── UIImageView
│   ├── Selection border (dashed)
│   └── ResizeHandle × 4 (corners)
├── DraggableImageView
└── ...
```

Each `DraggableImageView` supports:
- Pan gesture for dragging
- Rotation gesture
- Resize via corner handles
- Tap to select/deselect

### Data Persistence

**SwiftData Model:**
```swift
@Model
class Note {
    var id: UUID
    var title: String
    var timestamp: Date
    var tags: [String]

    @Attribute(.externalStorage) var drawingData: Data?
    @Attribute(.externalStorage) var elementsData: Data?
}
```

**App Group sharing:**
- Container: `group.com.btate.Chalk`
- Enables widget access to note data
- Stores preview thumbnails for widget display

## OCR Pipeline

The OCR system converts handwritten notes to structured markdown:

```
┌─────────────┐    ┌─────────────┐    ┌─────────────────┐    ┌──────────┐
│  PKDrawing  │ →  │  OCRService │ →  │MarkdownConverter│ →  │ Markdown │
│   (image)   │    │  (Vision)   │    │  (structure)    │    │  output  │
└─────────────┘    └─────────────┘    └─────────────────┘    └──────────┘
                          │                    │
                          ↓                    ↓
                   VNRecognizedText    Heading detection
                   with confidence     List formatting
                   scores              Table detection
```

### Vision Framework Integration

```swift
// OCRService performs text recognition
let request = VNRecognizeTextRequest()
request.recognitionLevel = .accurate
request.recognitionLanguages = ["en-US", "fr-FR", "de-DE", ...]
```

### Markdown Conversion

The converter analyzes bounding boxes to detect structure:

- **Headings**: Detected by relative text height (1.15× normal = H1, 1.10× = H2)
- **Lists**: Lines starting with bullets or numbers
- **Tables**: Grid-aligned text regions (minimum 2×2)

### AI Enhancement (iOS 26+)

On supported devices, Foundation Models provide on-device AI enhancement:

```swift
// IntelligentProcessor uses LanguageModelSession
let session = LanguageModelSession()
let response = try await session.respond(to: prompt)
```

Capabilities:
- Spelling correction from OCR errors
- Smart formatting and structure detection
- Contextual text cleanup

## Apple Pencil Integration

`PencilInteraction.swift` manages pencil-specific features:

| Gesture | Action |
|---------|--------|
| Squeeze | Toggle pen/eraser mode |
| Two-finger tap | Undo |
| Double-tap barrel | Tool toggle |

Haptic feedback provides confirmation for each gesture.

## Widget Architecture

The widget extension shares data with the main app via App Groups:

```
Main App                          Widget Extension
    │                                    │
    │  ┌─────────────────────────┐      │
    ├──│   App Group Container   │──────┤
    │  │  - RecentNoteData       │      │
    │  │  - Preview thumbnails   │      │
    │  └─────────────────────────┘      │
    │                                    │
    ↓                                    ↓
SwiftData                         TimelineProvider
ModelContainer                    reads shared data
```

**Widget types:**
- Small: Recent note preview
- Medium: Recent note with title
- Accessory (Lock Screen): Quick create button

## Deep Linking

URL scheme: `chalk://`

| URL | Action |
|-----|--------|
| `chalk://new-note` | Create and open new note |
| `chalk://open-note/{uuid}` | Open existing note by ID |

Handled by `DeepLinkHandler` which uses SwiftData `FetchDescriptor` to locate notes.

## Theme System

The app uses the Catppuccin Macchiato color palette, defined in `ThemeManager.swift`:

| Color | Usage |
|-------|-------|
| Base | App background |
| Surface0 | Card backgrounds |
| Surface1 | Elevated surfaces |
| Surface2 | Selected items |
| Mauve | Primary accent |
| Blue | Secondary accent |

Colors are also defined in the Asset Catalog for Interface Builder compatibility.

## Navigation

The app uses `NavigationStack` with type-safe routing:

```swift
enum AppRoute: Hashable {
    case noteDetail(Note)
    case settings
    case syncedFiles
}

@State private var navigationPath = NavigationPath()
```

## Performance Considerations

- **Auto-save throttling**: 500ms delay prevents excessive saves during drawing
- **External storage**: Large binary data (drawings, elements) stored outside main database
- **Image downsampling**: ImageIO used for efficient image resizing
- **Lazy loading**: Note previews generated on-demand

## Testing

```bash
# Run unit tests
xcodebuild test -project Chalk.xcodeproj -scheme Chalk \
    -destination 'platform=iOS Simulator,name=iPad Pro (12.9-inch)'
```

## Future Architecture Considerations

- **CloudKit sync**: Full note synchronization across devices
- **Collaboration**: Real-time multi-user editing
- **Plugin system**: Extensible tool and export format support
