# Unreleased
- Removed the podspec, the examples' Podfiles and the `pod lib lint` CI job. AppAuth 3.0.0 remains the last version on CocoaPods; later releases are distributed through Swift Package Manager and Carthage. See [MIGRATING_FROM_COCOAPODS.md](MIGRATING_FROM_COCOAPODS.md). Closes #962.

# 3.1.0
- Discovery documents with a JSON `null` or a non-string value in an optional URL-valued field no longer raise `NSInvalidArgumentException`; the property reads as `nil`. The same value in a required URL field now fails with `OIDErrorCodeInvalidDiscoveryDocument`. An `authorization_endpoint` that does not parse now fails the document too, like the other required URL fields. Addresses issue #380. ([#983](https://github.com/openid/AppAuth-iOS/pull/983))
- Improved the state validation error messages to distinguish a missing `state` parameter from a mismatched one. The end session message now notes that a provider's `end_session_endpoint` may point at a legacy or SAML single-logout endpoint, which does not echo `state`. Addresses issue #956. ([#977](https://github.com/openid/AppAuth-iOS/pull/977))
- Deprecated CocoaPods distribution. AppAuth 3.0.0 is the last release published to CocoaPods; CocoaPods trunk becomes read-only on December 2, 2026. See [MIGRATING_FROM_COCOAPODS.md](MIGRATING_FROM_COCOAPODS.md) for moving to Swift Package Manager. Addresses issue #962. ([#986](https://github.com/openid/AppAuth-iOS/pull/986))
- Deprecated `OIDAuthorizationService.configuration`. It is never set and is always `nil`; use the request's `configuration` instead. It will be removed in 4.0. ([#990](https://github.com/openid/AppAuth-iOS/pull/990))
- Added support for HTTPS (universal link) redirect URLs on iOS 17.4+. `OIDExternalUserAgentIOS` uses `ASWebAuthenticationSession`'s HTTPS callback for them instead of a custom scheme callback. ([#978](https://github.com/openid/AppAuth-iOS/pull/978))
- Added `OIDExternalUserAgentIOSCustomBrowserURLOpener` and `-[OIDExternalUserAgentIOSCustomBrowser initWithURLTransformation:canOpenURLScheme:appStoreURL:URLOpener:]` so an app can supply the object that opens URLs instead of `UIApplication`. The existing initializers keep using `UIApplication`. ([#984](https://github.com/openid/AppAuth-iOS/pull/984))
- Added instance-method counterparts of the `OIDAuthorizationService` class methods, and made `-init` public, so the service can be injected and faked in tests. `OIDAuthorizationServiceProtocol` declares them, and `OIDAuthorizationServiceIOSProtocol` / `OIDAuthorizationServiceMacProtocol` declare the platform convenience methods. ([#990](https://github.com/openid/AppAuth-iOS/pull/990), [#997](https://github.com/openid/AppAuth-iOS/pull/997))
- Added instance-method counterparts of the iOS and macOS `OIDAuthorizationService` convenience methods, and read-only `presentingViewController` / `presentingWindow` properties on the external user agents. ([#991](https://github.com/openid/AppAuth-iOS/pull/991))
- Added the `AppAuthTestHelpers` Swift package product, with `OIDFakeAuthorizationService` and `OIDFakeExternalUserAgentSession`, for testing code that depends on AppAuth. ([#992](https://github.com/openid/AppAuth-iOS/pull/992), [#993](https://github.com/openid/AppAuth-iOS/pull/993))
- Fixed `OIDExternalUserAgentIOSCustomBrowser` failing the flow with "Unable to open Safari." when `canOpenURL:` returns `NO` for a URL that the system can open, for example an https URL when Safari is restricted and another browser is the default. The flow now fails only if the URL really cannot be opened. Addresses issue #980. ([#981](https://github.com/openid/AppAuth-iOS/pull/981))
- Fixed a crash when the user cancels sign-in on iOS, caused by `ASWebAuthenticationSession` being deallocated during its completion handler or dismiss animation. Based on [#917](https://github.com/openid/AppAuth-iOS/pull/917) by @Prash88. ([#985](https://github.com/openid/AppAuth-iOS/pull/985))
- Fix a crash (`NSInvalidArgumentException`) when a token, registration or device authorization endpoint answers with a JSON array instead of an object. The callback now gets an error. Addresses issue #987. ([#988](https://github.com/openid/AppAuth-iOS/pull/988))

# 3.0.0
- BREAKING: Updates made to support Xcode 27. ([#972](https://github.com/openid/AppAuth-iOS/pull/972), [#973](https://github.com/openid/AppAuth-iOS/pull/973))
-- Raised minimum deployment targets to iOS 15.0, macOS 12.0, tvOS 15.0 and watchOS 9.0 (minimum for Xcode 27).
-- Swift Package Manager users: The required `swift-tools-version` bump from 5.3 to 5.7, to pickup the new platforms,
	results in package resolution now requiring Swift 5.7 / Xcode 14 or later.
-- Projects that must keep supporting iOS 12-14 should stay on AppAuth 2.x, which remains buildable with Xcode 26 and earlier.
- BREAKING: `resumeExternalUserAgentFlowWithURL:error:` is now required in `OIDExternalUserAgentSession` to fix a Swift compiler crash (no workaround) caused by its `@optional` status with `NSError **`. Implementers must now provide this method. Affects projects since 2.1.0. ([#955](https://github.com/openid/AppAuth-iOS/pull/955), [#970](https://github.com/openid/AppAuth-iOS/pull/970))
- Swift callers now spell the method `resumeExternalUserAgentFlow(_:)`. Since the method is no longer optional, you don't need optional-chaining anymore. For those migrating from 2.1.0, replace `try session.resumeExternalUserAgentFlow?(with: url)` with `try session.resumeExternalUserAgentFlow(url)`. Objective-C callers are unaffected. ([#966](https://github.com/openid/AppAuth-iOS/pull/966), [#970](https://github.com/openid/AppAuth-iOS/pull/970))
- Replace case range with explicit case labels in OIDTokenUtilities. Addresses issue #947. ([#963](https://github.com/openid/AppAuth-iOS/pull/963))
- Update the `addressable` gem to address CVE-2026-35611. Addresses issue #958. ([#965](https://github.com/openid/AppAuth-iOS/pull/965))

# 2.1.0
- Add SwiftUI + Swift Package Manager sample app under `Examples/Example-iOS_Swift-SPM`. ([#952](https://github.com/openid/AppAuth-iOS/pull/952))
- Removed external browser (Safari) fallback from `OIDExternalUserAgentIOS`. If `ASWebAuthenticationSession` fails to start (e.g., Guided Access is enabled), the authorization flow now fails with an error instead of opening an external browser. ([#954](https://github.com/openid/AppAuth-iOS/pull/954))
- Added `resumeExternalUserAgentFlowWithURL:error:` to `OIDExternalUserAgentSession` protocol, returning errors via an out-parameter instead of throwing `NSException`. The previous method is deprecated and forwards to the new one. ([#955](https://github.com/openid/AppAuth-iOS/pull/955))
- Added `OIDErrorCodeURLMismatch` and `OIDErrorCodeInvalidAuthorizationFlow` error codes. ([#955](https://github.com/openid/AppAuth-iOS/pull/955))

# 2.0.0
- Raise minimum supported iOS version to iOS 12. ([#918](https://github.com/openid/AppAuth-iOS/pull/918))
- Remove deprecated `[UIApplication openURL:]` method to compile with Xcode 16. ([#911](https://github.com/openid/AppAuth-iOS/pull/911))

# 1.7.6
- Fix OIDExternalUserAgentIOSCustomBrowser on versions iOS 10+ ([#871](https://github.com/openid/AppAuth-iOS/pull/871))
- Update runners in tests.yml to macos-13. ([#886](https://github.com/openid/AppAuth-iOS/pull/886))

# 1.7.5
- Use correct xcconfig syntax for podspec ([#851](https://github.com/openid/AppAuth-iOS/pull/851))

# 1.7.4
- Adds defines module to AppAuth.podspec ([#845](https://github.com/openid/AppAuth-iOS/pull/845))

# 1.7.3
- Fix missing manifest in bundle using SPM ([#833](https://github.com/openid/AppAuth-iOS/pull/833))

# 1.7.2
 - Streamline copying of privacy manifest ([#830](https://github.com/openid/AppAuth-iOS/pull/830))

# 1.7.1
- Add back missing method to OIDAuthorizationResponse ([#825](https://github.com/openid/AppAuth-iOS/pull/825))
- Fix OIDTokenRequest for AppAuthCore and AppAuthTV ([#826](https://github.com/openid/AppAuth-iOS/pull/826))

# 1.7.0
- Introduce addtional http headers to OIDTokenRequest ([#770](https://github.com/openid/AppAuth-iOS/pull/770))
- Fix nullability annotation for -[OIDExternalUserAgentIOS init] ([#727](https://github.com/openid/AppAuth-iOS/pull/727))
- Feat: allow custom nonce in OIDAuthorizationRequest ([#788](https://github.com/openid/AppAuth-iOS/pull/788))
- Add privacy manifest ([#822](https://github.com/openid/AppAuth-iOS/pull/822))

# 1.6.2
- Increased minimum iOS and macOS versions to 9.0 and 10.12 respectively to fix [framework build issue](https://github.com/openid/AppAuth-iOS/issues/765)

# 1.6.1
- Increased minimum iOS and macOS versions to fix [build issue](https://github.com/openid/AppAuth-iOS/pull/761)

# 1.6.0
- Added a `prefersEphemeralSession` parameter for external user-agents. ([#645](https://github.com/openid/AppAuth-iOS/pull/645))
- Fixed errors encountered when using secure coding to decode `OIDAuthState`. ([#656](https://github.com/openid/AppAuth-iOS/pull/656), [#721](https://github.com/openid/AppAuth-iOS/pull/721))

# 1.5.0
- Improved tvOS support. ([#111](https://github.com/openid/AppAuth-iOS/issues/111))
- ASWebAuthenticationSession on macOS. ([#675](https://github.com/openid/AppAuth-iOS/pull/675))

# 1.4.0

## Added

1. Support for Swift Package Manager

# 1.3.1

## Fixes

1. Removed `UIWebView` reference in comment

# 1.3.0

## Notable Changes

1. Support for Mac Catalyst

# 1.2.0

## Notable Changes

1. Support for iOS 13

# 1.1.0

## Notable Changes

1. [OpenID Connect RP-Initiated Logout](http://openid.net/specs/openid-connect-session-1_0.html#RPLogout) implemented
2. Added logic for the `azp` claim

## Fixes

1. Scheme comparison for redirects is now case insensitive
2. Improved error handling during discovery when a non-JSON document
   is encountered.

# 1.0.0

1.0.0! 🎉

## Notable Changes

1. **All deprecated APIs removed.** Please ensure your code builds on
   version 0.95.0 with no deprecation warnings before upgrading!
   Notably, if you started with a version of AppAuth prior to 0.93.0
   you will need to follow the instructions in 
   [Upgrading to 0.93.0](#upgrading-to-0930)
2. Updated for iOS 12, and Xcode 10. **Xcode 10 is now required.**
   NB. per policy, AppAuth supports many older versions of iOS and
   macOS, but only the current Xcode toolchain.
   If you need to stay on old versions of Xcode for some reason, stay
   on the pre-1.0 releases.
3. macOS 32-bit support removed. If you need this support, stay on the
   pre-1.0 releases.
4. `AppAuth/Core` subspec, and AppAuthCore Framework added to support
    iOS extensions.

# 1.0.0.beta2 (2018-09-27)

## Notable Changes

1. `AppAuth/Core` subspec, and AppAuthCore Framework added to support
    iOS extensions.

# 1.0.0.beta1 (2018-09-27)

First 1.0.0 beta!  HEAD is now tracking changes for the 1.0.0 release.
The `pre-1.0` branch was cut prior to the breaking changes for 1.0.0,
bug fixes for critical issues may be backported for a time.

## Notable Changes

1. **All deprecated APIs removed.** Please ensure your code builds on
   version 0.95.0 with no deprecation warnings before upgrading!
   Notably, if you started with a version of AppAuth prior to 0.93.0
   you will need to follow the instructions in 
   [Upgrading to 0.93.0](#upgrading-to-0930)
2. Updated for iOS 12, and Xcode 10. **Xcode 10 is now required.**
   NB. per policy, AppAuth supports many older versions of iOS and
   macOS, but only the current Xcode toolchain.
   If you need to stay on old versions of Xcode for some reason, stay
   on the pre-1.0 releases.
3. macOS 32-bit support removed. If you need this support, stay on the
   pre-1.0 releases.

## Fixes

1. All fixes in the 0.95.0 release are incorporated in this release.

# 0.95.0 (2018-09-27)

## Fixes

1. `x-www-form-urlencoded` encoding and decoding should be 100%
   spec compliant now, previously the `+` character was not decoded as
   0x20 space. https://github.com/openid/AppAuth-iOS/pull/291

2. `scope` no longer sent during token refresh (was redundant)
    https://github.com/openid/AppAuth-iOS/pull/301

# 0.94.0 (2018-07-13)

## Fixes
1. `form-urlencode` client ID and client secret in Authorization header

## Added

1. Samples have icons now!
2. Output trace logs by defining `_APPAUTHTRACE`

# 0.93.0 (2018-06-26)

## Notable Changes

1. Implements OpenID Connect (ID Token handling) and the OpenID Connect
   RP Certification test suite.
   https://github.com/openid/AppAuth-iOS/pull/101

2. The `OIDAuthorizationUICoordinator` pattern was genericized to
   support non-authorization external user-agent flows like logout
   (though none are directly implemented by AppAuth, yet). 
   `OIDAuthorizationUICoordinator*` classes renamed to
   `OIDExternalUserAgent*`.
   https://github.com/openid/AppAuth-iOS/pull/196
   https://github.com/openid/AppAuth-iOS/pull/212
   See [Upgrading to 0.93.0](#upgrading-to-0930).

3. Added custom browser support on iOS. Provides several 
   convenience implementations of alternative external user-agents on
   iOS such as Chrome and Firefox. These are intended for
   **enterprise use only**, where the app developers have greater
   control over the operating environment and have special requirements
   that require a custom browser like Chrome.
   See the [code example](https://github.com/openid/AppAuth-iOS/issues/200#issuecomment-364610027).
   https://github.com/openid/AppAuth-iOS/issues/200
   https://github.com/openid/AppAuth-iOS/pull/201

## Upgrading to 0.93.0

0.93.0 deprecates several methods. To update your code to avoid the
deprecated methods (which will be required for the 1.0.0 release),
you will need to make changes.

If you implemented your own `OIDAuthorizationUICoordinator`, or called
the methods which accepted a `UICoordinator` instance, you will need to
update to the new method names. See the deprecation error messages
for the new methods to use in those cases.

Most users who are using the convenience methods of AppAuth will only
need to make the following 3 minor changes to their AppDelegate:

### Import:

Change
```objc
@protocol OIDAuthorizationFlowSession;	
```
to
```objc
@protocol OIDExternalUserAgentSession;
```

### Property:

Change
```objc
@property(nonatomic, strong, nullable) id<OIDAuthorizationFlowSession> currentAuthorizationFlow;	
```
to
```objc
@property(nonatomic, strong, nullable) id<OIDExternalUserAgentSession>currentAuthorizationFlow;
```

###  Implementation of `-(BOOL)application:openURL:options:`
Change
```objc
if ([_currentAuthorizationFlow resumeAuthorizationFlowWithURL:url]) {	
```
to
```objc
if ([_currentAuthorizationFlow resumeExternalUserAgentFlowWithURL:url]) {
```

See also the changes made to the sample which you can copy:
https://github.com/openid/AppAuth-iOS/commit/619bb7c7d5f83cc2ed19380d425ca8afa279644c?diff=unified


# 0.92.0 (2018-01-05)

## Improvements

1. Added an official Swift sample, and included Swift testing in the
   continuous integration tests.

# Pre 0.92.0

No changelog entries exist for changes prior to 2018, please review the
[git history](https://github.com/openid/AppAuth-iOS/commits/0.91.0).
