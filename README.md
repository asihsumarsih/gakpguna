# SUJ PROJECT — Android prototype 0.1

## Build APK with GitHub Actions
1. Upload the contents of this folder to the repository root, or upload the folder itself.
2. Ensure `.github/workflows/android-build.yml` is present in the repository.
3. Open **Actions** → **Build SUJ PROJECT APK** → **Run workflow**.
4. Download the `SUJ-PROJECT-APK` artifact after a successful run.

## Current prototype functionality
- Select an Alight Motion XML file on Android.
- Parse basic project metadata, shapes, keyframes, bookmarks, audio/media declarations, and effect IDs.
- Display an inspection report.

## Not implemented yet
- Full Alight Motion effect rendering and keyframe baking.
- Conversion to a native CapCut project format.
- Validation by importing a generated project into CapCut.
