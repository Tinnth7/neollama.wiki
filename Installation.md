<html><head></head><body><h1>Installation</h1>
<h2>Requirements</h2>

Needed | For | Notes
-- | -- | --
llama-server (llama.cpp) | Running the model | Must be in your PATH
python3 | The chat (neollama.py) | Also used by search
python-rich | Markdown rendering | Neollama exits with install hints if missing
A .gguf model | The AI | See Downloading Models
wget | get / search and SearXNG checks | Optional if you download models yourself
Docker or Podman | Local SearXNG web search | Optional, falls back to DuckDuckGo


<h3>Installing python-rich</h3>
<pre><code class="language-bash">sudo pacman -S python-rich        # Arch / CachyOS
sudo apt install python3-rich     # Debian / Ubuntu
pip install rich                  # any distro
</code></pre>
<h2>Get Neollama</h2>
<pre><code class="language-bash">git clone https://github.com/tinnth7/neollama
cd neollama
chmod +x neollama.sh
./neollama.sh search               # grab a model
./neollama.sh
</code></pre>
<h2>Folder layout</h2>
<p>Everything lives next to <code>neollama.sh</code>:</p>
<pre><code>neollama/
├── neollama.sh        launcher
├── neollama.py        the chat
├── neollama.conf      settings, created on first run (see Settings)
├── llama.log          llama-server output, rewritten each launch
├── searxng/           SearXNG config, created on first run if you use it
└── *.gguf             your models (the picker lists these)
</code></pre>
<p>The launcher does <code>cd</code> to its own folder (following symlinks), so you can symlink <code>neollama.sh</code> into a folder in your <code>PATH</code> and run it from anywhere. Models are still looked up in the real script folder.</p></body></html>