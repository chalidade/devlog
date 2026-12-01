# Releasing a Web App to Google Play as a TWA

toowl's Android app is a Trusted Web Activity: a thin Android shell that opens
https://toowl.my.id/ in Chrome without an address bar. Every deploy to the site
reaches app users without a new store release. These are the steps I follow, so
I don't have to rediscover them next time.

## The approach

1. **Tools, once.** `npm i -g @bubblewrap/cli`, then `bubblewrap doctor`. Let it
   download its own JDK 17 and Android SDK.
2. **Site first.** The manifest (with `maskable` and `monochrome` icons), the
   icons, `/.well-known/assetlinks.json` and the privacy page must already be
   live, because Bubblewrap downloads the icons from the deployed site.
3. **Upload key.** `keytool -genkeypair -keystore android.keystore -alias toowl
   -keyalg RSA -keysize 2048 -validity 10000`. Store the file and both passwords
   in a password manager plus an off-laptop backup. Never commit it.
4. **Build.** In `android/`: `bubblewrap update --skipVersionUpgrade`, then
   `bubblewrap build`. Upload `app-release-bundle.aab`; sideload
   `app-release-signed.apk` with `adb install` to try it.
5. **Digital Asset Links.** Put two SHA-256 fingerprints in `assetlinks.json`:
   the upload key (`keytool -list -v … | grep SHA256`) and Google's app signing
   key (Play Console → App integrity → App signing, only after the first AAB is
   uploaded). Deploy, then check with Google's Statement List tester.
6. **Play Console.** Create the app, fill App content (privacy policy, no ads,
   Data safety, target audience, content rating), the store listing (512 icon,
   1024×500 feature graphic, phone screenshots), then upload the AAB to
   **Closed testing**.
7. **Production.** Only after the closed test has run long enough (see below):
   Production → Create release → same AAB → submit for review.

Later releases are only needed when `twa-manifest.json` changes:
`bubblewrap update` (bumps the version code) and `bubblewrap build`, commit the
manifest, upload the new AAB.

## Gotchas
- The package name (`id.my.toowl`) is permanent after the first upload. Decide
  it before the first build.
- Without the Play signing key's fingerprint in `assetlinks.json`, the app
  still runs but shows an address bar. GitHub Pages also drops dot-folders
  unless the upload step uses `include-hidden-files: true`.
- A personal developer account created after November 2023 must run a closed
  test with at least 12 testers for 14 days in a row before Production unlocks.
- Health features need an organization account, so the medical tools are
  flagged `webOnly` and hidden when the site detects it is running inside the
  app.

## When to use it
A TWA fits when the product is already a good PWA and the store is mainly a
distribution channel. It does not fit when you need native APIs Chrome does not
expose, or a store that rejects "just a website" (Apple, see the App Store note).
