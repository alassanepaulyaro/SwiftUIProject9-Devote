# Devote

A beautiful and intuitive daily task management app built with SwiftUI and Core Data. Devote helps you stay organized with a clean interface, smooth animations, and delightful user interactions.

<img src="Screenshot1.png" alt="Devote App Screenshot" width="393" height="852">

## Overview

Devote is a modern iOS application that demonstrates advanced SwiftUI techniques while providing a practical solution for daily task management. The app features a gradient-based UI design, haptic feedback, sound effects, and seamless dark/light mode switching.

## Features

- **Task Management**: Create, view, and delete daily tasks with ease
- **Core Data Integration**: Persistent storage for all your tasks
- **Dark/Light Mode**: Toggle between themes with a beautiful moon icon button
- **Sound Effects**: Delightful audio feedback for user interactions
- **Haptic Feedback**: Tactile responses enhance the user experience
- **Blur Effects**: Smooth visual transitions when creating new tasks
- **Custom Checkbox Style**: Elegant task completion interface
- **Gradient Design**: Beautiful pink-to-blue gradient throughout the app
- **Background Images**: Dynamic background that adapts to app state
- **Keyboard Management**: Smart keyboard dismissal for better UX

## Technical Stack

- **Framework**: SwiftUI
- **Database**: Core Data
- **Audio**: AVFoundation for sound playback
- **Design Pattern**: MVVM (Model-View-ViewModel)
- **iOS Compatibility**: iOS 14.0+
- **Language**: Swift 5

## Project Structure

```
SwiftUIProject9-Devote/
├── Model/
│   ├── Persistence.swift              # Core Data stack configuration
│   └── SwiftUIProject9_Devote.xcdatamodeld  # Core Data model
├── View/
│   ├── ContentView.swift              # Main app interface
│   ├── NewTaskItemView.swift          # Task creation view
│   ├── ListRowItemView.swift          # Individual task row
│   ├── BackgroundImageView.swift      # Dynamic background component
│   └── BlankView.swift                # Overlay for modal presentation
├── Utility/
│   ├── SoundPlayer.swift              # Audio playback functionality
│   └── Constant.swift                 # App-wide constants and utilities
├── Style/
│   └── CheckboxStyle.swift            # Custom checkbox button style
├── Extension/
│   └── HideKeyboardExtension.swift    # Keyboard dismissal helper
└── SwiftUIProject9_DevoteApp.swift    # App entry point
```

## Key Components

### Core Data

The app uses Core Data for persistent storage with the following entity:

- **Item**: Represents a task with properties:
  - `id`: Unique identifier (UUID)
  - `task`: Task description (String)
  - `completion`: Completion status (Boolean)
  - `timestamp`: Creation date (Date)

### Custom Features

1. **Sound System**: Implements AVAudioPlayer for interactive sound effects
   - "sound-ding" when adding new tasks
   - "sound-tap" when toggling dark mode

2. **Haptic Feedback**: Uses UINotificationFeedbackGenerator for tactile responses

3. **Gradient Theme**: Consistent pink-to-blue linear gradient across UI components

4. **Blur Effects**: Dynamic blur radius based on app state for depth perception

## Installation

1. Clone the repository:
```bash
git clone https://github.com/alassanepaulyaro/SwiftUIProject9-Devote.git
```

2. Open the project in Xcode:
```bash
cd SwiftUIProject9-Devote
open SwiftUIProject9-Devote.xcodeproj
```

3. Build and run the project (⌘R) on your simulator or device

## Requirements

- Xcode 13.0 or later
- iOS 14.0 or later
- macOS 11.0 or later (for development)

## Usage

1. **Create a Task**: Tap the "New Task" button to add a new task
2. **Complete a Task**: Tap the checkbox next to any task to mark it complete
3. **Delete a Task**: Swipe left on a task or tap "Edit" to enter edit mode
4. **Toggle Theme**: Tap the moon icon in the top right to switch between dark and light modes

## Development Features Implemented

- [x] Project setup with SwiftUI and Core Data
- [x] Core Data integration and persistence
- [x] Content view design with custom header
- [x] Task creation functionality
- [x] Custom UI components and styles
- [x] Blur effect on list view
- [x] Sound effect implementation
- [x] Haptic feedback integration
- [x] Button gestures with audio feedback
- [x] Dark and light mode support
- [x] Custom checkbox styling
- [x] Keyboard management

## Code Highlights

### App Entry Point
The app initializes Core Data and manages the global dark mode state:
```swift
@main
struct SwiftUIProject9_DevoteApp: App {
    let persistenceController = PersistenceController.shared
    @AppStorage("isDarkMode") var isDarkMode: Bool = false

    var body: some Scene {
        WindowGroup {
            ContentView()
                .environment(\.managedObjectContext, persistenceController.container.viewContext)
                .preferredColorScheme(isDarkMode ? .dark : .light)
        }
    }
}
```

### Persistence Layer
Core Data stack with preview support for SwiftUI previews:
```swift
static let shared = PersistenceController()
let container: NSPersistentContainer
```

## Architecture

The app follows SwiftUI best practices:

- **Separation of Concerns**: Views, Models, and Utilities are properly organized
- **Environment Objects**: Core Data context passed through environment
- **App Storage**: Persistent user preferences using @AppStorage
- **Fetch Requests**: Declarative data fetching with @FetchRequest
- **Reusable Components**: Modular view components for maintainability

## Future Enhancements

Potential features for future development:

- [ ] Task categories and tags
- [ ] Priority levels for tasks
- [ ] Search and filter functionality
- [ ] Task due dates and reminders
- [ ] Cloud sync with iCloud
- [ ] Widgets for home screen
- [ ] Apple Watch companion app
- [ ] Task statistics and insights

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the project
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## License

This project is available for educational purposes. Feel free to use and modify as needed.

## Author

**Yaro Paul**
- GitHub: [@alassanepaulyaro](https://github.com/alassanepaulyaro)

## Acknowledgments

- SwiftUI framework by Apple
- Core Data for persistent storage
- AVFoundation for audio capabilities

---

**Note**: This is a learning project demonstrating SwiftUI and Core Data integration. It showcases modern iOS development practices and UI/UX design patterns.
