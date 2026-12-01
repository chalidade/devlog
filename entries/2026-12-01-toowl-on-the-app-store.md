# toowl Is on the App Store

The iOS app passed review and is live on the App Store, the same day the free
plugin went live on WordPress.org.

- Version 1.0 is the whole site bundled with Capacitor, so every tool works
  offline on an iPhone
- Version 1.1 adds toowl Pro as a one-time purchase through StoreKit, with
  Restore Purchases, for the heavy AI, RAW photo and CAD tools; the website stays
  free with no limits
- Added English and Indonesian localisations so the store lists both languages
- Builds go to TestFlight through Codemagic, which runs the iOS build on a Mac in
  the cloud, since I build on Linux

**Lesson:** you do not need to own a Mac to ship an iPhone app, but you do need
the build to be one script, because you never get to click through Xcode.

**Next:** open the Android app to everyone after closed testing.
