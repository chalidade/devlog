# toowl: Four AI Tools That Run on the Device

Four AI tools, all running in the visitor's browser with no upload. The total
reached 149 tools that day.

- **Speech to text** with Whisper base on ONNX Runtime Web, with my own decoding
  instead of transformers.js: the mel features match Whisper's extractor, and long
  audio is cut into 30-second windows the same way OpenAI does it
- **Vocal remover** with SCNet (MIT weights) on WebGPU in a worker, checked against
  the PyTorch model before shipping
- **Object remover** with MI-GAN: paint over a person or a cable, and the model
  fills the gap
- Text to speech in Indonesian and English with MP3, M4A and WAV downloads
- The same engines run as paid [Apify](https://apify.com) Actors for people who want
  an API, alongside a Chrome extension and mosque and church website templates
  built that week
- Claude Code wrote most of the model export and worker code; I chose models with
  permissive licences and checked each output against the original model

**Lesson:** an AI feature is only private if the model runs where the file is.
Picking small, permissively licensed models is the real design work.

**Next:** release the iOS app and the WordPress plugin.
