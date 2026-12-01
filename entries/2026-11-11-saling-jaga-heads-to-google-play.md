# Saling Jaga Heads to Google Play Closed Testing

[Saling Jaga](https://covatom.com) (now Covatom) moved from "download the APK" to
Google Play closed testing. Most of the work was fitting the store's rules, not code.

- Settled the application ID Play Console accepted, and kept invite links working
  for phones that still have the old package installed
- Raised `minSdk` to 24 so Play's automatic protection applies to the build
- **Hid the first-aid guide in the Play build only**: medical content needs an
  organisation account on Play, and I would rather ship the rest now than wait
- The site's download button now points to the closed test instead of the APK
- Changed the licence from AGPL to proprietary and removed the open-source claims
  from the site and README, so nothing promises code people cannot see
- Rendered 16:9 tablet screenshots for the listing

**Lesson:** a store listing is a second spec. Reading its policies first decides
what ships in which build, before a reviewer decides it for you.

**Next:** recruit testers from the people who asked for the app on Threads.
