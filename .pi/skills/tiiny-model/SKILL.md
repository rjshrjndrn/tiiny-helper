---
name: tiiny-model
description: Download, import and load models on a Tiiny device with the tiiny CLI. Use when the user asks to put a model on Tiiny, load/unload a model, import a Hugging Face model to Tiiny, run "tiiny connect <ip>", or check whether a model is supported on Tiiny.
---

# Tiiny model loading

Reference: `../../../README.md` (repo root). Read it for the full command list,
import error codes and troubleshooting. Do not duplicate facts here.

## Rules

- Read-only commands are free: `status`, `top`, `ls -r|-d|-l`, `downloads ls`,
  `echo n | tiiny import <url>` (dry run).
- Ask the user before any command that changes the device: `download`, `import`
  (real), `load`, `unload`, `connect`. State the model and its NPU Usage % first.
- Never trust exit codes alone. Verify with `tiiny ls -d` / `tiiny ls -l`.
- `tiiny load` needs a TTY: `script -q /dev/null tiiny load <id>`.

## Flow

1. Device: `tiiny status`. Not connected or wrong IP: ask, then `tiiny connect <ip>`.
2. Find the model:
   - Store first: `tiiny ls -r | grep -i <name>`. Found: go to 4 with its model_id.
   - Hugging Face only: go to 3.
3. Import check (dry run): `echo n | tiiny import <hf_url>`.
   - `MODEL_ARCHITECTURE_UNSUPPORTED` / `HF_BASE_MODEL_UNSUPPORTED`: stop. Tell
     the user it cannot be imported and list Store alternatives of the same type.
   - `CONVERTER_BASE_MODEL_MISSING`: the base must come from the Store. Ask, then
     `tiiny download <base_id>` and re-run the dry run.
   - Confirm prompt shown: ask, then `tiiny import <hf_url> -d "<desc>" -y`.
4. On disk: if missing from `tiiny ls -d`, ask, then `tiiny download <model_id> -y`.
   Verify with `tiiny ls -d`.
5. Memory: `tiiny top`. If used % + model NPU Usage % > 100, ask which model to
   `tiiny unload`.
6. Load: ask, then `script -q /dev/null tiiny load <model_id> -y`. Verify `tiiny ls -l`.
7. Smoke test with the model ID (not display name) in `-m`:
   - Chat models: `tiiny run -m <model_id> -p "<prompt>"` (`-f <file>` for images).
   - Other types use a subcommand: `tiiny run ocr|asr|embed|image|rerank|tts`,
     e.g. `tiiny run ocr -m <model_id> -f <image>`.
   Use known input and compare the output. Report the result.
