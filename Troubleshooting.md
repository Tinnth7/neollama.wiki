# Troubleshooting

## Startup

**`llama-server not found. Install llama.cpp first.`**
Install llama.cpp and make sure `llama-server` is in your `PATH`.

**`llama-server failed to start, see llama.log`**
Open `llama.log` (in the Neollama folder). Common causes: a wrong model path, not enough memory, or the port is already used. Try `NGL=0` for CPU only, a lower `CTX`, a smaller model, or a different `PORT`.

**`Can't reach llama-server: ...`**
The server stopped or is on another port. Check `llama.log`. If you used `--port` in quoted flags, run through `neollama.sh` so Neollama gets the same port.

**`Neollama needs python-rich ...`**
Install it, see [Installation](Installation).

**`No .gguf files in ...`**
Put a model in the Neollama folder or run `./neollama.sh search`.

**Loading takes very long**
Big models take a while to load. Neollama waits up to about 2 minutes for the server.

## Web search

**`SearXNG: no working docker/podman`**
Start the Docker or Podman service, or ignore it. DuckDuckGo is used instead. `SEARX=0` hides the message.

**`SearXNG: JSON is off`**
Add `json` under `search: formats:` in SearXNG's `settings.yml` and restart it. The launcher-created config already has it.

**`DuckDuckGo blocked the request (bot check)`**
Use SearXNG, or wait and try again.

## Chat

**The AI never uses commands or the web**
Check `commands` and `network` in `/config`. Small models can also ignore the format, so try `/regen`, a bigger model, or `thinking = true`.

**Answers get cut off**
Use `/more` for a longer limit. For a longer context, set `CTX` higher (needs more memory).

**Answers are slow**
Turn `thinking` and `pvl` off. Raise `NGL` if you have GPU memory to spare.

**It says it cannot do something it could do before**
The conversation memory is trimmed over time. Restart Neollama for a clean start.

**Ctrl+C quit Neollama**
Ctrl+C at the empty prompt (while the AI is idle) quits. While the AI is working it only stops that step.

**Cannot type Vietnamese, Chinese or Japanese in kitty**
With fcitx5, add `GLFW_IM_MODULE=ibus` to `/etc/environment`, then log out and in.

**Colors look wrong**
The input bar uses truecolor. The source (`FIELD` in `neollama.py`) lists 256-color alternatives.