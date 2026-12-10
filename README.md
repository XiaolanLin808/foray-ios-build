# foray-ios-build

Build helper: compiles a Unity-exported Xcode project on a macOS runner and returns an unsigned iOS app.

1. Upload `xcode-project.tgz` (top folder `ios`) as a release asset.
2. Run the "Build iOS app (unsigned)" workflow with that release tag.
3. Download the `unsigned-app` artifact.
