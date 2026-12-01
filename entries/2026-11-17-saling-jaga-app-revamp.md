# Saling Jaga: Redesigning the Whole App Against Mockups

The app grew screen by screen for a month. This revamp rebuilt every screen against
one set of mockups so it looks like one product.

- New palette, Plus Jakarta Sans, a clean white background and bottom navigation
- Home and group chat: QR button, an SOS bar with "Navigate", a pinned
  announcement, avatars beside messages and read marks
- Emergency became a full page with **SOS on a three-second hold**, so a pocket
  press does not wake the whole group
- Onboarding in three numbered steps, a radar for nearby phones, and one style for
  every pop-up
- `tools/release-local.sh` builds a signed release, Play's AAB included, from my own
  machine, reading the keystore from its own folder

**Lesson:** a redesign is cheapest as one pass against a finished mockup. Fixing
screens one at a time only moves the inconsistency around.

**Next:** bring the same features to people who join from a browser.
