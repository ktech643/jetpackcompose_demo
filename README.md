# Avatar Creation App - Jetpack Compose UI Milestone

A Jetpack Compose Android application demonstrating a basic avatar-creation UI flow. This is a UI-only milestone with no AI, backend, or image processing logic.

## Features

### ✅ Image Upload
- Select images from device gallery
- Display selected images in a preview area
- Built using Activity Result API for modern Android integration

### ✅ Preview Box
- 250x250dp container with rounded corners
- Shows selected image or placeholder state
- Clean, modern Material Design 3 styling

### ✅ Primary Action Button
- "Make My Homie" button with prominent styling
- Disabled when no image is selected
- Triggers simulated processing flow

### ✅ Loading State
- Circular progress indicator during processing
- All interactions disabled while loading
- Visual feedback for user

### ✅ Placeholder Result
- Static cartoon avatar placeholder after 3-second delay
- No AI generation - just a simple vector drawable
- Smooth transition from loading to result state

## Technical Implementation

### Architecture
- **Jetpack Compose**: Modern declarative UI framework
- **Material Design 3**: Latest design system components
- **State Management**: Compose state holders for UI state
- **Coroutines**: For handling the 3-second processing delay

### Key Components
- `MainActivity`: App entry point with Compose setup
- `AvatarCreationScreen`: Main composable implementing the avatar creation flow
- `ic_cartoon_avatar.xml`: Vector drawable placeholder result

### Dependencies
- Compose BOM: Latest stable Compose versions
- Activity Compose: For Activity Result API integration
- Coil: Image loading library for selected photos

## Build & Run

### Prerequisites
- Android Studio Arctic Fox or later
- Minimum SDK: API 29 (Android 10)
- Target SDK: API 36 (Android 16)

### Steps
1. Clone/download the project
2. Open in Android Studio
3. Sync Gradle files
4. Run on device/emulator (API 29+)

### Permissions
The app requests:
- `READ_EXTERNAL_STORAGE`: For accessing gallery images (legacy)
- `READ_MEDIA_IMAGES`: For accessing gallery images (Android 13+)

## Project Structure
```
app/
├── src/main/
│   ├── AndroidManifest.xml          # App manifest with permissions
│   ├── java/com/ktc/jetpack_demo/
│   │   ├── MainActivity.kt          # App entry point
│   │   └── ui/
│   │       ├── screens/
│   │       │   └── AvatarCreationScreen.kt  # Main UI composable
│   │       └── theme/               # Material Design theme
│   │           ├── Color.kt
│   │           ├── Theme.kt
│   │           └── Type.kt
│   └── res/drawable/
│       └── ic_cartoon_avatar.xml    # Placeholder avatar
└── build.gradle.kts                 # App dependencies
```

## UI Flow

1. **Initial State**: Empty preview box with placeholder text
2. **Image Selection**: User taps "Select Image" → gallery picker opens
3. **Preview**: Selected image displays in preview box
4. **Processing**: User taps "Make My Homie" → loading spinner shows
5. **Result**: After 3 seconds, cartoon avatar placeholder appears

## Constraints Met
- ✅ Jetpack Compose only
- ✅ No backend calls
- ✅ No AI logic
- ✅ Local UI state management
- ✅ Clean, readable, well-structured Compose code

## Future Considerations
This UI milestone provides the foundation for:
- Backend integration for actual avatar generation
- AI-powered image processing
- User account management
- Avatar customization options
- Social sharing features
