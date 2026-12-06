# Advertising (Google AdMob)

**Status: OFF until the ads phase.** Do not add the Ads SDK, ad code or network permission before the first build is
green and the developer asks for the ads phase.

## The developer's AdMob IDs

These identifiers are not secrets: they are embedded in every APK that shows ads.

- Publisher ID: `pub-5123274512720236`
- App ID: `ca-app-pub-5123274512720236~1799568570`

| Unit (name in AdMob) | Format | Reward | Ad unit ID | Plan |
|---|---|---|---|---|
| (no name) | Banner | none | `ca-app-pub-5123274512720236/4154209171` | **ENABLED** at the top of Home |
| Interstitial ads 2 | Interstitial | none | `ca-app-pub-5123274512720236/8287166975` | not used |
| Rewarded ads | Rewarded interstitial | 2 x "Reward" | `ca-app-pub-5123274512720236/6551271755` | not used |
| Rewarded ads 2.0 | Rewarded | 1 x "Reward" | `ca-app-pub-5123274512720236/4176160243` | optional later, only if the user chooses to watch; needs the developer's approval |
| Native ads | Native advanced | none | `ca-app-pub-5123274512720236/1261019553` | not used in v1 |
| App open ad | App open | none | `ca-app-pub-5123274512720236/4182695367` | not used |

The developer's stated wish: one small, polite, non-disturbing top banner, no timers, closable in one tap, only
while the app is open. Full-screen formats (interstitial, app open, rewarded interstitial) contradict that and
hard rule 5, so they stay unused unless the developer explicitly changes the decision.

## Rules for implementing the ads phase

1. One `AdConfig` object holds a flag per ad format. Default: only the banner is true (see AdConfig.kt skeleton).
2. Debug builds use Google's demo IDs; release builds use the real IDs, wired with Gradle `manifestPlaceholders`
   (App ID) and `buildConfigField` (unit IDs) per build type. Do not scatter real IDs through the source.
   Clicking real ads outside test mode risks the account being flagged for invalid activity.
3. Google's demo IDs (from developers.google.com/admob/android/test-ads and the quick-start page):
   - App ID: `ca-app-pub-3940256099942544~3347511713`
   - Banner, anchored adaptive: `ca-app-pub-3940256099942544/9214589741`
   - Banner, fixed size: `ca-app-pub-3940256099942544/6300978111`
   - Interstitial: `ca-app-pub-3940256099942544/1033173712`
   - Rewarded: `ca-app-pub-3940256099942544/5224354917`
   - Rewarded interstitial: `ca-app-pub-3940256099942544/5354046379`
   - Native: `ca-app-pub-3940256099942544/2247696110`
   - App open: `ca-app-pub-3940256099942544/9257395921`
4. Which SDK: Google's quick-start page said the legacy Google Mobile Ads SDK
   (`com.google.android.gms:play-services-ads`) is in maintenance mode and recommends the GMA Next-Gen SDK. Read the
   current next-gen quick start at developers.google.com/admob/android/next-gen and use the dependency line it
   gives. Do not guess a version. If it cannot do the job, say why before choosing the legacy one. Re-check the
   manifest meta-data name and the init call against that page.
5. Manifest: the AdMob App ID `<meta-data>` is mandatory; omitting it crashes the app at start. After building,
   check the merged manifest for permissions the SDK adds (network, advertising ID) and list them in the README and
   the privacy policy. Ads only in the flavor that is allowed to have them.
6. Placement: banner at the top of Home only. Hide it while a job is running. No ad on page-grid or processing
   screens. If the ad cannot load (no network), it takes up no space. Label it "Ad". Provide a close (X) button of at
   least 48dp, if Google's current policy allows a publisher-side close control (read it first; if it does not,
   say so and use a settings switch instead).
7. Offline: core tools must still work with no network. Ads are the only network use.
8. Consent and privacy: use Google's User Messaging Platform (UMP) consent flow where required (for example EEA and
   UK) before loading ads; follow developers.google.com/admob/android/privacy. The privacy policy must mention ads and
   the advertising ID; each store's data form must match.
9. Store policies: the ad policies of the PhonePe Indus Appstore, Xiaomi GetApps and Vivo's store have not been
   checked. Write down what each says before the first upload.
10. "Remove ads" as a one-time purchase needs each store's billing system; decide per store later.
