# Fix Java 21 Compatibility (Upgrade to Gradle 8.7)

The build failed because the current environment is using Java 21, which is not supported by Gradle 7.5. This plan upgrades Gradle and the Android Gradle Plugin (AGP) to versions that support Java 21.

## User Review Required

> [!IMPORTANT]
> This upgrade moves the project to Gradle 8.7 and AGP 8.2.0. AGP 8.0+ introduces several breaking changes, including the requirement for a `namespace` in the `build.gradle` file and changes to how some properties are accessed.

## Proposed Changes

### Android Build Configuration

#### [MODIFY] [gradle-wrapper.properties](file:///C:/Users/Zephyrus/Desktop/quizler/destini-challenge-starting/android/gradle/wrapper/gradle-wrapper.properties)
- Update `distributionUrl` to `https\://services.gradle.org/distributions/gradle-8.7-all.zip`.

#### [MODIFY] [build.gradle (Project)](file:///C:/Users/Zephyrus/Desktop/quizler/destini-challenge-starting/android/build.gradle)
- Update Android Gradle Plugin version to `8.2.0`.

#### [MODIFY] [build.gradle (App)](file:///C:/Users/Zephyrus/Desktop/quizler/destini-challenge-starting/android/app/build.gradle)
- Add `namespace 'co.appbrewery.destinichallengestarting'` inside the `android` block.
- Update `compileOptions` to use `JavaVersion.VERSION_17` (required by AGP 8.x).
- Update `kotlinOptions` if applicable (though this project seems to be mostly Java/Flutter).

## Verification Plan

### Automated Tests
- Run `flutter build apk` or `flutter run` to verify that the build succeeds with Java 21.

### Manual Verification
- Ensure the app launches correctly on an emulator or device.
