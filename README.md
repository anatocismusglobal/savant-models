# SAVANT models

Model files the SAVANT apps download the first time they need them, so the installer stays small.
The apps check every download against the SHA-256 below before using it.

## Stem separation: `savant-stems-4.onnx`

Splits a song into vocals, drums, bass and other. The apps fetch
[`stems/v1/savant-stems-4.onnx`](stems/v1/savant-stems-4.onnx) from
`https://raw.githubusercontent.com/anatocismusglobal/savant-models/main/stems/v1/savant-stems-4.onnx`.
Never replace a published file: put a new version in a new folder (`stems/v2/...`), because apps
already out there check the old file's checksum.

| | |
| --- | --- |
| Size | 78,662,679 bytes |
| SHA-256 | `3c81ecc707d7367e6fa39c807bded2acd8d16e87632a8bba57ca6efc7e5c12ab` |
| Source | Spleeter `4stems` pretrained model by Deezer Research, converted to ONNX by `tools/stems/export_spleeter_onnx.py --fp16` in the SAVANT source |
| Precision | Weights stored as float16 (half the download), computed in float32. Stems match the float32 model to 49 dB or better. |
| Licence | MIT (see [LICENSE](LICENSE)) |

Spleeter: Romain Hennequin, Anis Khlif, Felix Voituret and Manuel Moussallam, "Spleeter: a fast and
efficient music source separation tool with pre-trained models", Journal of Open Source Software,
5(50), 2154, 2020. https://github.com/deezer/spleeter

### A note on using stems

Splitting a song doesn't change who owns it. Studying and practising with stems is fine. Releasing
music that uses part of someone else's recording needs permission (a sample clearance) from the
owners of the recording and the song.

## Self-tape reader voice: `reader/v1/`

A natural-sounding reader for SAVANT PRO's Self-tape studio. It runs fully on the user's computer (in the browser,
no cloud voice, nothing sent anywhere). The Academy fetches these files from
`https://raw.githubusercontent.com/anatocismusglobal/savant-models/main/reader/v1/...` the first time someone
turns the natural voice on, checks each against the SHA-256 below, and keeps them on that computer.

| File | What it is | Size | SHA-256 |
| --- | --- | --- | --- |
| `kokoro-82m-v1.0-int8.onnx` | The voice model (Kokoro 82M v1.0, 8-bit weights) | 92,361,271 | `6e742170d309016e5891a994e1ce1559c702a2ccd0075e67ef7157974f6406cb` |
| `ort-wasm-simd-threaded-1.22.0.wasm` | ONNX Runtime Web 1.22.0 engine that runs the model in the browser | 11,210,254 | `71aef04959c5c1b6de461b6538e2058e306610034a85aad2742d0c7fd4533fe4` |
| `en-us.txt` | US English pronouncing dictionary (CMUdict, converted by HeadTTS) | 2,792,055 | `5edf7f0e8e8c49fdf5fa1d27481980d9a83edf2c9a89de5898a1a88eb215cd2e` |
| `vocab.json` | Kokoro phoneme ids | 1,144 | `70abefbe8a1c8865e43e0a43bbdc25b91a33e4aa053479d443ccf23e20a59e5d` |
| `voices/af_bella.bin` | Voice style (af_bella) | 522,240 | `f69d836209b78eb8c66e75e3cda491e26ea838a3674257e9d4e5703cbaf55c8b` |
| `voices/af_heart.bin` | Voice style (af_heart) | 522,240 | `d583ccff3cdca2f7fae535cb998ac07e9fcb90f09737b9a41fa2734ec44a8f0b` |
| `voices/af_nicole.bin` | Voice style (af_nicole) | 522,240 | `cd2191ab31b914ed7b318416b0e4440fdf392ddad9106a060819aa600a64f59a` |
| `voices/af_sarah.bin` | Voice style (af_sarah) | 522,240 | `4409fbc125afabacc615d94db5398d847006a737b0247d6892b7a9a0007a2f0a` |
| `voices/am_echo.bin` | Voice style (am_echo) | 522,240 | `3968b92c3c4cd1c4416dbded36c13eaa388a90d5788d02a13e4d781f5f8cf3c3` |
| `voices/am_fenrir.bin` | Voice style (am_fenrir) | 522,240 | `c27989f741f7ee34d273a39d8a595cc0837d35f5ced9a29b7cc162614616df43` |
| `voices/am_michael.bin` | Voice style (am_michael) | 522,240 | `1d1f21dd8da39c30705cd4c75d039d265e9bc4a2a93ed09bc9e1b1225eb95ba1` |
| `voices/am_puck.bin` | Voice style (am_puck) | 522,240 | `fcf73c989033e9233e0b98713eca600c8c74dcc1614b37009d5450ff4a2274a0` |
| `voices/bf_emma.bin` | Voice style (bf_emma) | 522,240 | `669fe0647f9dd04fcab92f1439a40eeb4c8b4ab1f82e4996fe3d918ce4a63b73` |
| `voices/bf_isabella.bin` | Voice style (bf_isabella) | 522,240 | `3754352c4aaa46d17f27654ab7518d65b62ad6163a0f55a5f4330c2da2c4e94f` |
| `voices/bm_george.bin` | Voice style (bm_george) | 522,240 | `c4b235a4c1f2cd3b939fed08b899ce9385638b763f7b73a59616c4fc9bd6c9bc` |
| `voices/bm_lewis.bin` | Voice style (bm_lewis) | 522,240 | `b8f671cef828c30e66fdf0b0756a76bba58f6bb3398cbbf27058642acbcedb97` |

