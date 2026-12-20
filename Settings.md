<html><head></head><body><h1>Settings</h1>
<p>Settings live in <code>neollama.conf</code>, next to <code>neollama.py</code>. It is created with defaults the first time you start Neollama. Type <code>/config</code> in the chat to edit it (opens <code>$VISUAL</code>, then <code>$EDITOR</code>, then the first of nano, micro, vim, vi; <code>xdg-open</code> if none exist).</p>
<p><strong>Changes apply to your next message</strong>, except <code>auto_detect</code>, which applies when Neollama starts. Settings added in newer versions are appended to an older file automatically.</p>
<h2>File format</h2>
<pre><code class="language-ini"># Let the AI search the web and open pages
network = true
</code></pre>
<p>One <code>name = value</code> per line. Values: <code>true/false</code>, <code>on/off</code>, <code>yes/no</code>, <code>1/0</code>. Anything after <code>#</code> is a comment.</p>
<h2>Options</h2>

Setting | Default | What it does
-- | -- | --
thinking | false | Lets the model think before answering. Slower, better for hard questions. The length limit is tripled while thinking
network | true | The AI may search the web and open pages
commands | true | The AI may suggest commands (you still approve each one)
show_output | false | Shows the result of every command the AI ran
show_stats | true | Shows seconds taken and tokens per second under each answer
auto_detect | true | Tells the AI what Neollama detected about your PC. Off = the AI must find out itself by running commands
show_goal | true | Shows Goal: ... before the AI acts
tips | true | Shows a startup hint when a known problem is noticed
pvl | true | Post-Response Verification Loop, see How It Works


<p>With both <code>network</code> and <code>commands</code> off, the AI is simply a chat model.</p></body></html>