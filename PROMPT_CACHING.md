# Prompt caching

English · [Русский](PROMPT_CACHING.ru.md)

The details of prompt caching in the [SillyTavern QoL Pack](README.md). What it is and how to switch it on: [Prompt caching](README.md#prompt-caching) in the README.

## What reduces the saving

Only the start of a prompt that is identical to the previous request’s is read from the cache. A change near the top makes everything after it cost the normal price again. When caching cannot help in the current chat, the pack says so once per session.

- **Dice and random macros before the chat history:** A `{{roll}}` or `{{random}}` in a preset prompt before the chat history changes on every request, so nothing after it repeats. Under Prompt Post-Processing “Semi-strict” the system prompts before the history usually merge into one message with the macro, and then nothing is cached at all. Move the macro to a prompt after the chat history, or switch that prompt off. On Claude Sonnet 4.5 and 4.6, Haiku 4.5 and Opus 4.1, 4.5, 4.6 and 4.7, under Prompt Post-Processing “None”, OpenRouter sends a **System** prompt after the chat history before the history, so there give that prompt the role **User** ([below](#a-preset-prompt-you-switch-on-and-off)). Freaky Frankenstein 5.4 moved its dice to the end, so update an older Freaky Frankenstein 5; in Lucid Loom v3.3, switch off its “Chaos Modifier” prompt.
- **Lorebook entries that switch on by keyword near the top:** An entry placed before the character or the chat history comes and goes with its keywords, and each time the history after it costs the normal price. Place such entries at a depth (@D), so they change only the last messages, or make them **Sticky**, so they stay active for a number of messages. On Claude Sonnet 4.5 and 4.6, Haiku 4.5 and Opus 4.1, 4.5, 4.6 and 4.7, under “None”, an entry at a depth with the role System is sent before the chat history too: there, make it **Sticky**.
- **A prompt placed deep in the chat:** A prompt placed in the chat at a depth (an Author's Note, a preset or character prompt in the chat) is put back that many messages from the end on every request, so it and every message after it cost the normal price on every turn. At the usual depth of 4 that is a few messages; at a depth of 30 it can be most of the chat. The status line names the depth when such a prompt keeps more than ten messages, or more than a quarter of the prompt, from the cache. Give it a small depth, or place it before or after the chat history. On Claude Sonnet 4.5 and 4.6, Haiku 4.5 and Opus 4.1, 4.5, 4.6 and 4.7, under “None”, a **System** prompt at a depth is sent before the chat history: one that stays the same costs nothing extra there, and one that comes and goes costs the history each time.
- **Vector Storage for chats:** With **Vector Storage → Enabled for chat messages** on, Vector Storage rebuilds a block of past messages near the top on every request and takes those messages out of the history, so almost nothing repeats. The status line names it. Switch it off where you want caching to save.
- **Frequent summaries:** With **Summarize** placed before or after the main prompt, each new summary changes the prompt near the top once. Summarize less often, for example every 20 messages instead of every 10. Memory Books costs one turn when it creates a memory and hides the summarised messages; its memories are lorebook entries near the top, so a memory that switches on by keyword is the lorebook case above, unless memories are made constant entries.
- **Continue, impersonate and summaries on Qwen under Prompt Post-Processing “None” or “Merge”:** Under these modes SillyTavern sends its instruction for a Continue or an impersonate, and Summarize its request for a summary, as a system message at the end, and Qwen then reads at most the prompts before the chat history from the cache; the history costs the normal price. A reply after a system prompt at the end of the chat appears or changes (a prompt at depth 0, or a group nudge naming another character) reads no more than that either. Under “Semi-strict” the same requests read the whole prompt from the cache, unless dice or random macros sit before the chat history (above). With “Continue prefill” on, a Continue reads the whole prompt under any mode. Claude models are not affected.
- **Gaps of more than an hour:** A saved prompt lasts an hour after it was last used, half an hour on OpenAI GPT-5.6 and later. After a longer gap, the next message pays to save it again.
- **A chat that has outgrown its context size:** Once the chat no longer fits the context size, SillyTavern leaves out its oldest messages, so the history changes at its start on every turn and only the prompts before it are cached. Tick **Cache long chats** ([below](#cache-long-chats)), raise the context size if the model allows it, hide or summarize old messages, or continue in a new chat.

A swipe or a regenerate reads the whole request from the cache. After a change near the top (a prompt switched, an edit), the first swipe saves the request again and the swipes after it read it, as the next message does. An edit, a deleted or hidden message costs one turn at the normal price, then the chat repeats again.

### A preset prompt you switch on and off

Switching a prompt changes the request from that prompt on: the next request, a swipe or a message, pays to save everything after it once more, and the requests after it read it. Measured on Claude Sonnet 4.5 in a short test chat of about 2,000 tokens, with a prompt at the top of the prompt order: the swipe right after switching it on cost $0.0122, the next swipe $0.0010 and the next message $0.0016, where each would cost about $0.0063 without caching. Where the prompt sits in the Prompt Manager is not always where the model receives it:

- On Claude Sonnet 4.5 and 4.6, Haiku 4.5 and Opus 4.1, 4.5, 4.6 and 4.7, under Prompt Post-Processing “None”, OpenRouter sends every **System** prompt before the chat history, also one placed below **Chat History**. A System prompt you switch therefore costs the whole history once more, wherever it stands. Placed below **Chat History**, or directly above it below the prompts that never change, it leaves those prompts cached.
- A prompt with the role **User**, placed directly below **Chat History**, is sent as the end of your newest message. Switching it leaves the history cached; only the last reply and your newest message are not read. But the model then reads it as something you said, not as a rule of the preset: it may follow it less strictly, or answer it. Try it on your own prompt and keep it only if the replies stay as you want them.
- Under Prompt Post-Processing “Semi-strict” a System prompt below **Chat History** is sent the same way as a User prompt, and every prompt above the history is one block: switching any of those costs everything.
- Switching back within an hour reads what was saved before, up to the message where you switched.

## Caching diagnostics

Open **Caching diagnostics** in the pack’s **Settings**, or **Open diagnostics** in the caching notice. It works on desktop and phones without developer tools. It shows why a request was left unmarked, the reads and writes the pack expected, and the reads, writes and cost OpenRouter reported. Missing usage is unknown, not zero; a notice about little repetition does not itself mean caching lost money.

When you report that caching did not save what it should:

1. Choose **Start session** and close the window.
2. Play as usual for as long as you need: send messages, swipe, switch preset prompts, change the model or **Start Reply With**. The pack records every request and what you changed between requests, and generates nothing itself. A notice confirms the start; while a session runs, the diagnostics button in the pack’s **Settings** says so.
3. Come back to **Caching diagnostics** and choose **Stop session**.
4. Choose **Download JSON** and attach the file to an [issue](https://github.com/AmadeusTwi/sillytavern-qol-pack-releases/issues). If the download does not work on your phone, use **Copy JSON**, or select the JSON at the bottom and copy it.

A running session survives a page reload: after the reload a notice reminds you that it is still recording. Download the file before you reload a page with a stopped session, or it is gone. A long session keeps its newest requests (about 500 in an ordinary chat); the window and the file say how many older ones were dropped.

The file has no prompt text, character, chat, preset or lorebook names: sources and prompts have names local to the file, and texts are sizes and fingerprints. Model, provider and request IDs remain. Where a request stopped repeating the one before, the pack keeps the changed text as an excerpt. Excerpts go into the file only if you open the list of excerpts, read them and tick **Include in the file** for each one you want to share (or **Include all**). Excerpts can contain private text, and a file with excerpts is not anonymous.

While a session runs, it is kept in this browser’s storage, without whole prompts but with the excerpts. **Stop session**, **Clear diagnostics** and SillyTavern’s **Clean extension data** for the pack remove it from the storage. Nothing is uploaded.

A session you forget ends by itself three days after its last request, or after its stop if you stopped it and left the page open. Everything it recorded is removed, excerpts included, so there is nothing left to download. A notice says so the next time you open SillyTavern, or right away if the page is open, and **Caching diagnostics** shows when the last request was until you start a new session. Each request starts the three days again, so a session you play in every day, or on Friday evening and again on Monday morning, keeps running.

## Cache long chats

Tick **Cache long chats** under **Prompt caching** for chats that no longer fit their context size. SillyTavern leaves out the oldest messages of such a chat one or two at a time, so the history starts at a different message on every turn and only the prompts before it are read from the cache. With the box ticked, the pack leaves out a larger chunk of the oldest messages at once, and the following turns start the history at the same message until the next chunk is due, so the whole history between two chunks is read from the cache. In a chat that is already too long, the first chunk is left out on the next request. It is off by default.

The model reads less of the oldest history in exchange. Right after a chunk it reads about 70% of the history SillyTavern would send, never less than half; turn by turn that grows back to all of it before the next chunk, about 85% on average (simulated at context sizes of 32k and more). At a 50k context such a chat costs about a fifth of what it costs without caching, where prompt caching alone saves little (simulated). Measured in a real chat at a 32k context on Claude Haiku 5.5: a full cycle cost about 12% of what the same turns cost without caching, and the model read 70% of the history right after a chunk and 84% on average.

Leave it off when old details matter more than the price, or when the chat is cheap anyway, at a small context size or on a cheap model. The same list opens under the checkbox as **When to leave it off**.

With **Summarize**, set its **Prompt builder** to **Raw, blocking** or **Raw, non-blocking**: they summarize the chat itself, so every message is summarized whatever the pack leaves out. **Classic, blocking** summarizes the prompt as it is sent, so a message left out in a chunk before the next summary is never summarized. With it, keep **Update every** at about half the messages that fit the context or fewer, and do not use the automatic interval, which counts all of them.

Nothing in the chat is hidden, deleted or changed: the messages left out are only not sent, as SillyTavern already does with messages that do not fit. The dashed line in the chat marks the first message the model reads. Untick the box, and the next request is again the one SillyTavern builds.

With it on, a larger context size is affordable: a long chat at a 32k context costs about what the same chat costs at 8k without caching, and the model reads about five times as much of its history (simulated). A very small context size saves less: such a chat is cheap already, and a chunk has to take up to half of the history to last ten replies.

With **Example Messages Behavior** on **Gradual push-out** (SillyTavern's default), the character's example dialogue is left out once the chat no longer fits: otherwise it slips in and out of the prompt and costs the cached history. **Always include examples** and **Never include examples** are kept as set.

It leaves out nothing where it cannot save, and SillyTavern trims the chat as usual: while prompt caching is not active, with Vector Storage for chats on, where the prompt changes before the chat history from turn to turn (dice or a random macro there, a group chat with the default preset), and while the chat still fits. The line under the checkbox says whether it is active in this chat, and why not when it is not.

The chunk size is chosen for you: 30% of the history, more at a small context size so that a chunk lasts ten replies, and never more than half. To set it yourself, enter a share from 10 to 50 in **Long chats: chunk size, % of history** under **Advanced** in the Settings. A larger chunk saves more and leaves the model less history; a smaller one the reverse. Leave the field empty for the automatic size.
