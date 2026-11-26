# Tiiny: getting models onto the device

How to download, import and load models on a Tiiny device with the `tiiny` CLI
(v0.0.5, TiinyOS service 0.1.39). Facts below were checked against a real device
unless marked "community".

## Two paths

```
                       ┌──────────────── Tiiny device (e.g. 192.168.8.153) ────────────────┐
  tiiny download <id>  │                                                                   │
 ─────────────────────▶│  Store (tiiny ls -r) ──▶ disk (tiiny ls -d) ──▶ NPU-RAM (ls -l)   │
                       │                              ▲            tiiny load <id>        │
  tiiny import <hf_url>│                              │                                    │
 ─────────────────────▶│  HF repo ──download+convert──┘  (needs base model from Store)     │
                       └───────────────────────────────────────────────────────────────────┘
```

| Path | Source | Commands |
|---|---|---|
| Store | Prebuilt NPU models, `tiiny ls -r` | `tiiny download <model_id>` then `tiiny load <model_id>` |
| Hugging Face | Fine-tunes of a supported base model | `tiiny import <hf_url>` then `tiiny load <model_id>` |

Prefer the Store. Check `tiiny ls -r` before importing anything: the Store already
has many models (OCR, ASR, embeddings, rerankers, image gen, chat).

## Setup

```bash
tiiny connect 192.168.8.153   # select device; saved in ~/.local/tiiny/config.json
tiiny status                  # connected? activated? NPU-RAM usage, loaded models
```

## Store path

```bash
tiiny ls -r | grep -i ocr          # find model_id + NPU Usage %
tiiny top                          # current NPU-RAM; loaded models
tiiny unload <model_id>            # only if the new model will not fit
tiiny download <model_id>
tiiny ls -d                        # verify on disk (do not trust exit code, see below)
script -q /dev/null tiiny load <model_id>   # load needs a TTY
tiiny ls -l                        # verify loaded
tiiny run -m <model_id> -p "hello" # smoke test (chat models); -f <file> for images
tiiny run ocr -m <model_id> -f scan.png   # non-chat: ocr|asr|embed|image|rerank|tts
```

## Hugging Face import path

The device decides, before downloading anything, whether a repo is importable.
Answer `n` at the confirm prompt to use this as a free dry run.

```
 tiiny import <hf_url>
   ① architecture supported?          no ─▶ MODEL_ARCHITECTURE_UNSUPPORTED
   ② model card base_model supported? no ─▶ HF_BASE_MODEL_UNSUPPORTED
   ③ base model installed from Store? no ─▶ CONVERTER_BASE_MODEL_MISSING
   ④ download + convert ─▶ appears in `tiiny ls -d` ─▶ `tiiny load`
```

Dry run:

```bash
echo n | tiiny import https://huggingface.co/<org>/<repo>
```

Real import:

```bash
tiiny download <base_model_id>                 # step ③: base must come from Store
tiiny import https://huggingface.co/<org>/<repo> -d "description"
tiiny ls -d
script -q /dev/null tiiny load <model_id>
```

The device downloads from Hugging Face itself. A local `hf` CLI login does not
matter; gated or private repos are not known to work.

### Requirements

- Weights in safetensors. GGUF-only repos are rejected (official docs).
- `base_model` in the model card must name a supported base.
- That base model must already be downloaded from the Store.

### Checked results

| Repo | Result |
|---|---|
| `PaddlePaddle/PaddleOCR-VL-1.6` | `MODEL_ARCHITECTURE_UNSUPPORTED` (PaddleOCRVLForConditionalGeneration) |
| `PaddlePaddle/PaddleOCR-VL` | `HF_BASE_MODEL_UNSUPPORTED` (base ERNIE-4.5-0.3B) |
| `Tesslate/OmniCoder-9B` | `CONVERTER_BASE_MODEL_MISSING` until `Qwen/Qwen3.5-9B` is downloaded |
| `Qwen/Qwen3.5-9B` | same, install it from the Store instead |

Supported bases seen so far: `Qwen/Qwen3.5-9B` (official docs), Z-Image-Turbo,
FLUX.2-klein, ERNIE-Image (named in the architecture error). Community reports
add Qwen3.6-35B-A3B fine-tunes.

## Troubleshooting

| Symptom | Cause / fix |
|---|---|
| `tiiny load` hangs or errors without a terminal | Needs a TTY. Wrap: `script -q /dev/null tiiny load <id>` |
| `tiiny download` exits non-zero with "deadlock" | Community: download may still have succeeded. Check `tiiny ls -d` |
| `tiiny run` says "Selected model not loaded" but it is | `-m` needs the model ID (`PaddlePaddle/PP-OCRv6-Medium`), not the display name |
| `400 ... does not support chat` | Non-chat model: use `tiiny run <type>` (ocr, asr, embed, image, rerank, tts) |
| Load fails, not enough memory | `tiiny top`, then `tiiny unload <id>` (or `--all`) |
| Retry of a failed import fails oddly | Community: failed imports leave files under the repo name. Retry with a different name |
| Import fails after passing the check | Community: converter rejects F16 when base is BF16, text-only configs, single weight files > ~10 GB |

## References

- Official docs: https://dev.tiiny.ai
- Community import notes: https://www.tiinyverse.com
