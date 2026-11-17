# Tiny Parcel: Play data-safety answers (v1)

Marketing, 2026-11-16. These answers are for Play Console → App content → Data safety, for `com.tinyparcel.app`. They're modelled on [Tiny Terminal's](../../idle-airport/store/data-safety.md).

What they're based on:
- The [spec](../docs/game-tiny-parcel-spec.md) and the series model: no analytics SDK, local save only, no account.
- The only data collected is what AdMob collects for its ads (rewarded and interstitial).

The AdMob lines use the same Google Mobile Ads SDK as Tiny Terminal, whose data types were confirmed on 2026-11-16 (kikanshathomas/tinyterminal `docs/admob.md`). **To confirm** against Tiny Parcel's own ads PR before submitting. The other lines marked **to confirm** wait for this game's billing PR and its backup rules.

## Overview questions

| Question | Answer | Note |
|---|---|---|
| Does your app collect or share any of the required user data types? | **Yes** | Only through the Google Mobile Ads SDK (AdMob), for its rewarded and interstitial ads. |
| Is all user data collected by your app encrypted in transit? | **Yes** | AdMob sends its data over HTTPS. The game itself sends nothing. |
| Which ways can users request that their data is deleted? | **No account, so no in-app request.** | Players can reset their advertising ID in Android settings, and uninstalling deletes the local save. Check whether Play asks for a deletion URL; if it does, point to tinyparcel.app/privacy. |
| Does your app let users create an account? | **No** | |
| Has the app been independently security-reviewed (MASA)? | **No** | |

## Data types (AdMob only)

These rows follow tinyterminal `docs/admob.md` (same SDK). **To confirm** for Tiny Parcel. The AdMob SDK collects and shares the advertising ID and app set ID, approximate location from IP, app interactions, and diagnostics and other app performance data, for advertising, analytics and fraud prevention, encrypted in transit.

| Data type | Collected | Shared | Optional? | Purposes |
|---|---|---|---|---|
| **Device or other IDs** (advertising ID, app set ID) | Yes | Yes | Required for ads to work | Advertising or marketing, Analytics, Fraud prevention, security and compliance |
| **Approximate location** (from IP address) | Yes | Yes | Required | Advertising or marketing, Analytics, Fraud prevention, security and compliance |
| **App interactions** (ad views, taps) | Yes | Yes | Required | Advertising or marketing, Analytics, Fraud prevention, security and compliance |
| **Diagnostics** and **Other app performance data** | Yes | Yes | Required | Advertising or marketing, Analytics, Fraud prevention, security and compliance |

**Not collected by the app or by us:**
- Name, email, phone, address or contacts.
- Precise location.
- Photos, videos, audio or files.
- Messages.
- Health or fitness data.
- Financial info, web history or installed apps.

## Notes

- **The game save** stays on the phone. Android's own backup may copy it to the player's Google account, so a save survives a reinstall (backup rules, as in Tiny Terminal). That backup is handled by Android, not by us, and we can't see it. Google's guidance says Android backup isn't "collection" by the developer; **to confirm** with Engineering.
- **The Remove Ads purchase** is processed by Google Play Billing. We have no server and receive no payment details. Purchase history isn't sent to us; the app only checks the purchase with Google Play on the phone. **To confirm** in the billing PR: if any purchase data reaches an Ubersoft server, add "Purchase history".
- **Consent:** in the EEA, UK and Switzerland, AdMob needs a consent message (Google's User Messaging Platform) before personalized ads. It is shown before ads where consent is required, and players can change their choice under Settings → Privacy options (built in Tiny Terminal by tinyterminal-dev #61; **to confirm** in Tiny Parcel). If they decline, Google shows non-personalized or limited ads.
- **No analytics:** no Firebase, crash reporter or other tracking SDK. If one is ever added, this form and the privacy policy must change first.
- **Target audience:** 13+ (recommended in [play-listing.md](play-listing.md), section 3). If Thomas adds under-13 groups, these answers change, because Families policy and child-directed ad settings apply.
