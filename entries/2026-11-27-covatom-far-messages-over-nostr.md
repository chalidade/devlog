# Covatom: Private Messages to Far Contacts over Nostr

Covatom was built for nearby phones with no network. The next question was family
in another city: when any network is up, messages should reach them too, without
Covatom running a server.

- **Private messages travel over Nostr relays**, so there is no Covatom server to
  run or pay for; Bluetooth bridges carry them out to a phone that has a
  connection
- Contacts are added by username, like a chat app, on Android and iPhone
- Sealed-sender mail, and far messages kept on the phone rather than on a relay
- Group messages became end-to-end encrypted and signed by their sender
  (GroupSeal, 25 Nov)
- 29 Nov: SOS can reach far contacts too, new installs keep the identity key in
  secure hardware (0.63.0), and iOS 0.62.0 was prepared for the
  App Store with the new look
- A review pass before release fixed relay writes, event ids, re-sent mail and
  username claims

**Lesson:** "offline-first" does not mean "offline-only". The same encrypted
message should take whatever path exists, nearby radio or a public relay.

**Next:** open the Play listing to everyone after closed testing.
