---
license: openrail
base_model:
- datalab-to/surya-ocr-2
base_model_relation: finetune
library_name: mlx
pipeline_tag: image-text-to-text
tags:
- ocr
- mlx
- burmese
- myanmar
- pali
- document-parsing
language:
- my
- pi
---

# surya-ocr-burmese-8bit (MLX)

[datalab-to/surya-ocr-2](https://huggingface.co/datalab-to/surya-ocr-2) fine-tuned for **Burmese (Myanmar) document OCR**, with a focus on **Pāli (ပါဠိ)** and **nissaya (နိဿယ)** — the Pāli-with-Burmese-gloss commentary style that dominates Burmese religious print. Full-page OCR in surya's `high_accuracy_bbox` format (HTML with per-block `data-label` + `data-bbox`), including tables (native `<table>` HTML) and multi-column/magazine layouts.

This repo: **8-bit MLX** — the recommended serving size (CER-identical to bf16, ~50% faster decode), LoRA pre-merged, loads standalone. [adapter/](adapter) carries the ~53MB LoRA for anyone continuing training on the base.

**GGUF / llama.cpp users** → [pndaza/surya-ocr-burmese-8bit-GGUF](https://huggingface.co/pndaza/surya-ocr-burmese-8bit-GGUF)

## Update (2026-12-07)

Retrained to fix layout regressions in the initial release (2026-11-25):
- multi-column pages (magazines, parallel-text editions) produced collapsed
  full-width blocks with inaccurate bboxes — columns are now boxed correctly
- table images could degenerate into repeated lines instead of structured
  output — tables now emit native `<table>` HTML with all rows/cells

If you downloaded the initial release, re-pull the weights.

## Use (mlx-vlm ≥ 0.6)

```bash
pip install mlx-vlm
python -m mlx_vlm.server --model pndaza/surya-ocr-burmese-8bit-MLX --port 8901
```

```python
from mlx_vlm import load, generate
from mlx_vlm.prompt_utils import apply_chat_template

model, processor = load("pndaza/surya-ocr-burmese-8bit-MLX")
prompt = ("OCR this image to HTML. Each block is a div with data-label and data-bbox "
          "(x0 y0 x1 y1, normalized 0-1000).")
templated = apply_chat_template(processor, model.config, prompt, num_images=1)
out = generate(model, processor, templated, image="page.png",
               max_tokens=4096, temperature=0.0)
print(out.text)
```

## Results (greedy, 4096 tokens)

Character error rate on an unseen Burmese book (test split of the training-data repo):

| model | CER |
|---|---|
| stock surya-ocr-2 | ~1.9–2.9% |
| **surya-ocr-burmese-8bit** | **~0.2–0.5%** |

~260 tok/s decode on M-series; ~6.5s per dense full page end-to-end.

## Training data

| source | type |
|---|---|
| [pndaza/surya-ocr-burmese-books](https://huggingface.co/pndaza/surya-ocr-burmese-books) | real scanned Burmese books — sermons, Pāli texts, nissaya glosses (GT manually reviewed) |
| [freococo/myanmar_complex_document_layouts](https://huggingface.co/datasets/freococo/myanmar_complex_document_layouts) | real complex document layouts (auto-converted) |
| synthetic render corpus (in-house) | rendered pages — prose, tables, magazine layouts — 8 Myanmar fonts, scan degradation |

All pages held out from training are in the dataset's `validation`/`test` splits.

## Acknowledgements & license

Fine-tune of [datalab-to/surya-ocr-2](https://huggingface.co/datalab-to/surya-ocr-2) (Datalab). Weights inherit surya's **OpenRAIL-M (modified)** license — free for research, personal use, and small startups; broader commercial use requires a Datalab license.

