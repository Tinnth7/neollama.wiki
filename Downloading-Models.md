# Downloading Models

Both helpers need `wget`. They save the `.gguf` into the Neollama folder, where the model picker finds it.

## `get URL`

```bash
./neollama.sh get https://huggingface.co/user/repo/resolve/main/model-Q4_K_M.gguf
```

- A normal Hugging Face page link (`.../blob/...`) is converted to the direct download link, and `?download=true` style endings are dropped.
- The URL must end in `.gguf`.
- The file is downloaded as `name.gguf.part` and renamed when finished, so half-finished downloads never show up in the picker. **If it is interrupted, run the same command again and it resumes.**
- For gated or private models, set `HF_TOKEN=hf_xxx`.

## `search [words]`

```bash
./neollama.sh search qwen coder
```

1. Shows the top 15 GGUF repos on Hugging Face by downloads (filtered by your words, if any). Pick one by number.
2. Shows the `.gguf` files in that repo with their sizes (vision `mmproj` files are hidden). Pick one by number.
3. Downloads it like `get` does.

Needs `python3` as well as `wget`. If Hugging Face is unreachable you get "No models found".

## Picking a quantization

Smaller files (lower `Q` numbers) need less memory but are less accurate. As a rule of thumb the file size is roughly the memory the model needs, plus room for the context (`CTX`). If it does not fit, see [Troubleshooting](Troubleshooting).