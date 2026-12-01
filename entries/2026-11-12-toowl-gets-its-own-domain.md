# toowl Gets Its Own Domain and a Real Noise Remover

toowl, my browser-only toolbox, moved from a GitHub Pages sub-path to
[toowl.my.id](https://toowl.my.id), and gained its first heavy audio model.

- **Moved to toowl.my.id** with the build served at the root (`--base=/`), its own
  CNAME and robots.txt
- Noise remover for audio and video: started with RNNoise, then made DeepFilterNet 3
  the default and kept RNNoise as the fast option; both run on the device
- Each model's latency is removed after processing, so a cleaned video keeps lip sync
- Background music for videos (volume, loop, fade and ducking under speech)
- New everyday tools: splitting a bill, a lucky draw and arisan, GPA and savings
  calculators

**Lesson:** a small fast model and a big good model are both worth shipping. Let
people choose, and make the good one the default.

**Next:** a design that looks like a product, not a side project.
