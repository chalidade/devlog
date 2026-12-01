# toowl: a New Design and Ready for the App Stores

A week of turning toowl from a website into a product that can live in stores.

- New "Command" design (17 Nov): near-black, one lime accent and my monogram as the
  logo, with Geist served from the site instead of a font CDN
- Relicensed from MIT to AGPL-3.0, so anyone who runs a modified copy as a service
  has to share it; earlier releases stay MIT
- **Google Play as a Trusted Web Activity**: assetlinks, a Bubblewrap config and a
  privacy page, so every site deploy reaches app users without a store release
- iOS with Capacitor, where the whole site is bundled and works offline
- Medical tools are hidden inside the Play app, because Play requires an
  organisation account for medical features
- New tools that day: PDF, Word, Excel and PowerPoint readers, DWG to PDF, image
  upscaling with Real-ESRGAN on WebGPU, and image to SVG

**Lesson:** one codebase can serve three stores if the differences live in a few
flags, not in forks.

**Next:** a way for site owners and developers to pay for what they use.
