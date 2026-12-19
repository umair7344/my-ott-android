# My OTT — Android TV starter project

This is a native Android Studio project targeting Android 9 (API 28) and later.

## Included
- Premium dark OTT home screen with TV-friendly focusable tiles.
- YouTube and ARY Plus opened in an in-app WebView (not an external browser).
- Integrated Media3/ExoPlayer playback for a direct authorized HLS/video URL.
- Guest-style stream playback without requiring an account.
- Landscape orientation and Android TV launcher category.

## Important service limitations
- YouTube's TV website may or may not allow playback in the device's WebView.
- ARY Plus may require Google Play Services, account authentication, regional availability, or supported DRM. This embedded web route is not guaranteed to work on every TV.
- Netflix generally requires its official supported app and DRM certification. This starter does not bypass Netflix DRM and does not claim Netflix playback inside this app.
- M3U playlist parsing and Xtream Codes account integration are not yet implemented; this first version accepts a direct stream URL.
- Use only streams and accounts you are authorized to access.

## Build
1. Install Android Studio on Windows.
2. Open this folder as an existing project.
3. Allow Gradle sync and install the Android SDK Platform 35.
4. Select Build > Build Bundle(s) / APK(s) > Build APK(s).
5. Install the generated APK on your Android TV. For your Android 9 TV, minimum API 28 is supported.

This is a starter application source project, not a prebuilt APK.
