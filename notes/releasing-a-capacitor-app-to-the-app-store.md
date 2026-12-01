# Releasing a Web App to the App Store with Capacitor

toowl's iOS app is the same site wrapped in Capacitor 8. Unlike the Android
TWA, the whole `dist/` is bundled into the app, so every tool works offline and
nothing loads from toowl.my.id. That also means a site deploy does not update
the app: only a new App Store version does. These are my release steps.

## The approach

1. **Once.** Xcode (the store requires the iOS 26 SDK / Xcode 26 since April
   2026), Node 22, an active Apple Developer Program membership (USD 99/year),
   and an explicit App ID `id.my.toowl` with In-App Purchase enabled.
2. **Build.** `npm ci`, `npm run build:ios` (tsc + `vite build --base=/` +
   per-tool pages + `cap sync ios`), then `npx cap open ios`.
3. **Signing.** Target App → Signing & Capabilities → automatic signing, my
   team, bundle ID `id.my.toowl`, + In-App Purchase. Bump *Build* on every
   upload, *Version* on every release.
4. **Test.** Simulator and a phone: airplane mode, "Open in toowl" from Files,
   saving through the share sheet, camera/mic/location prompts, iPad layout.
   Tools that do not work on iOS go in `IOS_UNSUPPORTED` in the registry.
5. **App Store Connect.** New app, Productivity category, privacy policy URL,
   App Privacy "no data collected", 4+ age rating, iPhone 6.9" and iPad 13"
   screenshots, and the export-compliance answer (standard encryption: AES in
   qpdf and Web Crypto).
6. **Upload.** Any iOS Device → Product → Archive → Distribute → App Store
   Connect → Upload. About 15 minutes later it is in TestFlight; re-run the
   checks on the TestFlight build, then pick it on the version page → Add for
   Review → Submit, with a reviewer note that says how to try the native
   features.

**Without a Mac:** a `codemagic.yaml` workflow ("iOS → TestFlight") builds on
Codemagic's Macs, signs with an App Store profile fetched into Codemagic, bumps
the build number and uploads to TestFlight. I continue from step 6's review
part. The provisioning profile expires after a year and has to be recreated.

**In-App Purchase:** sign the Paid Apps Agreement (banking and tax) first,
create a non-consumable `toowl.pro`, and test with a Sandbox account or a
StoreKit configuration file. The app uses StoreKit 2 through a small local
Capacitor plugin, no server.

## Gotchas
- Guideline 4.2: Apple rejects apps that only show a website. The app earns its
  place with offline bundles, opening files from other apps, and saving through
  the share sheet.
- Guideline 3.1.1: no links to outside payments, so the tip link and the PWA
  install button are hidden inside the app.
- Guideline 5.1.1(ix): health features need an organization account, so the
  medical tools are hidden, same as on Play.
- `<a download>` does nothing in WKWebView; saving has to go through the share
  sheet.
- A Capacitor plugin object is a Proxy that answers `then`. Resolving a promise
  with it hangs; keep it boxed in another object.
- The membership must be renewed every year or the app leaves the store.

## When to use it
Capacitor fits when the web app should run offline inside the app and needs a
few native hooks. If the app can live as a thin online shell and you only target
Android, a TWA is less work.
