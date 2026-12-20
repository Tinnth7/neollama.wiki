<html><head></head><body><h1>Running Neollama</h1>
<pre><code>./neollama.sh "[llama-server flags]" [neollama flags]
</code></pre>
<h2>The basics</h2>

Command | What happens
-- | --
./neollama.sh | Shows a numbered list of .gguf files in the folder to pick from
./neollama.sh file.gguf | Uses that model
./neollama.sh get URL | Downloads a model, see Downloading Models
./neollama.sh search [words] | Browses Hugging Face, see Downloading Models


<p>Quoted llama-server flags win over <code>CTX</code>, <code>NGL</code> and <code>PORT</code>.</p></body></html>