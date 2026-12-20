<html><head></head><body><h1>How It Works</h1>
<p>Neollama talks to llama-server's OpenAI-style API (<code>/v1/chat/completions</code>, streamed) and waits for <code>/health</code> at startup (up to 2 minutes while the model loads).</p>
<h2>The action protocol</h2>
<p>The AI is told to answer in plain text. When a request needs something done, it writes special lines, which Neollama hides from the screen and acts on:</p>

Line | Meaning
-- | --
GOAL: ... | What the user wants in the end (shown as Goal: ... if show_goal is on)
RUN: command | A shell command to run, only after you press y
SEARCH: query | A web search
OPEN: url | Read a web page


<p>Up to 3 checks per question. Turn it off with <code>pvl = false</code> to save the extra step.</p>
<h2>Details</h2>
<ul>
<li>Replies are generated with temperature 0 (<code>/regen</code> uses 0.8 and a random seed).</li>
<li>Default length limit is 800 tokens (<code>/more</code> doubles it, thinking triples it).</li>
<li>Conversation memory: the system prompt and examples are always kept, plus roughly the last 10 messages. Older ones are dropped now and then.</li>
<li>One-time reminders (like "do not use the internet this time") are removed from the history after use.</li>
<li>With <code>thinking</code> on, a <code>Thinking...</code> note shows while the model reasons.</li>
</ul></body></html>