Sources and licences (no GPL parts):

- **Kokoro-82M v1.0** by hexgrad, Apache License 2.0 ([LICENSE-Kokoro-Apache-2.0.txt](reader/v1/LICENSE-Kokoro-Apache-2.0.txt)).
  The 8-bit ONNX file and voices are from the kokoro-onnx project (MIT) by thewh1teagle; voices were unpacked
  from `voices-v1.0.bin` into raw little-endian float32 `[510, 1, 256]` files.
- **ONNX Runtime Web 1.22.0**, MIT ([LICENSE-onnxruntime-MIT.txt](reader/v1/LICENSE-onnxruntime-MIT.txt)).
- **en-us.txt** from HeadTTS by Mika Suominen, MIT ([LICENSE-HeadTTS-MIT.txt](reader/v1/LICENSE-HeadTTS-MIT.txt)),
  built from the CMU Pronouncing Dictionary (BSD-style licence, kept in the file's header).

Kokoro's voices are synthetic; they are not clones of real people. Never replace a published file: add `reader/v2/`.

## Dialogue isolator: `isolate/v1/`

Pulls the voice out of production audio (noise, music, other voices, the room's late echo) for SAVANT PRO's
Post / ADR > Dialogue isolate. It runs in SAVANT PRO Reader on the user's computer; nothing is uploaded. The app
fetches the three files below from
`https://raw.githubusercontent.com/anatocismusglobal/savant-models/main/isolate/v1/...` the first time someone
uses Dialogue isolate, checks each against its SHA-256, and keeps them on that computer.

| File | What it is | Size | SHA-256 |
| --- | --- | --- | --- |
| `savant-isolate.onnx` | The network's graph (spectrum in, correction out) | 1,539,660 | `57678e8a639fcc510102379cddf03e677ac9628f84053f414a07bc93742b235e` |
| `savant-isolate-1.data` | Weights, part 1 (float16) | 64,849,920 | `1277ab183b85b235dec008b54129d0dea9ee6c44accb8f0cec7192e3ce69e576` |
| `savant-isolate-2.data` | Weights, part 2 (float16) | 62,812,160 | `4997a7850d32e5031ba4590b5f5e1f71f70758b2a7de05aae907d15e2f37cd49` |

- **Source:** Inworld Voice Isolator v1, offline checkpoint (64M parameters, 48 kHz), by Inworld AI
  (https://github.com/inworld-ai/voice-isolator, https://huggingface.co/inworld/voice-isolator, source commit
  `c73b3fab`). Converted to ONNX by `tools/isolate/export_isolator_onnx.py` and packed by
  `tools/isolate/pack_isolator_onnx.py` in the SAVANT source. The Mamba scan is a custom ONNX op
  (`savant::SelectiveScan`) that SAVANT PRO Reader provides; STFT, iSTFT and the 8-second windows are done in the app.
- **Precision:** weights stored as float16, computed in float32. Output matches the original PyTorch model to 83 dB.
- **Licence:** Apache License 2.0, code and weights ([LICENSE-Inworld-Apache-2.0.txt](isolate/v1/LICENSE-Inworld-Apache-2.0.txt)).
  Inworld's NOTICE, which names the training data, is kept with the files ([NOTICE-Inworld.txt](isolate/v1/NOTICE-Inworld.txt)).

Never replace a published file: add `isolate/v2/`.

## Manuscript proofing (speech to text): `asr/v1/`

Lets SAVANT PRO's Post > Proof tab hear an audiobook narration and compare it with the manuscript (misread,
skipped, added and repeated words). It runs fully on the narrator's computer (ONNX Runtime Web, the same engine
file as `reader/v1/`), nothing is sent anywhere. The Academy fetches these from
`https://raw.githubusercontent.com/anatocismusglobal/savant-models/main/asr/v1/...` the first time someone proofs
a read, checks each against the SHA-256 below, and keeps them on that computer.

