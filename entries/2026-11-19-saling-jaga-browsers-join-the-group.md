# Saling Jaga: Browsers Join the Group, Voice and Radar Included

iPhones and laptops cannot speak Wi-Fi Direct to Android, so they join through a web
page the Android phone serves. This day made that page close to the app.

- **The phone serves the page over local https** with a P-256 certificate made on
  the spot, because browsers only allow the microphone and location on secure pages
- Push-to-talk records through an AudioWorklet with a low-pass filter before
  16 kHz, which removed clicks; voice messages work where the browser can encode AAC
- A member radar with distance and direction on the phone's own offline map tiles,
  served by the same phone
- Missing-person cards that browsers can post and mark as found, and private
  messages in the app's own formats
- Per-browser language, large text, dark mode, and keyboard and screen-reader use
- Pure helpers moved to `logic.js` and checked with `node --test` in CI

**Lesson:** "works in the browser" hides a dozen permissions. Plan for https,
microphone and location rules first; the features come easily after that.

**Next:** a name that works beyond Indonesia.
