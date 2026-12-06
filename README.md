# AM to CapCut Converter — Android prototype 0.1

This is an initial Android Studio source project with a GitHub Actions workflow.

## Build APK on GitHub (no laptop build required)
1. Create a new empty repository on GitHub.
2. Upload all files and folders from this project ZIP to the repository root. Make sure the `.github/workflows/android-build.yml` file is included.
3. Use the repository's **Actions** tab.
4. Select **Build Android APK**, then click **Run workflow**. A push to `main` also triggers a build.
5. When the workflow completes, open the run and download the `AM-to-CapCut-debug-APK` artifact.
6. Extract the downloaded artifact ZIP; install `app-debug.apk` on Android.

## What works in this prototype
- Opens an Alight Motion XML document using Android's document picker.
- Parses basic scene metadata, shape count, keyframe count, bookmarks, audio/media declarations, and effect IDs.
- Displays an inspection report.

## Not implemented yet
- Reconstructing Alight Motion easing curves and nested scenes.
- Rendering/baking every Alight Motion effect.
- Mapping layers and effects to CapCut's project format.
- Writing a native CapCut project or verifying import in CapCut Android/PC.

The XML stores media content URIs from the source device. Select the corresponding media files separately. This prototype does not assume assets are embedded in the XML.