| File | What it is | Size | SHA-256 |
| --- | --- | --- | --- |
| `whisper-base-en-encoder-q8.onnx` | Whisper base.en audio encoder, 8-bit weights | 23,200,496 | `6842542cc7e7e6e467da7915a6287d5fdc3bf139b4e7aa0f3ed1c374132458cf` |
| `whisper-base-en-decoder-q8.onnx` | Whisper base.en text decoder (with and without cache, plus cross-attention for word timings), 8-bit weights | 53,706,349 | `0e2d97a0a668521a5c794c193a5353d3103930961b87813891ce661cb9528ccc` |
| `tokens.json` | The 50,257 text tokens (GPT-2 byte-level BPE strings, one per id) | 507,724 | `2d4e96560e324abcfaeaac6d24016c22f354ef9da213432b451e9a860b21d508` |
| `demo/lantern-keeper-read.wav` | Demo narration with five planted mistakes (24 kHz mono) | 1,487,324 | `4f61c6848634749c6e587e937ce67ce8d7742aedfa4dfbbce823a71628048415` |
| `demo/lantern-keeper-manuscript.txt` | The demo's manuscript | 464 | `0ab1f016b9caf3ae4914930133bfab2b96ec7fb39d910a813eb8103154ffbec6` |

Sources and licences (no GPL parts):

- **Whisper base.en** by OpenAI: code and model weights MIT ([LICENSE-Whisper-MIT.txt](asr/v1/LICENSE-Whisper-MIT.txt)).
- ONNX export by Xenova for Transformers.js (`Xenova/whisper-base.en`, `encoder_model_quantized.onnx` and
  `decoder_model_merged_quantized.onnx`), Apache License 2.0 ([LICENSE-transformers.js-export-Apache-2.0.txt](asr/v1/LICENSE-transformers.js-export-Apache-2.0.txt)).
  SAVANT only removed outputs it doesn't use (the encoder's and decoder's self-attention maps); weights unchanged.
- The demo narration was made with the Self-tape reader voice (Kokoro 82M, Apache-2.0, synthetic voice "am_michael");
  the story is original to SAVANT.

Never replace a published file: add `asr/v2/`.

## Lyrics from songs (speech to text for singing): `lyrics/v1/`

Lets SAVANT PRO's Study > Lyrics write down a song's words, timed to the music, on the user's own computer (nothing is
uploaded). The model is too big for one GitHub file, so it's stored in six parts; the app fetches
`https://raw.githubusercontent.com/anatocismusglobal/savant-models/main/lyrics/v1/ggml-large-v3-turbo-q5_0.bin.partN`
(N = 1..6) the first time someone opens Lyrics, checks each part, joins them, and checks the whole file.

| File | Size | SHA-256 |
| --- | --- | --- |
| `ggml-large-v3-turbo-q5_0.bin.part1` | 100,000,000 | `743b5f02d8cba759c03081ab806afa3374c86fbb1b296ca0fc48d9ce96f83eed` |
| `ggml-large-v3-turbo-q5_0.bin.part2` | 100,000,000 | `2349d8067b7a2046a499c6af6ae6b97c859cb8bc4c9ee551c741a54578f1e13e` |
| `ggml-large-v3-turbo-q5_0.bin.part3` | 100,000,000 | `b971bb4846b02882904fc9de6f0f920f5d85569652f54f95cdd0c4eab07e9c21` |
| `ggml-large-v3-turbo-q5_0.bin.part4` | 100,000,000 | `eae64f7f814fa05ccfc5d6d4ccb7788d499ed917991c8b039df34d9d330e582f` |
| `ggml-large-v3-turbo-q5_0.bin.part5` | 100,000,000 | `de5d058532050addecd62e8cf29c040f6d9ec919b25b9d7093d34fbcafd6ab26` |
| `ggml-large-v3-turbo-q5_0.bin.part6` | 74,041,195 | `b230ed1899dc766b7627a2de21b8ee773265b6a80f1c45c1745228a0b4556d3a` |
| Joined: `ggml-large-v3-turbo-q5_0.bin` | 574,041,195 | `394221709cd5ad1f40c46e6031ca61bce88931e6e088c188294c6d5a55ffa7e2` |

Sources and licences (no GPL parts):

- **Whisper large-v3-turbo** by OpenAI: code and model weights MIT ([LICENSE-Whisper-MIT.txt](lyrics/v1/LICENSE-Whisper-MIT.txt)).
- whisper.cpp's ggml conversion with 5-bit weights (`ggml-large-v3-turbo-q5_0.bin` from `huggingface.co/ggerganov/whisper.cpp`),
  MIT ([LICENSE-whisper.cpp-MIT.txt](lyrics/v1/LICENSE-whisper.cpp-MIT.txt)). Unchanged; split with `split -b 100000000`.

Lyrics written down from someone else's song are for the user's own practice; printing or releasing them needs the
songwriter's permission (the app says so). Never replace a published file: add `lyrics/v2/`.

