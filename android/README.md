# 6PIN Android preview

This folder is reserved for the Android project preview build. The Android source ZIP should be committed at:

`android/6PIN-android.zip`

Expected ZIP layout: a top-level `6PIN/` directory containing `gradlew`, `settings.gradle.kts`, and the `app/` module.

After the ZIP is committed, GitHub Actions automatically builds a debug APK. The APK will be available under the workflow run's **Artifacts** section as `6PIN-preview-debug-apk`.

This is a preview build only. The uploaded project currently uses demo authentication and sample chat data; it is not a production-connected messaging client.
