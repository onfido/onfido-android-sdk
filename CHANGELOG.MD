# Change Log

This changelog documents all notable modifications made to the Android Smart Capture SDK over time. The purpose of this record is to provide transparency and traceability surrounding the evolution of the SDK.

The format is based on [Keep a Changelog](http://keepachangelog.com/en/1.0.0/)
and the SDK adheres to [Semantic Versioning](http://semver.org/spec/v2.0.0.html).

**Note**: When any of the string translations change, it will result in a MINOR version change. As a result, you are responsible for ensuring the correct layout if you are using custom translations. You can find more documentation on language localization [here](https://documentation.onfido.com/sdk/android/#language-localization)

## [24.2.0] - 2026-12-30

### Fixed

- Fixed typos and mistranslations in Spanish (es) document capture, face video and selfie retry strings

## [24.1.0] - 2026-12-14

### Added

- Added support for the Request Compliance Consent Studio task

### Fixed

- Fixed a crash (`NullPointerException`) on the document, selfie and video capture screens when the toolbar updated before the camera was ready
- Fixed the NIDAS face liveness step failing with "Permission denied" because the WebView refused camera access to the liveness page
- Fixed hosted web modules failing with a "Cannot read properties of null (reading 'getItem')" error because DOM storage (`localStorage`) was not enabled in the WebView
- Fixed Liveness video recordings with no audio by checking microphone availability, active calls and audio focus before and during recording, and showing an error when the microphone is silenced

## [24.0.0] - 2026-11-17

### Added

- Added support for additional document types in Studio workflows
- Added support for NFC reading of Bangladeshi passports

### Changed

- Updated Bouncy Castle version to 1.86

### Fixed

- Fixed missing space in the Italian retry screen subtitles for expired and custom documents
- Fixed a crash when returning from the document picker in the Proof of Address flow

## [23.11.0] - 2026-09-02

### Added

- Added address page capture for passports from supported countries

### Fixed

- Fixed an issue where the back button was not displayed on the first screen of a Studio workflow when the studio user flow exit feature was disabled

## [23.10.0] - 2026-08-03

### Added

- Added support for the Qualified Electronic Signature (QES) assurance level in the electronic signature flow

### Changed

- Documented the Android Gradle Plugin (AGP) 9.0.0 workaround for the duplicate `org.tensorflow.lite.support` namespace error from transitive LiteRT dependencies
- Removed the paper/folded document format option for Italian national identity cards ahead of its deprecation
- Added support for Irish Passport Card
- Addressed a security concern in the native `libNativeBridge.so` by upgrading the bundled OpenCV from 4.7.0 to 4.14.0. This removes the Intel ITT collector loader that could load a library from the fixed insecure `/data/local/tmp/` path into the host application process

### Fixed

- Fixed the Studio retry screen displaying custom text in the wrong language when using `.withLocale`

## [23.9.0] - 2026-06-23

### Changed

- Addressed security vulnerabilities (see [CVE-2025-8916](https://www.cve.org/CVERecord?id=CVE-2025-8916)) by upgrading BouncyCastle and removing the deprecated SpongyCastle dependency.

### Fixed

- Fixed web modules displaying incorrect language when using .withLocale

## [23.8.0] - 2026-05-19

### Added

- Added support for skipping the document selection screen in Studio workflows via custom inputs

### Changed

- Upgraded OkHttp version to 4.12.0

### Fixed

- Fixed WorkManager crash that happens with big payloads

## [23.7.0] - 2026-04-21

### Fixed

- Various stability improvements and bug fixes

## [23.6.0] - 2026-03-10

### Fixed

- Various stability improvements and bug fixes

## [23.5.0] - 2026-02-24

### Added

- Reading PIN‑protected data from NFC-capable Romanian ID cards

### Fixed

- Fixed unhandled errors in the native code that were causing the SDK to crash
- Fixed the color customization of the back button when shown in a Studio flow

## [23.4.0] - 2026-02-03

### Changed

- Improved camera compatibility with Android emulators for enhanced development and testing experience
- Enhanced accessibility for the country selection on the document selection screen
- Improved handling of camera not found errors. Now shows a user-friendly message when no camera is available
- Updating the retry task to be able to handle the POA case
- 
### Fixed

- Fixed `UndeliverableException` when closing the SDK during launch 
- Fixed the missing document video issue
- Fixed a blank screen issue on back press in the permissions screen

## [23.3.0] - 2025-11-18

### Fixed

- Improved handling of camera not found errors. Now shows a user-friendly message when no camera is available
- Fixed the missing document video issue

## [23.2.0] - 2025-09-04

### Changed

- Improved network error dialogs: confirming during upload now relaunches capture, while confirming on the confirmation screen retries upload instead of restarting capture

### Fixed

- Fixed app crash when starting face Video capture on some devices
- Fixed the watermark not being displayed on the document confirmation screen
- Fixed NFC scanning instructions for non-passport documents

## [23.1.0] - 2025-08-01

### Fixed

- Fixed customization color inheritance for an animation on Motion Intro screen

## [23.0.0] - 2025-07-29

### Added

- Bumped `compileSdk` and `targetSdk` to 35 
- Added support for 16KB page size

### Fixed

- Fixed a navigation bug on API 36 devices  

## [22.10.0] - 2025-07-03

### Changed

- Changed Store on-device biometrics task input to take an encrypted biometric token
- Upgraded CameraX from version 1.3.4 to version 1.4.2 to ensure compatibility with the latest features and improvement

### Fixed

- Fixed an issue where NFC didn't launch for several documents
- Fixed back navigation issue when permissions screen is the flow landing screen.

## [22.9.2] - 2025-06-17

### Changed

- Changed Store on-device biometrics task input to take an encrypted biometric token

## [22.9.1] - 2025-06-10

### Changed

- Implemented fallback to 16:9 video recording when 4:3 aspect ratio is unsupported. On certain devices and environments, the requested aspect ratio for video capture may not be supported, resulting in [a known error](https://issuetracker.google.com/issues/348499743) when no suitable resolution can be found. To prevent this issue and ensure reliable video recording, we automatically fall back to a default aspect ratio

### Fixed

- Fixed the missing document type and country result in the media callback
- Fixed an issue where the camera fallback mechanism did not function as expected

## [22.9.0] - 2025-06-03

### Changed

- Removed CAN disclaimer on the NFC intro screen

### Fixed

- Fixed a UI issue in the Proof of Address' country selection

## [22.8.0] - 2025-05-12

### Changed

- Added NFC instructions for the US passport

## [22.7.0] - 2025-04-17

### Added

- Added support for Studio 'Authentication: Motion' task

## [22.6.0] - 2025-04-01

### Fixed

- Fixed eID One-Time-Password verification screen refreshing while picking up verification code

## [22.5.0] - 2025-03-07

### Changed

- Replaced all instances of TensorFlow Lite with LiteRT

### Fixed

- Fixed a bug on the Proof of Address screens, where backward navigation was broken and layouts were overlapping
- Fixed back navigation on Selfie and Video

## [22.4.0] - 2025-02-25

### Fixed

- Fixed an infinite loading screen after navigating back from the NFC screen in Studio
- Fixed an issue where the close icon was not visible on the Document Capture screen in Studio
- Fixed lifecycle-related issues on the Document Capture screen

## [22.3.1] - 2025-02-12

### Fixed

- Fixed a couple of visual bugs in the Proof of Address screens, where buttons were not correctly rounded and the secondary button was shown with a wrong black background

## [22.3.0] - 2025-01-27

### Added
- Added 'onfidoColorMotionHeadTurnCompletedTick' and 'onfidoColorMotionHeadTurnCompletedTickBackground' attributes for Motion completion tick UI customization 

### Changed

- Ensured font consistency across native and web modules
- Improved the accessibility around the NFC scanning process
- Cleared document files from cache after capture to optimize storage
- Updated the steps on the NFC intro screen

### Fixed

- Fixed translations for Selfie when launched via Studio
- Fixed possible conflicts with default Android FileProvider
- Fixed issue preventing back navigation to the document selection screen from the document capture screen in Studio flows

## [22.2.1] - 2024-12-30

### Fixed

- Fixed a crash in the document capture feature when camera is not available

## [22.2.0] - 2024-12-18

### Added

- Added an informative prompt for users indicating the need to realign the device if the NFC connection is lost during chip authentication
- Added the accessibility announcement for the error and warning icons on the document capture confirmation screen

### Changed

- Changed Ukraine endonym from Ukraїna to Україна

### Fixed

- Fixed an infinite loading issue on back press in the Studio workflow permissions screen
- Fixed a custom theming issue for the OTP (One-Time-Password), QES (Qualified Electronic Signature) and Proof of Address modules
- Fixed a bug with permission handling when the user has permanently denied the permissions

## [22.1.1] - 2025-01-07

### Fixed

- Fixed a crash in the document capture feature when camera is not available

## [22.1.0] - 2024-12-02

### Added

- Added API to skip Motion Intro screen in Classic flow via `.withIntro(false)`
- Added a deprecation warning log for usage of manually-generated SDK tokens (in favour of using Studio tokens) alongside `workflowRunIDs`

### Changed

- Handled an option to skip Motion Intro screen in Studio flow
- The countries listed in the country selection screen are now localized in the device's configured locale

### Fixed

- Fixed minor bugs with the new Capture codebase
- Fixed document capture showing document type screen after capturing document and moving to next step
- Fixed a publication issue within our SDK modules, which caused our `.aar`s to be missing from Maven central for the `onfido-capture-sdk` module (none of the other modules were impacted). Consequently, SDK integrations that were only importing this dependency were failing to compile: the dependencies were not correctly pulled and therefore imports were failing. Note: this was only happening when *not* using Onfido Studio (i.e. the `onfido-workflow` dependency being added was masking/working around the problem)
- Fixed a crash caused by a certain setup including aggressive Proguard rules. Note: only one customer was affected

## [21.2.2] - 2024-11-11

### Fixed

- Fixed a native-level crash occurring during emulator-based testing

## [22.0.0] - 2024-09-19

### Added

- Updated the Proof of Address module to the latest functionality

### Changed

- Updated the Kotlin version used from 1.7 to 1.9, as well as the Java version from 8 to 11
- Renamed `OnfidoActivityTheme` to `OnfidoLightTheme` for consistency with `OnfidoDarkTheme`. Also dropped `attr` suffix from font family theme attributes for consistency with other attribute names

### Removed

- Removed `withBaseUrl` API from the `OnfidoConfig` public APIs
- Removed deprecated APIs. Refer to our [migration guide](https://documentation.onfido.com/sdk/android/migration/#2120---2200) for specific details
- Removed unused translations keys. Refer to our [migration guide](https://documentation.onfido.com/sdk/android/migration/#2120---2200) for specific details

## [21.2.1] - 2024-09-27

### Added

- Added `type`, `issuing_country` and `side` metadata to document video uploads

### Fixed

- Fixed a publication issue within our SDK modules, which caused our `.aar`s to be missing from Maven central for the `onfido-capture-sdk` module (none of the other modules were impacted). Consequently, SDK integrations that were only importing this dependency were failing to compile: the dependencies were not correctly pulled and therefore imports were failing. Note: this was only happening when *not* using Onfido Studio (i.e. the `onfido-workflow` dependency being added was masking/working around the problem)

## [21.2.0] - 2024-09-03

### Added

- Added `BiometricTokenCallback` for handling biometric token on the client's side

### Changed

- Removed Motion confirmation screen
- Updated the Studio retry step to support all languages
- Updated the Studio retry step to support custom translations
- Clarified the error message with improved customer guidance and UX when Liveness video upload fails due to large file size

### Fixed

- Fixed the issue where a 'No Face Detection' warning was incorrectly displayed on devices that do not support face detection
- Fixed the issue when the document capture Studio task was not completing for clients with Document Video report disabled
- Fixed the Studio Retry task behaviour which was incorrectly resulting in "Unsupported Task" error messages and/or infinite loading screens
- Fixed an issue where the Studio flows terminate when the user completes or skips NFC 

## [21.1.0] - 2024-08-15

### Changed

- Removed the hardcoded support document list
- Updated NFC scanning UI and improved product copy and translations for a better user experience
- Enhanced Media Callback logic: The SDK now sends a cropped image after document capture rather than the full image, based on the position of the document. This will optimize the SDK’s performance and enhance the accuracy of the image capture

### Fixed

- Fixed the error where dark mode was not working on the QES screen
- Fixed the back navigation from the permissions screen in Studio flows

## [21.0.1] - 2024-07-29

### Fixed

- Modified the video upload process to ensure ETSI compliance

## [21.0.0] - 2024-07-25

### Added

- Added support for [Electronic ID Verification](https://documentation.onfido.com/guide/eid-verification/) (eID)
- Added a fallback for any unsupported Studio task to fallback to as a capture module

### Changed

- Deprecated APIs are now marked with Error deprecation Level
- Bumped Android target SDK version to 34. This update indirectly means that Java version 17 is required to build the project. Find more details [here](https://developer.android.com/build/jdks)
- Updated JMRTD and SCUBA library versions to latest, to account for the deprecated functions on Android API 34

### Fixed

- Fixed an issue with the `TokenExpirationHandler` for Studio, where the `onException` callback was triggered instead of the refresh token set in the expiration handler
- Fixed a crash when user enables NFC after entering the NFC intro screen

### Removed

- Removed deprecated Motion capture fallback API
- Removed the deprecated `withNFCReadFeature` and `disableNFC` attributes

## [20.5.0] - 2024-07-02

### Added

- Added `withNFC(Disabled, Optional, Required)` when configuring NFC in `OnfidoConfig`
- Added handling for the Studio workflows with abandoned or error state
- Added Proguard rules for `androidx.window` Sidecar classes to avoid them being removed by R8 which causes crashes in some devices with abstract method `void androidx.window.sidecar.SidecarInterface$SidecarCallback.onDeviceStateChanged`

### Deprecated

- Deprecated `disableNFC()`, use `withNFC(NFCOptions.Disabled)` instead. Refer to our [migration guide](https://documentation.onfido.com/sdk/android/migration/#2040---2050)

### Fixed

- Fixed the ANR (Application Not Responding) issue that occurred when NFC scanning was canceled
- Fixed tapping back from proof of address landing page exits the flow

## [20.2.2] - 2024-06-25

### Fixed

- Improved the user experience to eliminate the need for retries when a camera error occurs, resolving the issue where users were prompted with "Document capture didn't work. Please try again."

## [20.3.1] - 2024-06-03

### Fixed

- Removed all toolbar titles from classic and studio
- Fixed `ImageCaptureException` (shutter button disappears) during Document capture

## [20.4.0] - 2024-05-27

### Added

- Added haptic feedback for NFC
- Implemented user flow exit button on studio flows

### Changed

- Updated NFC intro instructions
- Handled the NFC scanning interruption. The NFC scanning process will resume from the point where the user left off

### Fixed

- Fixed `LoadingFragment IllegalStateException` on capture screen
- Fixed the issue where the shutter button would disappear during document capture
- Updated the search icon's stroke color attribute from `onfidoColorContentMain` to `onfidoColorIconStroke` to align with other icons and improve UI customization. This icon is used in the country selection screen
- Fixed Proof of Address file not found crash
- Fixed an issue where the token expiration handler was not called for Studio integrations

## [20.3.0] - 2024-05-15

### Added

- Implemented user flow exit button on Studio flows

## [20.2.1] - 2024-06-04

### Fixed

- Fixed the issue where the shutter button would disappear during document capture

## [20.2.0] - 2024-04-16

### Changed

- Internal functionality enhancements

## [20.1.0] - 2024-04-08

### Added

- Added missing `VIEW` event type to analytics documentation
- Added a `ContentProvider` so that the initialization of the Onfido process happens earlier than any other potential Android component

### Changed

- Integrated CameraX into the Motion feature

### Fixed

- Fixed upload error for Kosovo documents
- Fixed an accessibility issue in the country selection screen, where the 'Can't find your country' button used to behave incorrectly
- Fixed the Search icon not visible in dark mode
- Fixed a crash at SDK initialization time for customers using WebViews and initializing their directory inside the `onCreate` method of the `Application` class
- Fixed `IllegalStateException` when launching SDK
- Fixed displaying problems with the "Invalid file" dialog in the Proof of Address flows 
- Fixed Liveness back navigation
- Fixed hidden non functional back button in Studio flows
- Fixed crash in Motion Upload screen when recovered from process death
- Fixed accessibility issues around focus for TalkBack navigation
- Enabled Accessibility system wide set font sizes on camera screen texts

## [20.0.2] - 2024-03-25

### Fixed

- Fixed an issue where a `NoSuchFieldError` error occurred when utilizing Gradle plugin version 8.3 or later

## [20.0.1] - 2024-03-21

### Fixed

- Fixed an issue where a wrong `onException` callback was called instead of `onUserExited` when launching a Studio workflow and navigating backwards
- Fixed biometric features integrity signing

## [20.0.0] - 2024-03-04

### Changed

- Separated Onfido SDK and Workflow APIs to `onfido-public-api` and `onfido-workflow-api` respectively, with no API or integration change
- Updated documentation on how to integrate and use the SDK as a Dynamic Feature Module
- Improved Resolution Selection Algorithm

### Removed

- Removed `dfm-base` module and merged it with `onfido-public-api`

### Fixed

- Fixed visible toolbar back navigation while SDK is initializing
- Fixed a crash due to a `FileNotFoundException`, when launching Motion on certain devices by disabling compression of essential asset files

## [19.6.1] - 2024-02-29

### Changed

- Improved Resolution Selection Algorithm

## [19.4.4] - 2024-02-12

### Changed

- Improved resolution selection algorithm

## [19.6.0] - 2024-01-29

### Added

- Added support for NFC required flow
- Implemented waiting screens improvements for uploading and checking image quality

### Changed

- Improved waiting screens UX for Studio flows
- Removed the redundant toolbar title in document selection screen in Studio flows
- Optimized Motion preview face frame for tablets and foldable devices

### Fixed

- Enhanced the stability of the SDK during initial startup and when resuming after being in the background. This update ensures a smoother, more reliable experience both when launching the app and returning to it after multitasking.
- Fixed Camera lifecyle related issues
- Fixed broken theme after restoring state in document selection screen

## [19.4.3] - 2024-01-18

### Fixed

- Fixed Camera Lifecycle Related Issues
- Enhanced the stability of the SDK during initial startup and when resuming after being in the background. This update ensures a smoother, more reliable experience both when launching the app and returning to it after multitasking

## [19.5.0] - 2023-12-04

### Added

- Expanded Studio to support the integration of Qualified Electronic Signature (QES) and One-Time Password (OTP) capture steps
- Added an uploading view while uploading Proof of Address documents
- Added Proguard rules for Retrofit to support R8 full mode according to the R8 [FAQ](https://r8.googlesource.com/r8/+/refs/heads/master/compatibility-faq.md)
- Added `dontwarn` for our internal dagger shadow classes to Proguard rules
- Added a new sample app in Kotlin

### Changed

- Improved Motion camera preview to support different screen form factors and fix Android 14 Beta compatibility issue
- Updated the Consumer Proguard rules (`consumer-proguard-rules.pro`) to keep DTO serializers of the Kotlinx serialization library (version 1.3.1)

### Fixed

- Forced and lowered the `kotlinx-serialization-json` library version to `1.3.1` to be more compatible for customer integrators using lower versions
- Fixed unmute button height animation in Video capture confirmation screen
- Fixed flow termination when user clicks cancel during NFC scanning process
- Fixed an issue with the Submit button being visible on document confirmation screen when image quality error is returned for the first time
- Fixed a Studio issue where, in case the capture was cancelled by the user, the `onError` callback was being triggered instead of `userExited` in a specific navigation scenario
- Fixed a Studio issue where the `workflow-run-id` was kept between successive executions of the same workflow
- Fixed NPE occurring during `isOnfidoProcess` check
- Fixed crashes during the Proof of Address capture
- Fixed missing translation for voice-over text on selfie preview screen
- Fixed infinite loading after document capture when the SDK is sent to the background

## [19.4.2] - 2023-11-10

### Fixed

- Fixed flow termination when user clicks cancel during NFC scanning process
- Fixed an issue with the Submit button being visible on document confirmation screen when image quality error is returned for the first time
- Forced and lowered the `kotlinx-serialization-json` library version to `1.3.1` to be more compatible for customer integrators using lower versions.
- Fixed a Studio issue where the workflow-run-id was kept between successive executions of the same workflow

### Changed

- Updated the Consumer Proguard rules (`consumer-proguard-rules.pro`) to keep DTO serializers of the Kotlinx serialization library (version 1.3.1)

## [19.4.1] - 2023-11-03

### Fixed

- Fixed crashes during the Proof of Address capture
- Fixed NPE occurring during `isOnfidoProcess` check

## [19.4.0] - 2023-10-31

### Changed

- Replaced `com.google.android.play:core` library with a more specific `com.google.android.play:feature-delivery` library for Dynamic Feature Module compatibility

### Fixed

- Fixed Motion Capture screen restoration after Camera/Mic permissions being removed 

## [19.3.1] - 2023-11-15

### Fixed

- Fixed a Studio issue where the workflow-run-id was kept between successive executions of the same workflow
- Fixed a flow termination issue when the user clicked on Cancel during the NFC scanning process
- Fixed an issue with the Submit button being visible on document confirmation screen when image quality error is returned for the first time

## [19.3.0] - 2023-10-09

### Added

- Added a new artifact to facilitate integration in Dynamic Feature Modules
- Added `installActivity` to allow Dynamic Feature Modules

### Changed

- Increased Motion device coverage to devices that don't have Play Services
- The compile sdk version has been upgraded to 33 to meet Google Play's target API level requirement

### Fixed

- Fixed the Out of Memory issue encountered during captured image confirmation
- Replaced direct usage of Json serializer with our globally configured instance
- Fixed background customization issue in capture confirmation screen
- Used TextureView to workaround Android 14 Beta crashes in SurfaceView

## [19.2.1] - 2023-08-29

### Changed

- Updated serializers to supported lower versions of the `Kotlinx.Serialization` library

### Fixed

- Fixed UI customization issues

## [19.2.0] - 2023-08-22

### Changed

- Fixed the extended white screen issue when the SDK flow starts and finishes

### Fixed

- Fixed an issue where driving license was not displayed for Haiti

## [19.1.0] - 2023-07-26

### Added

- Introduced `withTheme(theme)` which enables you to either force set a dark/light theme, or follow the device’s system setting. More details can be found [here](https://documentation.onfido.com/sdk/android/#ui-customization)
- Added theme selection to Onfido SDK's public APIs

### Changed

- Added NFC dependencies to the SDK by default. Please check documentation if you don't need NFC and want to exclude corresponding dependencies

### Removed

- Removed `Multiple substitutions specified in non-positional format of string resource` warnings

### Fixed

- Fixed an issue where the last two countries in the country selection list are not visible
- Fixed the `BadTokenException` crashes that occurred when users moved the app to the background while capturing
- Fixed the crash occurs when decoding bitmap
- Fixed the Fatal 6 signal error after the document capture
- Fixed `IllegalArgumentException` crash occurring during image cropping operations
- Fixed 'CameraDevice was already closed' crashes, occurring when leaving the camera screen right after opening it
- Fixed infinite loop issue on document capture with Redmi phones

## [19.0.0] - 2023-06-21

### Added

- Added payload signing for Selfie and Liveness 1.0 (aka Video)
- Updated Consent screen. Disabled Accept and Reject buttons until the consent is read
- Added `isOnfidoProcess` extension function to the Application class to prevent reinitialization in the custom application classes. More info [here](https://documentation.onfido.com/sdk/android/#custom-application-class)

### Changed

- Enabled NFC by default in `OnfidoConfig`. Added `disableNFC()` for disabling it
- Updated supported locales in public documentation
- Updated OpenCV library version to 4.7.0
- Added all translations to Github public documentation

### Fixed

- Fixed transparent PDF rendering issue in the PoA screen
- Fixed recording completion on Android 5 Samsung Galaxy 4 for Motion

### Removed

- Removed `Parcelable` implementation from `OnfidoAnalyticsEventListener` and run it in the same process with the application
- Removed `Parcelable` implementation from `TokenExpirationHandler` and run it in the same process with the application
- Removed `Parcelable` implementation from `MediaCallback` and run it in the same process with the application
- Removed Document Liveness deprecated feature

### Deprecated

- Deprecated `withNFCReadFeature()` in `OnfidoConfig`

## [18.0.0] - 2023-05-25

### Added

- Included Dashboard country and document selection in readme file

### Changed

- Updated `MediaFile` used with custom media callbacks. This now contains the file data, file type and file name
- Switched to implementing `Parcelable` instead of `Serializable` for: `OnfidoConfig`, `TokenExpirationHandler`, `MediaCallback`, `OnfidoAnalyticsEventListener`, `FlowConfig` and `EnterpriseFeatures`

### Fixed

- Fixed a crash on foldable devices upon finishing Video/Liveness recording
- Fixed undefined 'onfidoFontFamilyBody' attribute in 'OnfidoBaseActivityTheme' by adding a default value
- Fixed the custom language selection issue
- Fixed weird toolbar icon that appears in loading and consent screens
- Reverted orientation mode to portrait mode

## [17.0.0] - 2023-05-09

### Added

- After the release of version 17.0.0, Onfido Android SDK runs in a separate process. This means that when the callback is triggered, the body of that callback will run in Onfido SDK process rather than the main application process. Therefore, any actions performed in the callback, such as accessing memory or modifying UI, will be executed within the SDK process. It is important to keep this in mind when designing and implementing callbacks in order to ensure the proper functioning and performance of the SDK. - After the release of version 17.0.0, Onfido Android SDK runs in a separate process. This means that when the callback is triggered, the body of that callback will run in the Onfido SDK process rather than the main application process. Therefore, any actions performed in the callback, such as accessing memory or modifying UI, will be executed within the SDK process. It is important to keep this in mind when designing and implementing callbacks in order to ensure the proper functioning and performance of the SDK. Having Onfido SDK run in its own process adds extra reliability to customer applications as it avoids crashes on the customer app. It also brings better error logging support.
- Added explicit support for the Nynorsk language

### Changed

- Initial release for the 4:3 aspect ratio
- Increase upload timeout to avoid Network Error message in slow connections
- Provided the application context via `TokenExpirationHandler`, `MediaCallback` and `OnfidoAnalyticsEventListener` callbacks

## [16.3.2] - 2023-04-28

### Fixed

- Fixed document media ids not being send properly which affects autofill task in studio

## [16.3.1] - 2023-04-17

### Changed

- Added default value to `DocumentSide#nfcSupported` to support backward compatibility

## [16.3.0] - 2023-04-13

### Changed

- Enhanced security around document payload tampering

### Fixed

- Fixed duplicated `FACIAL_INTRO` event 
- Fixed the invalid picture size exception
- Fixed theme hierarchy
- Fixed the crash that occurs during dismissing progress dialog
- Enabled color customisation for Motion upload ProgressBar

## [16.2.0] - 2023-03-24

### Added

- Provided Motion public events
- Added Generic document support

### Changed

- Handle audio conflicts when there is an audio playing before start recording
- Handle mic conflicts when another app is using mic before starting recording
- Sync NFC supported documents logic with other platforms

### Fixed

- Fixed colour inconsistence of icons on document selection screen
- Fixed the issue related to the `userExited` callback when Onfido SDK launching is canceled early
- Fixed loop in back navigation in Capture screen when permissions are granted via settings screen

## [16.1.0] - 2023-03-06

### Changed

- Handle audio and mic conflicts if there is audio playing or if the mic is in use when we start recording
- Added translations for audio in Motion strings
- Updated MLKit Face Detection library
- Added a MLKit Face Detection Module check in addition to the Google Play Services check in order to fallback to Selfie/Video
- Updated the supported document file to include Honduras National ID

### Fixed

- Fixed Hebrew and Indonesian language translation issues
- Fixed a crash when no camera is available on the device
- Fixed a crash when the app is brought to the background and restored after a while
- Fixed a Studio Workflow-related crash

## [16.0.1] - 2023-02-27

### Fixed

- Fixed the Workflow-related crash

## [16.0.0] - 2023-02-21

### Added

- Support audio recording in Motion
- Created a secure module to extend Onfido SDK device intelligence
- Onfido Secure SDK artifact has been removed. Please use the new device intelligence module.

### Changed

- Removed depreceated UserEventHandler. Please use OnfidoConfig.builder(context).withAnalyticsEventListener().
- Improve picture frame selection algorithm
- Added user analytics listener to WorkflowConfig builder. Similar to the normal flow, you can now attach your analytics listener to your config using WorkflowConfig.builder(context).withAnalyticsEventListener(listener).

### Fixed

- Navigate to Permissions denied screen instead of getting back to Intro screen when not all required permissions granted

## [15.4.1] - 2023-01-27

### Changed

- Improve picture frame selection algorithm

## [14.1.1] - 2023-01-27

### Changed

- Improve picture frame selection algorithm

## [13.3.1] - 2023-01-27

### Changed

- Improve picture frame selection algorithm

## [15.4.0] - 2023-01-26

### Fixed

- Fix a crash due to missing init method in ViewModelProvider

## [15.3.0] - 2023-01-09

### Added

- Fetching the supported documents from backend so it can be controlled from the dashboard

## [14.1.0] - 2022-12-23

### Changed

- Implemented a new enhanced resolution selection algorithm to take document photos with a better resolution.
- Improved camera focus. Our camera implementation now waits for the camera to focus before taking the document photo to prevent having blurry photos.
- Fixed displaying photo captured feedback too early. This issue was misguiding users so that they were moving their document or their device away while the photo capture was in progress.
- Increased image compression quality parameter.
- Disabled photo cropping for foldable devices to prevent having improperly cropped document images.

## [15.2.0] - 2022-12-22

### Changed

- Implemented a new enhanced resolution selection algorithm to take document photos with a better resolution.
- Improved camera focus. Our camera implementation now waits for the camera to focus before taking the document photo to prevent having blurry photos.
- Fixed displaying photo captured feedback too early. This issue was misguiding users so that they were moving their document or their device away while the photo capture was in progress.
- Increased image compression quality parameter.
- Disabled photo cropping for foldable devices to prevent having improperly cropped document images.

## [13.3.0] - 2022-12-22

### Changed

- Implemented a new enhanced resolution selection algorithm to take document photos with a better resolution.
- Improved camera focus. Our camera implementation now waits for the camera to focus before taking the document photo to prevent having blurry photos.
- Fixed displaying photo captured feedback too early. This issue was misguiding users so that they were moving their document or their device away while the photo capture was in progress.
- Increased image compression quality parameter.
- Disabled photo cropping for foldable devices to prevent having improperly cropped document images.

## [15.1.0] - 2022-12-22

### Added

- Extended localisation support to 44 languages.
- Added RTL languages support

## [15.0.0] - 2022-12-16

**Note:** This version contains breaking changes and is not backwards-compatible. Migration notes can be found in [MIGRATION.md](MIGRATION.md)

### Added

- Support Hungarian Address card as Proof of Address
- Create Onfido Studio documentation file
- Support Motion in Workflow(Studio)
- Support Motion experiment (A/B testing) in Workflow(Studio)

### Changed

- Added analytics events for the NFC flow
- Update readme to include Motion documentation
- Studio/Workflow is moved to a standalone module (Breaking change)

### Fixed

- Fix weird activity labels
- Fixed an issue where the capture screen seems frozen after the app is sent to background and resumed
- Fixed a bug where the capture button is displayed on top of the confirmation screen buttons

## [14.0.0] - 2022-11-21

### Added

- Removed all references to wording around beta for the NFC feature. NFC is no longer beta and generally available.
- Enable capture fallback option for Motion

### Changed

- Accessibility improvements for Motion
- Removed documentType and isAutocapture from the public properties list for the Document Capture events (analytics)
- Added a new analytics event: DocumentConfirmationWarning
- Fixed how the DocumentUploadCompleted analytics event is tracked

### Fixed

- Fixed `ClassCastException` when Camera not found
- Fixed an issue where the capture screen seems frozen after the app is sent to background and resumed
- Fixed the IllegalStateException crash, which occurs during navigation
- Fixed the NPE crash, which occurs during stopping the camera recording
- Fixed the crash when MLKit models cannot be downloaded. If this is the case we now detect this, and skip the validation.
- Fixed a bug where the capture button is displayed on top of the confirmation screen buttons
- Fixed Exif data related crashes

## [13.2.0] - 2022-10-10

### Added

- Introduced a selfie preview screen that allows users to review the exact photo that will be uploaded

### Changed

- General improvements in the Polish, Romanian and Czech language localisation
- Added Image Quality Service validations when NFC is enabled
- Improved logging for NFC

## [13.1.0] - 2022-09-16

### Added

- Added the experimental Face Capture variant `MOTION`

### Changed

- Updated public documentation to include proof of address info in captures object 
- Enabled bypassing selfie validation in `DEBUG` mode
- Added Czech, Polish and Romanian Language Support
- Improved the MRZ detection mechanism so that validation warnings are shown less

### Fixed

- Provided Proof of address captures info in the `userCompleted` callback

## [13.0.1] - 2022-10-31

### Fixed

- Fixed Exif data related crashes
- Fixed the IllegalStateException crash, which occurs during navigation
- Fixed the NPE crash, which occurs during stopping the camera recording
- Fixed the crash when MLKit models cannot be downloaded. If this is the case we now detect this, and skip the validation.
- Fixed `ClassCastException` when Camera not found

## [13.0.0] - 2022-09-07

### Added

- Add onfidoSecondaryButtonTextColor for secondary button title and border color customisation
- UI: Face alignment additional feedback for accessibility
- Improve NFC instructions screen

### Changed

- Allow enterprise features and mediacallback in orchesteratrion workflow builder
- Removed unused strings with translations

### Fixed

- UI: Fix submitting proof of address uploading issue
- Disable image quality validations before submission on the backside of Romanian National Identity Cards (fixing issues with blank backsides)

## [12.3.1] - 2022-08-18

### Fixed

- Disable image quality validations before submission on the backside of Romanian National Identity Cards (fixing issues with blank backsides)

## [12.3.0] - 2022-08-01

### Added

- Report to the integrator that Face Detection failed or is impossible
- Added Talk Back accessibility support
- UI: Ensuring a relevant warning is shown during document upload when the user is from a restricted country

### Changed

- Combined country and document type selection in one single screen (country first, document type second)
- Updated supported documents (Zambia NIC added, Albania Residence Permits removed, others)
- Introduced a new analytics event listener and deprecated the legacy UserEventHandler
- Disabled some functionalities that require Google Play Service when Google Play Service is unavailable

### Fixed

- UI: Ensured bulleted points are loaded correctly for the FlowActions that have been passed in
- Fixed NPE during document capture
- Fixed NPE during selfie capture
- Fixed NPE on the confirmation screen
- Fixed connectivity issue during document capture

## [12.2.2] - 2022-07-19

### Fixed

- UI: Ensured bulleted points are loaded correctly for the FlowActions that have been passed in.

## [12.2.1] - 2022-07-14

### Added

- UI: Ensures a relevant warning is shown during document upload when the user is from a restricted country

## [12.2.0] - 2022-06-01

### Changed

- Upgraded the Android Gradle Plugin to v7.3.1

### Fixed

- Fixed green video preview issue in some Xiaomi devices
- Fixed duplicated BaseContextWrappingDelegate class issue
- Add required metadata for Applicant Fraud Report when using NFC or document liveness
- Fixed camera error handling issue

## [12.1.0] - 2022-05-10

### Added

- Added support for capture of documents for proof of address report

## [12.0.0] - 2022-05-04

### Changed

- Removed the option to implement the user consent screen directly in your configuration during SDK initialization. It is now controlled by the Onfido backend. Please see our [Onfido privacy notices and consent migration guide](https://documentation.onfido.com/guide/migration-guide-onfido-privacy-notices-and-consent) for further information.

## [11.5.0] - 2022-04-21

### Added

- Includes the Alpha release of the Onfido next generation facial similarity product. To join the Alpha program customers need to get in touch with their sales representative

## [10.3.5] - 2022-03-29

### Fixed

- Fixed the face orientation issue during Liveness video recording

## [11.4.1] - 2022-03-28

### Fixed

- Fixed the face orientation issue during Liveness video recording

## [11.4.0] - 2022-03-15

### Added

- UI: Add document type configurability on UI selection screen

### Changed

- Improved accessible capture
- Remove the usage of Android ID

### Fixed

- Fix duplicate module issue when using Proguard with already minified 3rd party libraries

## [10.3.4] - 2022-03-15

### Changed

- Improved accessible capture
- Remove the usage of Android ID

## [11.3.0] - 2022-02-15

### Changed

- UI: Updated barcode detection user experience

## [11.2.0] - 2022-01-31

### Changed

- Disabled accessibility if there's no spoken accessibility enabled
- UI: The shutter button is always visible and no longer hidden while waiting for auto-capture
- Filtered out countries that don't support the selected document type
- Changed video bitrate configuration for document capture flow

### Fixed

- Fixed a rare crash that happens when retrieving from the user consent URL
- Fixed MLKit related crash
- Fixed native library crashes

## [11.1.0] - 2022-01-17

### Changed

- UI: Added helpful feedback when NFC scan fails

### Fixed

- Fixed the document overlay size problem for passport document capture
- UI: Fixed a UI glitch in the document confirmation screen related to the activity lifecycle

## [10.3.3] - 2022-01-12

### Fixed

- Fixed the document overlay size problem that related passport document type
- UI: Fixed a ui glitch in document confirmation screen related to activity lifecycle

## [11.0.0] - 2022-01-10

### Added

- Added the Dutch locale

### Changed

- Upgraded compileSdkVersion and targetSdkVersion to version 31
- Added more instructions in the NFC scan screen
- Removed support for deprecated Mobile Token
- Updated document video recording instruction text

### Fixed

- Fixed an NPE when recapturing a document
- Fixed an NPE when starting liveness video recording
- Fixed: initializing the SDK with Locale.ROOT causes a crash

## [10.3.2] - 2021-12-15

### Fixed

- Fixed an NPE when recapturing a document
- Fixed video preview cut-off
- Fixed an NPE when starting liveness video recording

## [10.3.1] - 2021-11-16

### Changed

- Improved auto-capture performance
- Added `withNFCReadBetaFeature()` to `OnfidoConfig.Builder` for enabling NFC
- Removed traces of old support library references
- Marked extension functions as internal to avoid polluting integrators' namespace
- Onfido SDK now is built using Android Gradle Plugin 7.0.3
- Added NFC integration documentation

## [10.3.0] - 2021-10-25

### Added

- Screen reader users will have document positioning and auto capture
- Added face detection to document capture

### Changed

- UI: Added flip back arrow to back side of document capture

### Fixed

- UI: Fixed issue that liveness digit challenge does not have delay before button appears
- Fixed crash issue - `NullPointerException: volumeView` must not be `null`
- UI: Fixed issue that `exitWhenSentToBackground` exits flow when it switches from front of document to back of document
- Excluded META-INF/com.google.dagger_dagger.version from being packaged inside Onfido SDK
- Made microphone feature optional

## [10.2.0] - 2021-09-21

### Changed

- Updated document capture experience for better image quality (multiframe)
- Restart video recording if face out of frame
- Updated welcome screen instructions

### Fixed

- Bug fix to prevent SDK to use the sdk token from the previous session
- Fix to track DOCUMENT_CAPTURE_FRONT event twice

## [10.1.0] - 2021-09-08

### Changed

- Added `MissingOnfidoConfigException` error message if `OnfidoConfig` is not specified when
  starting the flow
- Applied new watermark position at the bottom of all screens
- Upgraded Kotlin version to v1.5.21
- Changed analytic event for passport from DOCUMENT_CAPTURE_FRONT to DOCUMENT_CAPTURE
- UI: Made live and post-capture alerts align to the top of the frame
- Implemented disabling mobile SDK analytics as an enterprise feature
- Migrated from RxJava 2 to RxJava 3
- Upgraded to AppCompat version 1.3.1
- Enabled R8

### Fixed

- Fixed some issues causing NPEs in CameraSource

## [10.0.0] - 2021-07-12

### Added

- UI: Added IT and PT locale support

### Changed

- UI: Split head turn instructions into 2 lines, with the arrow in between
- UI: Integrated image quality service
- UI: Improved designs and copies across the SDK. Please visit our [MIGRATION.md](MIGRATION.md) for the copy updates
- Removed deprecated methods and constructors of DocumentType class
- UI: Removed timer icon from subtitle in welcome screen
- UI: Properly set titles as accessibility headings
- Live capture warnings like "Glare detected" shouldn't steal focus from the user's current selection during Voice Over or Accessibility mode
- UI: Existing strings have been updated and new ones have been added. For more information, please visit our [MIGRATION.md](MIGRATION.md)
- UI: Screen reader should read back button with screen title
- UI: Made country selection list items to be treated as buttons

### Fixed

- Fixed low image quality issue that was happening on certain Xiaomi devices
- Fixed disappearing passport capture instruction text during on device validations
- Fixed a bug that was not triggering VIDEO_FACIAL_CAPTURE_STEP_0, VIDEO_FACIAL_CAPTURE_STEP_1 events in UserEventHandler during face liveness flow

## [10.1.0] - 2021-09-08

### Changed

- Added `MissingOnfidoConfigException` error message if `OnfidoConfig` is not specified when
  starting the flow
- Applied new watermark position at the bottom of all screens
- Upgraded Kotlin version to v1.5.21
- Changed analytic event for passport from DOCUMENT_CAPTURE_FRONT to DOCUMENT_CAPTURE
- UI: Made live and post-capture alerts align to the top of the frame
- Implemented disabling mobile SDK analytics as an enterprise feature
- Migrated from RxJava 2 to RxJava 3
- Upgraded to AppCompat version 1.3.1
- Enabled R8

### Fixed

- Fixed some issues causing NPEs in CameraSource

## [10.0.0] - 2021-07-12

### Added

- UI: Added IT and PT locale support

### Changed

- UI: Split head turn instructions into 2 lines, with the arrow in between
- UI: Integrated image quality service
- UI: Improved designs and copies across the SDK. Please visit our [MIGRATION.md](MIGRATION.md) for the copy updates
- Removed deprecated methods and constructors of DocumentType class
- UI: Removed timer icon from subtitle in welcome screen
- UI: Properly set titles as accessibility headings
- Live capture warnings like "Glare detected" shouldn't steal focus from the user's current selection during Voice Over or Accessibility mode
- UI: Existing strings have been updated and new ones have been added. For more information, please visit our [MIGRATION.md](MIGRATION.md)
- UI: Screen reader should read back button with screen title
- UI: Made country selection list items to be treated as buttons

### Fixed

- Fixed low image quality issue that was happening on certain Xiaomi devices
- Fixed disappearing passport capture instruction text during on device validations
- Fixed a bug that was not triggering VIDEO_FACIAL_CAPTURE_STEP_0, VIDEO_FACIAL_CAPTURE_STEP_1 events in UserEventHandler during face liveness flow

## [9.3.1] - 2021-05-25

### Fixed

- Fixed an issue that was not allowing the SDK version to be sent for analytics

## [9.3.0] - 2021-05-04

### Added

- UI: Add ability to customize the button border radius, through the `onfidoButtonCornerRadius` dimension resource

### Changed

- Migrated from Bintray to Maven Central
- Updated list of supported countries

## [9.2.0] - 2021-03-15

### Changed

- Now forcing user to retake image when blurry

## [9.1.0] - 2021-02-25

### Added

- Implemented optional user consent screen

### Fixed

- Fixed default language code for German

## [9.0.0] - 2021-02-15

### Changed

- Bumped Okhttp version to 4.9.0, Retrofit version to 2.9.0

## [8.1.0] - 2021-02-03

### Changed

- Migrate from Firebase ML to Google ML Kit
- Use java.security.SecureRandom instead of java.util.Random
- Disabled jetifier
- Fix wrong function name for the residence permit document type in the README

### Fixed

- Fix localisation bug for appcompat version 1.1.0 and 1.2.0

## [8.0.0] - 2020-12-16

### Added

- Added an option to hide the recorded video on the confirmation screen. For more information, please visit our [README](README.md#face-capture-step)

### Changed

- Dropped support for Android 4.x
- Now cropping document images before sending them to the backend
- UI: Updated Final Screen design

## [7.4.0] - 2020-10-20

### Added

- Added support for South African ID folded paper document capture

### Changed

- Renamed most of the localisation keys. Now, names are more explicit in which screens they are being used. Please visit our [MIGRATION.md](MIGRATION.md#730---740)
- Remove duplication in the README file

## [7.3.0] - 2020-08-27

### Added

- Added config to enable manual liveness capture

### Changed

- UI: Removed Singapore endonym

## [7.2.0] - 2020.07.06

### Changed:
- Improved US Driver Licence auto-capture performance

### Fixed:
- Fixed an issue which was causing a false positive and improved MRZ detection on passports
- Fixed some rare crashes related to CameraAPI

### Removed:
- Internal: Removed the zxing library dependency

## [7.1.0] - 2020.06.25

### Added:
- UI: Added co-branding feature - [enterprise]

### Removed:
- Internal: Removed `RxJavaPlugins.setErrorHandler` usage that was causing `IllegalStateException` when `RxJavaPlugins.setErrorHandler` used on host app

### Fixed:
- UI: Fixed infinite loader issue that was happening during video upload operation

## [7.0.0] - 2020-06-15

### Changed:
- UI: Changed Onfido watermark design
- UI: Realtime glare detection is disabled for the backside of Romanian national identity card
- UI: Updated auto-capture manual fallback alert
- Internal: Migrated to AndroidX. For more information, please visit our [MIGRATION.md](MIGRATION.md)
- Internal: Bump OkHttp version to 3.12.12 to avoid potential Android 11 issues

### Fixed:
- UI: Fixed Xiaomi specific zoom issue on the video preview

## [6.0.0] - 2020-04-30

### Added:
- UI: Added play and pause to the liveness intro auto-play view in order to improve accessibility
- UI: Added German language support
- UI: Added dynamic enterprise feature configuration (e.g. hiding Onfido logo) - [enterprise]
- Added information on api/token regions to documentation

### Changed:
- Now using [API v3](https://documentation.onfido.com/api/3.0.0) for communication with the backend
- Internal: Extended basic device information logging to all relevant API requests

### Removed:
- Removed out-of-the-box Portuguese (`pt`) translation

### Fixed:
- UI: Fixed document template overlay and edge detection message overlapping issue
- UI: Fixed a bug that caused the `no face found` warning to not display on the selfie capture screen
- Fixed localization problems on liveness instructions
- Fixed supported folded document types explanation on README
- Fixed a bug that threw `InvalidDocumentFormatAndCountryCombinationException` on `NationalIdentityCaptureStepBuilder` and `DrivingLicenceCaptureStepBuilder` when configured with country code and document format except CountryCode.FR and CountryCode.IT
- Fixed a bug that was causing sending not supported document type property to the Onfido backend.

## [5.6.0] - 2020-03-16

### Added:
- Added `Fragment` support to be able to start the SDK using a `Fragment` instance
- Added integrator defined event hook to allow integrators to collect user analytics
- Added `DocumentCaptureStepBuilder` and `FaceCaptureStepBuilder` to create `FlowStep` in order to customise SDK flow. For more information, please visit our [README.md](README.md#customising-sdk)
- UI: Now showing error message when passport MRZ is cut off in captured image

### Changed:
- Updated code snippets and descriptions related to API V3 in README
- Changed 'mobile sdk token' expression with 'mobile token' in README to prevent confusion
- Updated full and core SDK implementation code snippets in README
- Internal: Updated the following network libraries on `onfido-api-client`:
  - `com.squareup.retrofit2:retrofit:2.1.0 -> com.squareup.retrofit2:retrofit:2.6.4`
  - `com.squareup.okhttp3:okhttp:3.3.0 -> com.squareup.okhttp3:okhttp:3.12.8`
  - `com.jakewharton.retrofit:retrofit2-rxjava2-adapter-> io.reactivex.rxjava2:rxandroid:2.1.1`
- UI: Now using grey Onfido logo with higher contrast for accessibility
- UI: Screen reader order has been changed for better accessibility
- UI: Document guide overlay will be kept on the screen for longer

### Deprecated:
- The `CaptureScreenStep` class deprecated. For more information, please visit our [MIGRATION.md](MIGRATION.md)
- The `FaceCaptureStep` class deprecated. For more information, please visit our [MIGRATION.md](MIGRATION.md)

### Fixed:
- Fixed wrong document type in `Captures` class for preselected `DocumentType.RESIDENCE_PERMIT`
- Fixed the `TokenExpirationHandler` class's java compatibility

## [5.5.1] - [enterprise] - 2020-03-06

### Added:
- Internal: Added ENTERPRISE_README.md
- Internal: Added `publish-configuration.properties` file to manage publishing artifact

### Changed:
- UI: Onfido logo hidden instead using transparent `onfido_ic_watermark`

## [5.5.0] - 2020-02-17

### Changed:
- UI: Improved UX on liveness digit challenge

## [5.4.0] - 2020-01-23

### Added:
- `Face` property added into `Captures` class
- Added `sample-app` directory, in order to show sample usage of the sdk
- UI: Added folded document template for French driving license and Italian identity document
- UI: Updated [README.md](README.md) to clarify mobile token usage

### Changed:
- Internal: Updated Kotlin version to `1.3.50`
- UI: Changed camera overlay background color's opacity to enhance accessibility support

## [5.3.3] - 2020-01-08

### Fixed:
- Fixed a crash when using sdkToken with proguard enabled

## [5.3.2] - [enterprise] - 2019-12-18

### Added:
- Migration guide updated regarding to `OnfidoCertificatePinningSettings` changes

## [5.3.1] - 2019-12-16

### Fixed:
- UI: Fixed a crash when inflating the `onfido_ic_watermark`
- UI: Fixed a bug that was preventing the Onfido logo to be visible

## [5.3.0] - 2019-11-28

### Added:
- `DocumentType.GENERIC` type added. For more information, please visit our [README.md](README.md#document-capture-step)

### Changed:
- UI: Liveness intro video accessibility string improved
- UI: Added folded paper document support for French driving license and Italian identity document

## [5.2.0] - 2019-11-12

### Added:
- UI: `java.lang.Deprecated` annotation added additionally for the deprecated functions
- Internal: Improved RxJava2 error handling

### Changed:
- UI: Updated README to clarify `APPLICATION_ID` term and how to obtain sandbox token
- UI: Manual capture button showed after the user click retake or back button for passport and US DL
- UI: For passports and US Driving Licenses (DL) the manual capture button is shown after the user clicks on retake or on the back button.
- UI: The manual fallback countdown changed
- Internal: Changed token expiration identifier for the `onfido-api-client`

## [5.1.0] - 2019-10-14

### Added:
- Added SDK token support for US region
- Added ability to refresh SDK token when it expired. For more information, please visit our [README.md](README.md#4.1 SDK Token)
- Internal: Basic device information started to logging

### Changed:
- `onfido-api-client` dependency now bundled with the SDK, instead of getting downloaded as a transitive dependency.
- Added option to disable liveness intro video (`FaceCaptureStep(FaceCaptureVariantVideo(showIntroVideo = false))`)

### Removed:
- Removed `check()` and `checkStatus()` functions from `OnfidoAPI`

## [5.0.1] - 2019-09-06

### Changed:
- Improvements on our source code obfuscation strategy

## [5.0.0] - 2019-08-20

### Added:
- Added SDK token support (EU region)

### Changed:
- Removed Applicant parameter from `OnfidoResultListener` callback methods
- Internal: ApplicantId became mandatory parameter for 'OnfidoConfig' for `mobileToken` preferences

### Removed
- Removed the `withUSDLAutocapture()` method from the `OnfidoConfig.Builder`. The autocapture of the United States' driving license is now enabled by default
- Removed applicant creation using the SDK, along with the `withApplicant(Applicant)` method of the `OnfidoConfig.Builder`.
The applicant should always from now on be created outside of the SDK and its id used to initialise the flow `withApplicant(String)` on the `OnfidoConfig.Builder`

## [4.11.1] - 2019-11-07
**Note** Changes in this version are the changes applied on [v5.0.1](CHANGELOG.MD#501) to 4.11.0

### Added:
- Internal: Improved RxJava2 error handling

### Changed:
- Improvements on our source code obfuscation strategy

## [4.11.0] - 2019-08-12
*No changes since the previous release candidate version*

## [4.11.0-rc.1] - 2019-08-09

### Added:
- Internal: Support new token format
- Added certificate pinning support. For more information, please visit our [README.md](README.md#security)

### Changed:
- Internal: Performance improvements to our liveness face tracking feature

## [4.10.0] - 2019-07-18

### Added:
- Added support for Gradle 5 and Android Studio Gradle plugin 3.4.x

### Changed:
- UI: Improved the video capture challenge generation and added error handling

## [4.9.0] - 2019-06-11

### Added:
- Added United States' driver's license autocapture as an experimental feature. Can be enabled by calling `withUSDLAutocapture()` in the `OnfidoConfig.Builder`

### Changed:
- UI: Optimised liveness intro videos resolution and duration, reducing overall size

### Fixed:
- Fixed a crash when the host app was being killed by the system after sent to background and then recovered from, e.g., the recent apps list
- Fixed a crash rarely happening when a user navigates through the liveness challenges flow

## [4.8.1] - 2019-06-20

### Changed:
- Internal: Removed the strict requirement for the device to support autofocus in order to run the SDK.

### Fixed:
- Fixed a bug that was causing the `onfidoPrimaryButtonTextColor` attribute to have no effect in the main button customisation

## [4.8.0] - 2019-04-04

### Added:
- Added the ability to skip the selfie intro screen by adding the `FaceCaptureVariantPhoto` that can be passed
as an argument to a `FaceCaptureStep`
- Added the ability for integrators to specify a `Locale` for the flow to be displayed with, instead of inferring it from the device settings
- Added the ability for integrators to enable an "exit when sent to background" mode in the SDK flow through the `exitWhenSentToBackground()` in the `OnfidoConfig.Builder`.
This mode enforces that the flow will automatically exit through the `userExited()` callback whenever the app is sent to background mid-flow
- Added support for preselection of work permit documents, through the `DocumentType.WORK_PERMIT` enum value. This is a beta feature

### Changed:
- Internal: Upgraded OpenCV version to 3.4.5
- Internal: Now asking for the capture of both sides of the `DocumentType.NATIONAL_IDENTITY_CARD` from `CountryCode.IN` (indian national identity card)

### Fixed:
- Fixed crash when initialising the capture screen and system returned a null camera to the SDK
- Fixed crash in the liveness confirmation screen, related with the usage of a vector drawable as the background of a button
- Fixed a crash when initialising the capture screen and we are not able to retrieve the camera parameters from the system
- Fixed crash happening when the activity `android:label` property is required to be non-blank

## [4.7.0] - 2019-03-05

### Changed:
- Improved the documentation about adding custom translations and the `onfido_locale` string
- UI: Linked text views to the Onfido design system

### Fixed:
- Fixed crash when the SDK was wrongly doing operations with unknown request codes when transitioning from the capture screen to the flow screen
- Fixed crash when the SDK tries to access a view after the app was sent to background
- Fixed a crash when uploading the liveness video when the filename contains characters not supported by OkHttp
- Fixed a crash happening when face detection or tracking started on a device/emulator without Play Services
- Fixed a crash when reporting an error during the video recording back to the user while the error callback is `null`
- Fixed crash when checking for front camera support for selfie/video purposes throws a `RuntimeException`
- UI: Fixed the issue of text getting cropped when going over 2 lines in bullet views.
The text can now go up to 3 lines and shows an ellipsis if the content is longer than that.

## [4.6.0] - 2019-02-14

### Added:
- Added support for preselection of Visa documents, through the `DocumentType.VISA` enum value
- UI: Redesigned the liveness introduction screen to show an example video of the actions to perform

### Changed:
- UI: Redesigned the secondary action button to make it customisable
- UI: Added improvements to font size display when device accessibility features are enabled

## [4.5.1] - 2019-01-28
*No changes since the previous release candidate version*

## [4.5.1-rc.2] - 2019-01-25

### Changed:
- UI: Removed all the hardcoded colour codes and now referencing the resource for every UI element with our primary UI colour
- UI: Redesign according to the Onfido rebranding
- Internal: Improved the face detection algorithm during liveness pre-recording to better match the oval on the screen

### Fixed:
- Fixed crash when requesting camera focus after the host app was killed by the system
- Fixed crash when trying to fetch the dimensions of a view on the capture screen before it was measured for the first time

## [4.5.1-rc.1] - 2018-12-20

### Fixed:
- Fixed crash when initialising our face detector
- Internal: Fixed bug when launching two consecutive flows with two distinct tokens

## [4.5.0] - 2018-12-12

### Added:
- Added the ability to preselect just a document type, without specifying any info about the country of origin nor ask the user to select it
- UI: Added video review feature after live video recording
- UI: Added face detection and automatic recording on liveness capture
- UI: Added live face tracking during liveness challenges recording

### Changed:
- UI: Revamped liveness control buttons to provide a more explicit and easy to follow flow
- Internal: Simplified analytics by removing lifecycle-aware events
- Internal: Improved the repackaging method for our 3rd party dependencies
- Internal: Updated the map for the supported countries for each document

### Fixed:
- Fixed crash spotted when displaying the liveness challenges
- Fixed a crash when the search view on the country selection screen could not be properly loaded
- Fixed conflict between Kotlin enums and the jetify process required to work with AndroidX

### Deprecated:
- Deprecated the custom `MessageScreenStep`, previously used to introduce custom messages in the flow

## [4.4.0] - 2018-09-06

### Added:
- Added the ability to customise action buttons and icons colors
- Added instructions for integrators to get notified about releases
- UI: Added permission request and recovery screens for camera and microphone permissions
- Internal: Now bundling Proguard rules with the SDK, removing the need for the host application to specify those rules for themselves

### Changed:
- UI: Revamped flow final screen
- UI: Revamped the flat action button according to a new, more accessible design specification
- UI: Revamped liveness control buttons to provide a more explicit and easy to follow flow
- Internal: Changed our analytics solution from an external provider to an in-house service

### Fixed:
- Fixed build time warnings

## [4.3.0] - 2018-07-17

### Added:
- Internal: Added the language displayed by the SDK as a parameter on the live video upload, for speech analysis purposes

### Changed:
- UI: Moved the camera and microphone permissions request from the flow start to the capture screen
- Internal: Changed country suggestion to fetch the country code from the SIM country instead of geo IP
- Internal: Reduced frame size for glare detection, in order to make it more accurate

### Fixed:
- Fixed a crash happening when the host app forces a support library version below ours `27.1.0`
- UI: Fixed a bug which allowed users to dismiss the bottom sheet on the country selection screen
- UI: Fixed a bug of misalignment of video capture instructions happening when a longer than usual custom translation is provided
- UI: Fixed a bug which caused a crop on the document validation bubble when non-regular font sizes are set

## [4.2.0] - 2018-06-25

### Added:
- Added error state for multiple faces detected during a face capture step
- Added a storage space monitoring strategy during liveness video recording
- UI: Added the Onfido logo on the bottom of every bulleted message screen
- Internal: Added tracking for the unreadable barcode warning

### Changed:
- UI: Changed post upload validation errors UI to appear as an overlay bubble instead of a system dialog

### Removed
- Removed the need for the `WRITE_EXTERNAL_STORAGE` permission, by writing liveness recording videos to the internal storage

### Fixed
- Fixed bug which caused an unexpected behaviour when pressing back during a preselected document as first flow step
- Fixed bug causing a crash when an unexpected error body is returned from the API
- UI: Fixed bug during autocapture causing the information bottom sheet to enter an inconsistent state whenever the app was sent to background after the manual fallback threshold was triggered

## [4.1.0] - 2018-05-17

### Added
- Added post capture barcode detection for United States driving license captures
- Added `strings.xml` as a public file, in order to enable custom localisation. More information can be found in our [README.md](README.md#4-localisation)
- Added out-of-the-box Portuguese (`pt`) translation

### Changed
- Internal: Added `onfido` prefix and lint rule for every resource
- UI: Changed glare bubble layout to comply with the new post capture validation bubble

### Fixed
- Fixed a crash happening when the first camera frame was being processed before the camera screen UI was drawn.
- Fixed a bug happening when the first flow step is a capture step and the back button is pressed, causing the user to exit the flow.

## [4.0.0] - 2018-04-23
**Note:** This version contains breaking changes and is not backwards-compatible. Migration notes can be found in [MIGRATION.md](MIGRATION.md)

### Changed
- Updated dependencies to the following:
  - `compileSdkVersion = 27`
  - `targetSdkVersion = 27`
  - `Android Support Library = 27.1.0`

### Fixed
- Fixed crash happening when a corrupted flow result `Intent` is passed to the `handleActivityResult()` method on an `Onfido` instance.
- Internal: Fixed bug hiding the flow toolbar title when the SDK process was recreated after being killed by the system

## [3.0.0] - 2018-04-05

**Note:** This version contains breaking changes and is not backwards-compatible. Migration notes can be found in [MIGRATION.md](MIGRATION.md)

### Added
- UI: Added post capture blur detection for every document type
- UI: Added zoom & pan feature for document and face on confirmation screen
- Added cross platform frameworks section in [README.md](README.md)
- Added support for Singaporean residence permits as identity documents
- Added `onError(OnfidoException exception, Applicant applicant)` callback on the `Onfido` interface,
used to track flow completion

### Changed
- UI: Changed confirmation screen layout and buttons
- UI: Refactored colours across UI elements on the whole flow.
- Internal: Upgraded API client to make use of enhanced document detection feature on backend
- Internal: Restricted support for TLS 1.2 only on every network call, improving communication security

### Fixed
- Internal: Fixed crash on returning from the capture screen to the country list and to the document selection right after
- Internal: Fixed crash occasionally happening when closing the camera view
- Internal: Fixed crash when requesting focus repeatedly on capture screen
- Internal: Fixed crash occasionally happening when opening the camera view
- Internal: Fixed crash occasionally happening when starting the camera preview
- Internal: Fixed crash occasionally happening when the host app background process is killed while the SDK was running

## [2.4.0]

### Added
- UI: Added auto-capture feature for passport
- UI: Added loader on country suggestion (in case of slow network)
- UI: Added French language support
- Internal: Added new translations mechanism

### Fixed
- Internal: Fixed bug on choosing the video recording resolution
- Internal: Fixed crash when sending the SDK to background with the `Don't keep activities` option enabled

### Removed
- UI: Removed the open mouth challenge from the set of available video capture challenges

## [2.3.0]

### Added
- UI: Added country suggestion and search feature on the country selection screen.
- Added ability to change `onfido` colors without having to change the host app default color values.

## Changed
- UI: Improved validation errors copy for document and face uploads.

### Removed
- Internal: Removed Play Services Vision dependency
- UI: Removed country availability text on document selection screen.

## [2.2.0]

### Changed
- Internal: Recorded face videos are now erased from device after the flow ends.
- UI: Replaced every FAB on the UI with a flat button.
- UI: Changed face capture intro screen (copy) and introduced icons instead of the previous arrows.

### Fixed
- UI: Fixed bug causing overlapping screens when using 26+ support library versions

## [2.1.0]

### Added
- Added `withApplicant(String id)` method to `OnfidoConfig.Builder`, in order to allow users to start a flow with a previously-created `Applicant`.
- Documentation: Added SDK localisation instructions in the `README.md`.

### Deprecated
- Deprecated `withApplicant(Applicant applicant)` method on `OnfidoConfig.Builder`, in favor of newly-created `withApplicant(String id)`.
From now on, applicants should not be created inside the SDK, but using the backend instead. Flow should be started using the applicant's id only.

### Changed
- Reduced SDK size

## [2.0.0]

**Note:** This version contains breaking changes and is not backwards-compatible. Migration notes can be found in [MIGRATION.md](MIGRATION.md)

### Added
- Added `FaceCaptureStep(FaceCaptureVariant variant)`, which is a custom object to add a face capture step to the flow,
with a variant of either `FaceCaptureVariant.PHOTO` or `FaceCaptureVariant.VIDEO`. Currently, the previous `FlowStep.CAPTURE_FACE`
is still available and is equivalent to `new FaceCaptureStep(FaceCaptureVariant.PHOTO)`
- UI: Added new video face capture screen as an alternative to photo face capture screen
- Permissions: We now require the `android.permission.RECORD_AUDIO` permission, in order to capture audio from video Face captures
- UI: Added Spanish translation

### Removed
- Removed `FlowStep.MESSAGE_FACE_VERIFICATION`, which is now automatically added before any face capture with the variant `FaceCaptureVariant.PHOTO`

### Changed
- UI: Changed countries' names on document country selection screen so that every country's name is presented in its native language.

## [1.0.0]

**Note:** This version contains breaking changes and is not backwards-compatible. Migration notes can be found in [MIGRATION.md](MIGRATION.md)

### Added
- UI: Added live edge detection for passport captures
- UI: Added residence permit card as an identity verification method

### Changed
- UI: Glare detection changed from post-capture dialog warning to real-time feedback via a bubble notification
- UI: Dialogs cancellation feature has been removed, user has to explicitly take an action
- Internal: Improved analytics by introducing more granular tracking

### Removed
- Removed `allowMetrics(boolean)` method from the `OnfidoConfig.Builder` object
- Removed previously deprecated `FlowStep.MESSAGE_IDENTIFY_VERIFICATION` enum instance

## [0.9.2]

### Changed
- Internal: Now supporting Android Support Library in version 24 and above

### Fixed
- Internal: Fixed an old bug where the camera preview was stretched on some devices
- Internal: Fixed toolbar color customisation on document and face capture confirmation screens

## [0.9.1]

### Added
- Internal: Introduced glare detection feature for documents, bundled as JNI code. Check out README.md for more information
- UI: Added a dialog warning the user when glare is detected on a document after taking a photo

### Changed
- UI: Enhanced document, live photo and confirmation screens
- Internal: Changed analytics to a more client-oriented approach

## [0.9.0]

### Changed
- Internal: Changed API client to use Onfido API v2 instead of v1

### Removed
- Removed unused `OnfidoConfig` object from callbacks `userCompleted()` and `userExited()` which signal whether the user completed the proposed flow or not

### Added
- Added a `Captures` object on the `userCompleted()` callback method, which contains information about the document captures made during the flow
- Internal: Added two parameters, `sdk_source` and `sdk_version`, specifying the sdk name and version to every document or face upload calls using the API

## [0.8.0]

### Changed
- Deprecated `MESSAGE_IDENTIFY_VERIFICATION` `FlowStep`, since it is too specific for the purpose of the SDK, which should stay as generic as possible
- Changed the default flow, accessible through `FlowStep.getDefaultFlow()` to include a welcome step, also accessible as `FlowStep.WELCOME`
- Document capture step, accessible through `FlowStep.CAPTURE_DOCUMENT` now features 3 different screens. First, a document type selection screen is shown, followed by a country selection screen
for the document origin country to be chosen. Finally, the camera screen for the document capture
- Redesign of the message screen which results from a `MessageScreenStep`

- Internal: `FlowStep.WELCOME` and `FlowStep.MESSAGE_FACE_VERIFICATION` now have a bullet points layout with new copy
- Internal: Added a toolbar as part of the flow UI, with a title describing the current step and the ability to return to the previous step
- Internal: Added bottom sheet on Country Selection screen showing instructions for when the user can not find the origin country of his/her document
- Internal: Updated Kotlin version to `1.1.1`

### Fixed
- Internal: Crash on NullPointerException when trying to upload document which came as `null` from the camera. A `null` check is now performed after the picture is taken, and an error
message is shown in case it is `null`
- Internal: If country and document type selected is India and national id card, only the front of the document will be asked of the user. There was a mistake where this behaviour was happening with the driver's license instead.

### Removed
- Removed `FlowStep.MESSAGE` step. Developers should add a `MessageScreenStep(String title, String subtitle, String nextButtonText)` to a custom flow instead, specifying
which information they want to show on the screen.
- Internal: Removed unused `.png` drawables
- Internal: Removed unneeded `theme` from the `<application>` tag, which could cause conflicts with the host app's `theme`

### Added
- Added the ability for host applications to override the flow components' colors
- Internal: Added the document type and country to the document capture screen, and only the document type on passport captures

## [0.7.1]

### Changed
- Internal: If country and document type selected is India and national ID card, only the front of the document will be asked of the user.
- Internal: Changed side information on document captures to show only on back side captures from two-sided card documents (not Passport)

### Fixed
- Internal: Crash On RuntimeException for "Could not find requested camera". A message is now presented to the user in such cases, letting him know the camera is not available.
- Internal: Crash On RuntimeException for "takePicture failed". A message is now presented to the user when this happens.
- Internal: Crash on IllegalArgumentException for "meteringAreas is invalid NumFocusAreas must < 4". For devices that have a limit on the number of areas a safeguard clause was added to the code.

### Removed
- Internal: Glide was removed as a dependency. This reduced the method count to a value lower than on 0.6.0 (if code was run through Proguard).

## [0.7.0-rc.3] - 2018-03-28

### Fixed
- Fixed a bug on the confirmation screen where button layout would break when font size was set to the highest size
- Fixed a bug which caused the capture and confirmation screens camera view aspect ratio to be different
- Fixed a bug happening when an upload error had no hash to be parsed

## [0.7.0-rc.2] - 2018-02-16

### Removed
- Internal: Removed play services dependency (with respect to 0.7.0-rc.1)

## [0.7.0-rc.1]

### Added
- introduced allowMetrics, which allows the developer to choose whether SDK-only metrics may be taken.
- introduced CaptureScreenStep, which allows preselection of the document type on the flow configuration, hiding the document type selection view during the flow.
- `createIntent` was undeprecated, this is helpful when initiating the sdk from fragments.

### Removed
- deprecated methods were removed

### Changed
- `requestCode` was removed from `handleActivityResult(...)` since handling it should be the host app's responsibility.

## [0.6.0]

### Fixed
- Internal: Fixed crash bug that could happen if the user clicked on the confirm button too quickly (easier to reproduce on older phones)
- Fixed Glide conflict. Glide is now a standard dependency (instead of prebundled).

### Removed
- Removed launcher icon from resources and manifest


## [0.5.0]

### Changed
- The SDK flow now exits with a code, depending on the way that the user abandoned it.

### Fixed
- Crash bug fixed when the user denies camera permission.
- Internal: Fixed crash bug caused when the main activity got recreated and its applicant became null, which caused exceptions.
- Internal: Fixed the crash problem when another appp is using the camera in the background and the user opens the capture step at the same time. This fix informs the user of the problem, in hope the user will correct the situation.


## [0.4.0]

### Added
- Internal: A confirmation step shows up before sending the photo for validation.
- Added both `withBaseUrl(String)` and `withToken(String)`, which allow to customize the base url used when communicating to the backend and the possibility to set the authorization token used when communicating with said back-end.

### Changed
- Internal: Changed copy of validation error dialog.
- Deprecated `getOnfidoConfigFrom(Intent)`, `getApplicantFrom(Intent)`, `createOnfidoApiClient()` in favour of the more comprehensive api `handleActivityResult(...)`.

### Fixed
- Removed the colorAccent resource, which was causing dialog buttons to disappear.
- Internal: Auto focus before capture has been removed, due to problems found on some devices.
- Internal: Fixed crash on devices without flash mode.
- Internal: Removed unused image assets.
- Internal: autoFocus crash bug exception fixed.
- Internal: Fixed null pointer exception crash when focus mode gets reverted in certain scenarios.


## [0.3.1]

### Added
- Internal: if the captured document is not a passport, its backside is also requested.


## [0.3.0]

### Added
- `startActivityForResult(Activity, int requestCode, OnfidoConfig)` and `handleActivityResult(int requestCode, int resultCode, Intent, OnfidoResultListener)` have both been added to simplify the callback process.
- `createIntent(OnfidoConfig, int requestCode)` has been added to replace `createIntent(OnfidoConfig config)`

### Changed
- Face capture is now uploaded to the live photo endpoint, with validation included.
- `createIntent(OnfidoConfig config)` has been deprecated.
- Removed fabric, appsee and crashlytics.
- Replace the full google play services with just the vision module.

### Removed
- The check is no longer initiated by the sdk.
    - `extractCheckResult(Intent)` has been removed
    - `OnfidoConfig#withAsyncCheck(boolean)` and `Onfido#withSyncWaitTime(int)` have been removed since they are related to check initiation
    - `FlowStep.SYNC_LOADING` has been removed as one of the possible steps.
- The deprecated `withCustomFlow(FlowAction[])` has been removed


## [0.2.2]

### Changed
- Internal: Upgraded onfido api wrapper to get a fix on document validation, due to an api signature change.


## [0.2.1]

### Changed
- Internal: Camera resolution has been optimized. It now tries to capture a document with a height resolution of 720p. Before it was capturing the highest resolution available.


## [0.2.0]

### Added
- Documents are now validated when uploaded.

### Changed
- Internal: onfido-api-client was updated in order to use the document validation


## [0.1.1]

### Added
- Capture Screen: Continuous Focus Mode is now always active.
- Capture Screen: It's possible to trigger a manual auto focus cycle by tapping on the screen.
- Capture Screen: A manual auto focus cycle is triggered before taking a picture.
- Capture Screen: Added an exposure metering area equal to the rectangle that encompasses the overlay shape.

### Fixed
- Capture Screen: Corrected the size and ratio of the camera preview and improved its resolution, notable effect on the face capture screen.
- Capture Screen: Removed copy that said an automatic capture would be triggered.
- Fixed a crash bug that happened whenever the user pressed back going from the face to the document capture screen in one go.
- Fixed a bug that did not permit the camera to be used by other apps when the sdk was running in the background.

### Changed
- Face Capture Screen: Increased the oval size and removed aliasing effect.


## [0.1.0]

### Added
- **Breaking**: Fabric is now included in the library in order to log crashes, this might require changes in the build process.
- It's now possible to customize the SDK flow although with some restrictions.
- It' now possible to include customizable information screens anywhere in the flow.

## [0.0.5]

### Fixed
- Build: Gradle script now supports proper publishing
- UI: Date picker now has a max date
- UI: Date picker style is now consistent with the other input fields (First and last name)
- UI: Date format is now displayed according to the device regional settings
- UI: Fixed the zooming of the face capture, it's now properly centered
- UI: Fixed the button radius, changed it according to UI spec

### Changed
- Dependencies: Bumped the version of `onfido-api-client` to 0.3.5

### Added
- Build: Now supports local maven in order to test locally developed dependencies
- Made the `NextActionListener` interface public to allow clients to use the `MessageFragment` in their own code
- UI: created a `MessageDarkButtonStyle` and two button backgrounds, dark and light
