---
license: openrail
base_model:
- datalab-to/surya-ocr-2
base_model_relation: finetune
pipeline_tag: image-text-to-text
tags:
- ocr
- gguf
- llama.cpp
- burmese
- myanmar
- pali
- document-parsing
language:
- my
- pi
---

# surya-ocr-burmese-8bit (GGUF)

8-bit GGUF build of [pndaza/surya-ocr-burmese-8bit-MLX](https://huggingface.co/pndaza/surya-ocr-burmese-8bit-MLX) — [datalab-to/surya-ocr-2](https://huggingface.co/datalab-to/surya-ocr-2) fine-tuned for **Burmese (Myanmar) document OCR**, focused on **Pāli (ပါဠိ)** and **nissaya (နိဿယ)** texts. Full-page OCR in surya's `high_accuracy_bbox` HTML format, including tables (native `<table>` HTML) and multi-column/magazine layouts.

## Update (2026-12-07)

Retrained to fix layout regressions in the initial release (2026-11-25):
- multi-column pages (magazines, parallel-text editions) produced collapsed
  full-width blocks with inaccurate bboxes — columns are now boxed correctly
- table images could degenerate into repeated lines instead of structured
  output — tables now emit native `<table>` HTML with all rows/cells

If you downloaded the initial release, re-pull the weights.

| file | size | notes |
|---|---|---|
| `surya-ocr-burmese-Q8_0.gguf` | 644MB | language model, Q8_0 — same CER as F16, ~40% faster |
| `surya-ocr-burmese-mmproj-F16.gguf` | 196MB | vision projector (required) |

## Use (llama.cpp ≥ b4xxx / 0.2.0)

```bash
llama-server -m surya-ocr-burmese-Q8_0.gguf \
  --mmproj surya-ocr-burmese-mmproj-F16.gguf \
  --host 127.0.0.1 --port 8080 -c 8192 -ngl 99
```

```python
# /v1/chat/completions, OpenAI-compatible
messages = [{"role": "user", "content": [
    {"type": "image_url", "image_url": {"url": "data:image/png;base64," + b64_page}},
    {"type": "text", "text": "OCR this image to HTML. Each block is a div with "
                             "data-label and data-bbox (x0 y0 x1 y1, normalized 0-1000)."},
]}]
```

Works on CPU, Apple Silicon (Metal), and CUDA.

## Results (greedy, unseen Burmese book)

| model | CER |
|---|---|
| stock surya-ocr-2 | ~1.9–2.9% |
| **surya-ocr-burmese-8bit (Q8_0)** | **~0.2–0.5%** |

## Training data

| source | type |
|---|---|
| [pndaza/surya-ocr-burmese-books](https://huggingface.co/pndaza/surya-ocr-burmese-books) | real scanned Burmese books — sermons, Pāli texts, nissaya glosses (GT manually reviewed) |
| [freococo/myanmar_complex_document_layouts](https://huggingface.co/datasets/freococo/myanmar_complex_document_layouts) | real complex document layouts (auto-converted) |
| synthetic render corpus (in-house) | rendered pages — prose, tables, magazine layouts — 8 Myanmar fonts, scan degradation |

## Notes

- Same weights as the MLX repo (LoRA merged; no adapter needed). The mmproj vision projector stays F16 by design — quantizing it was never validated and costs little.
- ggml detail for anyone rebuilding: `blk.N.ssm_a` stores precomputed `-exp(A_log)`, not raw `A_log`.

## Acknowledgements & license

Fine-tune of [datalab-to/surya-ocr-2](https://huggingface.co/datalab-to/surya-ocr-2) (Datalab); patched from their official GGUF build. Weights inherit surya's **OpenRAIL-M (modified)** license — free for research, personal use, and small startups; broader commercial use requires a Datalab license.

