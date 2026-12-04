# SAVANT models

Model files the SAVANT apps download the first time they need them, so the installer stays small.
The apps check every download against the SHA-256 below before using it.

## Stem separation: `savant-stems-4.onnx`

Splits a song into vocals, drums, bass and other. Download it from the
[`stems-v1` release](https://github.com/anatocismusglobal/savant-models/releases/tag/stems-v1).

| | |
| --- | --- |
| Size | 157,258,825 bytes |
| SHA-256 | `9325b91c1f01d7206a8cd0b9069dc90b073c583b10d7850de96795188d52c1fa` |
| Source | Spleeter `4stems` pretrained model by Deezer Research, converted to ONNX by `tools/stems/export_spleeter_onnx.py` in the SAVANT source |
| Licence | MIT (see [LICENSE](LICENSE)) |

Spleeter: Romain Hennequin, Anis Khlif, Felix Voituret and Manuel Moussallam, "Spleeter: a fast and
efficient music source separation tool with pre-trained models", Journal of Open Source Software,
5(50), 2154, 2020. https://github.com/deezer/spleeter

### A note on using stems

Splitting a song doesn't change who owns it. Studying and practising with stems is fine. Releasing
music that uses part of someone else's recording needs permission (a sample clearance) from the
owners of the recording and the song.
