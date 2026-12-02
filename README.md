<p align="center"><img src="docs/assets/banner.svg" alt="TheOGPirateBot for Android" width="880"></p>

<h1 align="center">TheOGPirateBot for Android</h1>

<p align="center">
  <img src="docs/assets/app-icon.png" alt="TheOGPirateBot launcher icon" width="92"><br>
  An Android app for browsing TheOGPirateBot, built with Median.
</p>

<p align="center">
  <a href="https://github.com/GKExpo/TheOGPirateBot-apk/releases"><strong>Download the APK</strong></a>
  · <a href="https://theogpiratebot.online/">Open the website</a>
  · <a href="https://github.com/GKExpo/TheOGPirateBot-apk/issues">Report an app issue</a>
</p>

## About the app

The app opens [theogpiratebot.online](https://theogpiratebot.online/) inside an Android WebView. The site offers browsing and search for movies, TV, anime, and live sports. The app needs an internet connection to load the site. Playback and availability depend on the website and its third-party providers.

This repository contains distribution documentation for the Android build.

## Install

1. Open [GitHub Releases](https://github.com/GKExpo/TheOGPirateBot-apk/releases).
2. Expand **Assets** on the release page and download the `.apk` file.
3. Open the file on your Android device. If Android prompts for permission, allow installs from the app you used to open the file, then tap **Install**.
4. Open **TheOGPirateBot — Movies & TV** from your app drawer.

You can also install from a computer using [ADB](https://developer.android.com/tools/adb):

```powershell
adb install -r .\TheOGPirateBot-v1.0.0.apk
```

## Android build details

| Item | Value |
| --- | --- |
| Version | 1.0.0 (build 3) |
| Android requirement | Android 8.0 or newer (API 26+) |
| Target API | 36 |
| Package ID | `co.median.android.jbkjqbr` |
| APK size | 6,597,928 bytes (about 6.6 MB) |
| Build platform | Median |

On Windows, you can calculate the APK checksum before installing. Compare the output with the SHA-256 value in the release notes.

```powershell
Get-FileHash .\TheOGPirateBot-v1.0.0.apk -Algorithm SHA256
```

## Support

Include your Android version, APK version, and steps to reproduce when opening an [app issue](https://github.com/GKExpo/TheOGPirateBot-apk/issues).

For website policies and content requests, see the [Terms](https://theogpiratebot.online/terms), [Privacy Policy](https://theogpiratebot.online/privacy), and [DMCA page](https://theogpiratebot.online/dmca).
