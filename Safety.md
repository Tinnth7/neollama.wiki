# Safety

Neollama lets a language model propose actions on your computer. It is built so that **you** stay in control, but a small local model can be wrong, so read what you approve.

## Commands

- Every command is shown as `Let AI run "..."? [y/N]`. Only `y` runs it, anything else (including just Enter) does not.
- Approved commands run through `sh` as **your user**, with no sandbox. Neollama does not check what a command does.
- A command that does not exist on your system is skipped without asking you, and the AI is told.
- The same command is never run twice for one question.
- The AI gets the last ~1500 characters of output. With `show_output` on, you see up to 4000.
- If you say no, the AI is told you did not run it.

To remove the risk completely, set `commands = false` (or use `/nocode` for one message).

## The web

- Search results and page text are labelled as untrusted for the AI, which is told not to follow instructions in them. This reduces, but cannot fully remove, prompt-injection risk. Do not approve a command just because a web page "told the AI" to run it.
- `OPEN:` refuses addresses that resolve to private, loopback or link-local IPs, so the AI cannot be tricked into reading your router or local services.
- **Known limit:** that check is done on the address the AI gave. If a public site redirects to a local address, the redirect is not re-checked.

Set `network = false` to disable all web access.

## Network exposure

- llama-server is started without `--host`, so it listens on localhost only. Be careful if you add `--host 0.0.0.0` in quoted flags, because anyone on your network could then use your model.
- The launcher binds SearXNG to `127.0.0.1`.
- `--no-webui` keeps llama.cpp's web page off unless you pass `--overwrite-web-ui`.

## Limits of the AI

Local models can misread a request or write a wrong command. The Post-Response Verification Loop helps notice failures, but it is another model answer, not a guarantee.