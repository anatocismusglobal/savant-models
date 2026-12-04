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
