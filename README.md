# Dragon Medical SpeechKit Android SDK Samples

This repository contains only Android SDK sample applications. The repository that contains the Android SDK package is [DMSK-Android](https://github.com/microsoftconnect/DMSK-Android).

## SDK version and compatibility

The sample sources are synchronized with the Android SDK package **7.0.16.1**.

The Android SDK is published to [Maven Central](https://central.sonatype.com/artifact/com.microsoft/dragon-speechkit-android) as `com.microsoft:dragon-speechkit-android`. The minimum version available on Maven Central is **7.0.16.1**. All samples consume the SDK from Maven Central:

```groovy
repositories {
    google()
    mavenCentral()
}

dependencies {
    implementation 'com.microsoft:dragon-speechkit-android:7.0.16.1'
}
```

The SDK's transitive dependencies (such as AndroidX, OkHttp, Jetpack Compose and the Kotlin standard library) are resolved automatically from its POM. To use a newer SDK release, update the version in the sample's `build.gradle`.

The new [Compose UI sample](samples/src/dm_speechkitcomposeuisample) requires **Release 2026.4 (7.0 R1) or higher**. It is not compatible with earlier SDK releases.

## Credentials

All samples use `ENTER_YOUR_ORGANIZATION_TOKEN` and `ENTER_YOUR_PARTNER_GUID` placeholders and the SDK's default server configuration. Supply your own credentials before opening a session. Retrieve the organization token through user settings or your backend rather than hard-coding it, and do not commit real credentials.

## Documentation

See the following pages for more information:

[Dragon Medical SpeechKit documentation](https://learn.microsoft.com/en-us/industry/healthcare/speechkit/)

[Android SDK help on Microsoft Learn](https://learn.microsoft.com/en-us/industry/healthcare/speechkit/android-sdk/)

[Set up Dragon Medical SpeechKit](https://learn.microsoft.com/en-us/industry/healthcare/speechkit/android-sdk/setup)
