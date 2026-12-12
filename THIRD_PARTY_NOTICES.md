# Page OCR third-party notices

**Application developer** — TargetMathematics. The [MIT license](LICENSE)
covers the original Page OCR application code and artwork. Bundled third-party
software, fonts, and model weights retain their respective license terms.

## OCR models

- **Surya OCR 2** by Datalab and its contributors. The Myanmar fine-tune and
  the MLX and GGUF conversions are by pndaza. Page OCR ships the upstream
  checkpoints in their respective formats. The Surya weights and handwriting
  adapter are covered by the [modified OpenRAIL-M license](licenses/Surya-LICENSE.txt)
  and [model terms](MODEL-TERMS.md).
  [Datalab Surya OCR 2](https://huggingface.co/datalab-to/surya-ocr-2) ·
  [pndaza MLX](https://huggingface.co/pndaza/surya-ocr-burmese-8bit-MLX) ·
  [pndaza GGUF](https://huggingface.co/pndaza/surya-ocr-burmese-8bit-GGUF)
- **Burmese handwriting adapter on macOS** by TargetMathematics. It was
  trained using a subset of the Burmese Handwritten Sentence Dataset
  by Ah Maung Oo, DatarrX, and its handwriting contributors, under CC BY 4.0.
  The dataset examples were cropped into lines and augmented with synthetic
  pen width and skew variations. The bundle contains the adapter weights.
  [Dataset](https://huggingface.co/datasets/DatarrX/Burmese-Handwritten-Sentence-Dataset) ·
  [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) ·
  [Training notice](licenses/Burmese-Handwriting-NOTICE.txt)
- **PP-FormulaNet_plus-L and PP-DocLayoutV3 on macOS** by the PaddlePaddle
  authors, Apache 2.0. Page OCR uses the Core ML conversions from OhMyShot.
  [PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR) ·
  [OhMyShot conversion source](https://github.com/fzlzjerry/OhMyShot) ·
  [License and conversion notice](licenses/PP-FormulaNet-LICENSE.txt)
- **UniMERNet-small** by OpenDataLab, Apache 2.0. Page OCR uses the ONNX INT8
  encoder and decoder conversion packaged by prototypeguru.
  [UniMERNet](https://github.com/opendatalab/unimernet) ·
  [ONNX conversion and model card](https://huggingface.co/prototypeguru/math-solution-models) ·
  [License](licenses/LICENSE-UniMERNet-Apache-2.0.txt)
- **GLM-OCR on macOS** by Z.ai, MIT model weights. Page OCR uses the MLX
  community 4-bit conversion for local reads of handwritten formulas.
  [Original model](https://huggingface.co/zai-org/GLM-OCR) ·
  [MLX conversion](https://huggingface.co/mlx-community/GLM-OCR-4bit)

## Runtime, rendering and fonts

- **KaTeX** by the KaTeX contributors, MIT.
  [Source](https://github.com/KaTeX/KaTeX) · [License](licenses/KaTeX-LICENSE.txt)
- **Windows:** Electron (MIT) and Chromium (multiple licenses), PDF.js
  (Apache 2.0), and llama.cpp (MIT). Each distribution includes its own
  license or notices, including the notices for OpenMP and PDF.js dependencies.
  [Electron 45.6.2](https://github.com/electron/electron/tree/v45.6.2) ·
  [Chromium](https://chromium.googlesource.com/chromium/src/) ·
  [PDF.js 6.5.438](https://github.com/mozilla/pdf.js/tree/v6.5.438) ·
  [llama.cpp b13086](https://github.com/ggml-org/llama.cpp/tree/b13086) ·
  [llama.cpp license](licenses/llama.cpp-LICENSE.txt)
- **macOS:** MLX and MLX-VLM for vision inference, PDFium and pypdfium2
  for rendering, and Apple Vision and Core ML provided by macOS.
  [MLX](https://github.com/ml-explore/mlx) ·
  [MLX-VLM](https://github.com/Blaizzy/mlx-vlm) ·
  [pypdfium2](https://github.com/pypdfium2-team/pypdfium2) ·
  [PDFium](https://pdfium.googlesource.com/pdfium/)
- **Python and dependencies:** CPython and packages including ONNX Runtime,
  Pillow, NumPy, OpenCV, and Hugging Face Tokenizers. Licenses and package
  metadata are in the embedded Python distributions. A runtime inventory
  lists the exact packages and versions per build.
  [CPython](https://github.com/python/cpython) ·
  [ONNX Runtime](https://github.com/microsoft/onnxruntime) ·
  [Pillow](https://github.com/python-pillow/Pillow) ·
  [NumPy](https://github.com/numpy/numpy) ·
  [OpenCV Python wheels](https://github.com/opencv/opencv-python) ·
  [FFmpeg source](https://ffmpeg.org/download.html) ·
  [Tokenizers](https://github.com/huggingface/tokenizers)
- **Curve sketching:** SymPy and mpmath (BSD 3-Clause) and the
  ANTLR Python runtime (BSD 3-Clause). The app bundles these libraries
  for offline mathematical analysis of recognized graph equations.
  [SymPy](https://github.com/sympy/sympy) ·
  [mpmath](https://github.com/mpmath/mpmath) ·
  [ANTLR](https://github.com/antlr/antlr4)
- **Fonts:** STIX Two, XITS, Noto Sans Myanmar, Noto Serif Myanmar, Padauk,
  Padauk Book, and TharLon are under the SIL Open Font License.
  [Noto Myanmar](https://github.com/notofonts/myanmar) ·
  [Padauk and Padauk Book](https://software.sil.org/padauk/) ·
  [TharLon](https://code.google.com/archive/p/tharlon-font/)
  Latin Modern, Latin Modern Math and TeX Gyre Pagella are distributed
  under the terms provided with those fonts, including the GUST Font License.
- **Pyidaungsu 2.5.3:** Copyright MCF. Distributed under the SIL Open Font License 1.1.
  [Source](https://github.com/mcfnlp/Pyidaungsu/tree/master/Pyidaungsu2.5.3/Release) ·
  [License](macos/resources/MyanmarFonts/Pyidaungsu-OFL.txt)
  Copies of the terms accompany the font files in each package.
  [STIX Two](https://github.com/stipub/stixfonts) ·
  [XITS](https://github.com/aliftype/xits) ·
  [Noto Sans Myanmar](https://github.com/notofonts/myanmar) ·
  [Latin Modern](https://ctan.org/pkg/lm) ·
  [Latin Modern Math](https://ctan.org/pkg/lm-math) ·
  [TeX Gyre](https://ctan.org/pkg/tex-gyre) ·
  [TeX Gyre Math](https://ctan.org/pkg/tex-gyre-math)

Gemini cloud OCR uses the Google Gemini API when selected by the user.
Google's terms apply to that service. [Gemini API](https://ai.google.dev/gemini-api)
