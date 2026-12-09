---
license: other
license_name: mixed-mit-apache-2.0
license_link: https://huggingface.co/prototypeguru/math-solution-models/tree/main/licenses
tags:
  - onnx
  - gguf
  - math
  - formula-recognition
  - on-device
---

# Math Solution App: on-device models

Model files downloaded by the **Math Solution App** (Android). Everything runs offline on the phone.
`models.json` lists every pack, file, size and SHA-256 checksum.

| Pack | Files | Size | Runtime | Licence |
|---|---|---|---|---|
| Formula Detector | `pix2text-mfd/` (model downloaded from the original repo, pinned) | 80 MB | ONNX Runtime | MIT |
| Question Reader | `unimernet-small-int8/` | 209 MB | ONNX Runtime | Apache-2.0 |
| AI Solver | `deepseek-r1-distill-qwen-1.5b-q4_k_m.gguf` | 1117 MB | llama.cpp | MIT |

## Sources and changes
- **UniMERNet-small** by OpenDataLab ([GitHub](https://github.com/opendatalab/unimernet), Apache-2.0).
  Converted from PyTorch to ONNX (encoder + KV-cached decoder) and INT8 weight-quantised.
  Output was verified to match the original model.
- **Pix2Text MFD 1.5** by breezedeus ([Hugging Face](https://huggingface.co/breezedeus/pix2text-mfd-1.5), MIT). Not re-hosted: the app downloads it from the original repo at a pinned commit and checks its SHA-256.
- **DeepSeek-R1-Distill-Qwen-1.5B** by DeepSeek (MIT), GGUF Q4_K_M quantisation, unmodified.

Full licence texts are in `licenses/`.
