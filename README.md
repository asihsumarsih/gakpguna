# AM to CapCut Converter — Android prototype 0.1

This is the initial Android Studio source project.

## What works
- Opens an Alight Motion XML document using Android's document picker.
- Parses basic scene metadata, shape count, keyframe count, bookmarks, audio/media declarations, and effect IDs.
- Displays an inspection report.

## Not implemented yet
- Reconstructing Alight Motion easing curves and nested scenes.
- Rendering/baking every Alight Motion effect.
- Mapping layers and effects to CapCut's private project format.
- Writing a native CapCut project or verifying import in CapCut Android/PC.
- APK compilation/signing.

The XML stores media content URIs from the source device. The user must select the corresponding image/audio/video files separately. This prototype does not assume those assets are embedded in the XML.

## Build
Open this folder in Android Studio (Giraffe or newer), install Android SDK 35, and run the `app` configuration. Gradle wrapper is not included in this first source drop; Android Studio can generate/sync it using its configured Gradle installation.
