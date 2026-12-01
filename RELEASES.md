# ScribeUp Android SDK — Release Notes

All notable changes to the ScribeUp Android SDK are documented here, organized by version.

---

## [0.15.0](https://repo1.maven.org/maven2/io/scribeup/scribeupsdk/0.15.0/)

### Fixed
- Apps that minify release builds with R8 crashed when opening the SDK with "Invalid
  TypeToken; must specify type parameters". The SDK now includes the required R8 rules.

---

## [0.14.3](https://repo1.maven.org/maven2/io/scribeup/scribeupsdk/0.14.3/)

### Fixed
- Apps built with Android Gradle Plugin 9 and R8 minification crashed at startup with
  "Failed to create an instance of class androidx.work.impl.WorkDatabase". R8 in AGP 9
  removes the constructor that WorkManager's Room database is created through. The SDK
  now includes an R8 rule that keeps it.

---

## [0.14.0](https://repo1.maven.org/maven2/io/scribeup/scribeupsdk/0.14.0/)

### Removed
- Removed the Datadog SDK dependency. The SDK no longer bundles Datadog or its transitive dependencies.

---

## [0.13.0](https://repo1.maven.org/maven2/io/scribeup/scribeupsdk/0.13.0/)

### Breaking
- The SDK no longer registers `OAuthCallbackActivity` and ships no exported components,
  eliminating vulnerability scanner findings in apps that embed it. Your app must now
  receive the `scribeup://{applicationId}/closeSafari` deep link and forward it to
  `SubscriptionManager.handleDeepLink`; see the README section "OAuth completion deep
  link". Without this setup, the Custom Tab is not dismissed after third-party OAuth.

### Added
- `SubscriptionManager.handleDeepLink(context, uri): Boolean`: consumes the OAuth
  completion callback. Returns `false` for any other URI, so it is safe to call for
  every deep link the app receives.

### Deprecated
- `OAuthCallbackActivity`: kept as an unregistered compat shim that can be re-declared
  in your manifest as a stopgap. Will be removed in a future release.

---

## [0.12.0](https://repo1.maven.org/maven2/io/scribeup/scribeupsdk/0.12.0/)

### Changed
- Hardened OAuth callback handling and refactored deep-link routing into a dedicated internal activity
- Improved resilience of fragment restoration after the host process is recreated

---

## [0.11.0](https://repo1.maven.org/maven2/io/scribeup/scribeupsdk/0.11.0/)

### Changed
- Raised minimum Android SDK version from 22 to 23
- Updated DataDog SDK dependency to 3.8.0
