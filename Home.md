<html><head></head><body><h1>Neollama</h1>
<p>Neollama is a small terminal chat for <strong>local AI models</strong> running on <a href="https://github.com/ggml-org/llama.cpp">llama.cpp</a>. Besides chatting, the AI can <strong>suggest shell commands</strong> (you approve every one), <strong>search the web</strong> and <strong>open pages</strong>, so it can actually do things on your computer.</p>
<p>It is two files: <code>neollama.sh</code> (starts llama-server, SearXNG and the chat) and <code>neollama.py</code> (the chat itself).</p>
<blockquote>
</blockquote>
<h2>Quick start</h2>
<pre><code class="language-bash">./neollama.sh search qwen     # browse GGUF models on Hugging Face and download one
./neollama.sh                 # pick a .gguf from the folder and start chatting
</code></pre>
<p>Then just talk to it. Type <code>/help</code> in the chat for the command list.</p>
<h2>Pages</h2>

Page | What is in it
-- | --
Installation | Requirements and folder layout
Running Neollama | neollama.sh arguments, quoted llama-server flags, environment variables
Downloading Models | get and search
Chat Commands | /regen, /nocode, /more, Ctrl+C and friends
Settings | The neollama.conf file and every option
How It Works | GOAL / RUN / SEARCH / OPEN, steps, PVL
Web Search | SearXNG, DuckDuckGo fallback, opening pages
Safety | What is approved, what is blocked, known limits
System Detection | How Neollama tells the AI about your PC
Troubleshooting | Common errors and fixes

</body></html>