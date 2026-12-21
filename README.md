# SillyTavern QoL Pack

English · [Русский](README.ru.md)

Small quality-of-life improvements for SillyTavern.

[**Download the latest release**](https://github.com/AmadeusTwi/sillytavern-qol-pack-releases/releases/latest)

## Features

- **OpenRouter key budget:** See your saved key’s remaining budget, reset time and what you spent today, and get a notice when the limit changes or runs low. Open the widget using the key beside **API Connections**.
- **Model and reply cost:** Identify the model family beside each OpenRouter reply. Tap the icons to reveal the model’s full name, what the reply cost, which provider served it and what caching saved.
- **Quick model picker:** Switch the OpenRouter model in two taps from the button beside Send: your starred models first, then the recent ones, then a search over every model. See [Quick model picker](#quick-model-picker).
- **Swipe with another model:** When you swipe or regenerate the last reply, tap another model to write it instead, or to write one more swipe with it; your selected model stays as it is. See [Swipe with another model](#swipe-with-another-model).
- **Continue and prefill on Claude 4.6+ and Gemini 3.6+:** Continue, impersonate, extensions’ background requests, **Start Reply With** and prefill presets work on Claude 4.6 and later and on Gemini 3.6 and later through OpenRouter, which otherwise refuses them. On by default; see [Continue and prefill on Claude 4.6+ and Gemini 3.6+](#continue-and-prefill-on-claude-46-and-gemini-36).
- **Reasoning Effort through OpenRouter:** With **Reasoning Effort** on **Minimum** and **Request model reasoning** off, a model that cannot stop reasoning through OpenRouter (GPT-5, Gemini, GLM 5.3 and others) answers with the least reasoning it allows instead of failing with “Reasoning is mandatory for this endpoint and cannot be disabled”. Claude 5 models (Fable, Opus 5 and 5.5, Sonnet 5 and 5.5, and Haiku 5.5 from SillyTavern 1.20) get the **Reasoning Effort** you selected, which SillyTavern leaves out for them, so on **Minimum** Sonnet 5.5 and Fable reason least and cost less. Every other request goes out exactly as SillyTavern built it.
- **Prompt caching:** Pay about a tenth of the normal price for the part of each prompt that repeats, with Claude, Qwen and OpenAI GPT-5.6 and later models through OpenRouter. Off by default; see [Prompt caching](#prompt-caching). The key widget’s Details show what caching saved in a **Saved by caching** row.

Preferences: **Extensions → SillyTavern QoL Pack → Settings**.

## Install

Run the installer on the device hosting SillyTavern. Requires SillyTavern 1.19+ and Node.js 20.12+.

1. Download **SillyTavern-QoL-Pack-&lt;version&gt;.zip** and extract it anywhere, such as Downloads.
2. Run `Install-Windows.cmd`, `Install-macOS.command`, or `Install-Linux.sh` for your system.
3. Choose **English** or **Русский**, select your SillyTavern folder, and confirm.
4. Restart SillyTavern and reload the browser page.

What the installer and the pack change on your machine: [What the pack reads, sends and changes](#what-the-pack-reads-sends-and-changes).

Select OpenRouter and an active saved key to show the budget icon. The interface follows SillyTavern’s language, with English as the fallback.

### Android / Termux

Stop SillyTavern with **Ctrl+C**. Paste these commands into Termux from any folder to install the latest release:

```bash
pkg install curl unzip &&
zip_url="$(curl -fsSL https://api.github.com/repos/AmadeusTwi/sillytavern-qol-pack-releases/releases/latest | grep -o 'https://[^"]*\.zip"' | head -1 | tr -d '"')" &&
curl -fL "$zip_url" -o "$HOME/qol-pack.zip" &&
unzip -o "$HOME/qol-pack.zip" -d "$HOME/qol-pack-installer" &&
node "$HOME/qol-pack-installer/SillyTavern-QoL-Pack/resources/bin/install.mjs"
```

Follow the wizard, entering your SillyTavern path if needed, usually `~/SillyTavern`. Start SillyTavern again and reload the page.

After installation, you can delete `~/qol-pack.zip` and `~/qol-pack-installer`.

### Checking the download

Each release has a `SillyTavern-QoL-Pack-<version>.zip.sha256` file beside the ZIP, holding the ZIP's SHA-256. To check a download, save that file into the folder with the ZIP and run there, with the version in place of `<version>`:

```bash
# macOS
shasum -a 256 -c SillyTavern-QoL-Pack-<version>.zip.sha256
# Linux
sha256sum -c SillyTavern-QoL-Pack-<version>.zip.sha256
# Windows
certutil -hashfile SillyTavern-QoL-Pack-<version>.zip SHA256
```

macOS and Linux answer `OK`. Windows prints the ZIP's SHA-256, which must equal the first word in the `.sha256` file; that file opens in Notepad. The check looks for the ZIP under its release name: the Termux commands above save it as `qol-pack.zip`, so rename it to the release's name first.

The installer also compares its own files with the list that comes in the ZIP before it changes anything, and the updater does the same with every release it downloads. Both lists come from the same release as the ZIP, so these checks find a damaged or incomplete download.

## Updates

Open **Extensions → SillyTavern QoL Pack** or **About & updates** in the key widget to install updates or roll back. Restart SillyTavern and reload the page after installation. Installing updates and rolling back require a SillyTavern administrator.

**What’s new** shows only the releases you missed. **Changelog** opens the complete release history.

## Quick model picker

With OpenRouter under Chat Completion, a button with the current model’s logo sits left of Send, with a short name on wider screens. Tap it to open the list: the current model on top, then your **Starred** models, the **Recent** ones (the last five that wrote a reply in your chats) and **All models** by vendor, with each model’s context size and price. Type in the search field to find any model, and tap a row to switch to it. On a phone the list opens as a sheet from the bottom; drag it down or tap outside it to close it.

Tap the star beside a model to keep it under **Starred**. Stars and recent models follow your SillyTavern user to every device. A starred model that OpenRouter no longer lists stays greyed out until you remove its star.

The picker sets the same model as the dropdown in **API Connections**, so connection profiles and presets work as before, and the button always shows the model SillyTavern uses. To hide the button, clear **Quick model picker beside Send** in **Extensions → SillyTavern QoL Pack → Settings**.

When you switch to a model with a smaller context, SillyTavern lowers the context size to that model’s limit and never raises it back. It does the same to the temperature: a switch to a Claude model lowers it to 1.0, and it stays 1.0 on the next model. The pack remembers the context size and the temperature you set and restores them after any model switch, from the picker, the dropdown, `/model` or a connection profile, as far as the current model allows. A value you set by hand, or a preset sets, becomes the one it restores. This is always on and has no setting.

Your **Model Providers** selection, including its priority order, and **Allow fallback providers** choice in **API Connections** are remembered separately for each OpenRouter model. Switch through either list, `/model` or a connection profile, and that model’s choices return. A model you have not configured leaves the provider choice to OpenRouter; clearing the selection is remembered too. Your current selection is kept when the feature first loads. A connection-bound preset restores its saved provider choices, including an empty list, and replaces the remembered choice for its model. Most saved presets contain these choices even if you never changed them. A connection profile that loads such a preset restores that snapshot; without it, profiles share the model’s latest choice. From SillyTavern 1.20 a connection profile also saves its **Model Providers** selection: loading it makes that selection the model’s choice, which returns after later switches, and keeps the model’s **Allow fallback providers**.

## Swipe with another model

With OpenRouter under Chat Completion, a swipe or a Regenerate of the last reply shows a strip at the top of the new reply, with your starred models and then the recent ones. While the reply is written it reads “Sonnet 5.5 is writing… **Instead:** …”: tap a model to stop it and write the same swipe with that model. Once it has finished, **Again with:** makes one more swipe with the model you tap and keeps the finished one. Models that don’t fit on one line are under “+N”. The strip goes away as soon as you leave that swipe or send a message, and a new reply doesn’t get one.

Your selected model, the dropdown in **API Connections** and your settings don’t change: only that one swipe is written by the other model. Its model badge, reply cost and spending name that model, and it joins your recent models. Continue on such a swipe goes to the model that wrote it, unless you have selected another model since. If the other model has a smaller context, that swipe gets only as much context as the model allows. With **Prompt caching**, a swipe with another model only reads what that model already saved in the chat; once the model has written in the chat within the hour, it also writes, so the next swipe with it reads.

A swipe with another model and its Continue use that model’s remembered providers for the request. Your selected model’s provider controls stay as they are.

To hide the strip, clear **Swipe with another model while swiping** in **Extensions → SillyTavern QoL Pack → Settings**.

## Continue and prefill on Claude 4.6+ and Gemini 3.6+

Through OpenRouter, Claude 4.6 and later models refuse a request that ends on the reply itself; Opus 4.6, Sonnet 4.6 and Opus 4.7 also refuse one that ends on the reply followed by a system message. Gemini 3.6 and later and Gemini 3.5 Flash Lite refuse both. SillyTavern sends such a request for Continue with **Continue prefill** ticked, for every reply while **Start Reply With** holds text, with a preset whose last prompt is an assistant prompt, for a send with an empty input box after a reply, and on those three Claude models and on Gemini for Continue, impersonate and an extension’s background request (a summary, for example) under Prompt Post-Processing None or Merge. Without the pack each of them fails with “Provider returned error” (a background request with “Bad Request”), and a failed regenerate also takes the reply off the screen.

The pack sends such a request in a form the model accepts. It adds SillyTavern’s Continue instruction after the reply as your message, and on the three Claude models and on Gemini it sends the system messages after the last reply as your messages. A Continue then goes on from where the reply stopped, as it does with **Continue prefill** cleared. A prefill no longer steers the reply: the model starts the reply itself. So the chat shows the reply as the model wrote it: the text of **Start Reply With** is not put in front of it, whether **Show reply prefix in chat** is ticked or not, and it is not saved with the reply, so a later Continue does not send it either. Your text stays in the field and goes out as before to models that take a prefill. With **Show reply prefix in chat** cleared, SillyTavern hides words at the start of a reply that match your text, so if the model itself begins with them (Gemini 3.6 does at times), the reply shows without them. Prompt caching reads such a request as it reads any other Continue. Every other request, and every request to other models, goes out exactly as SillyTavern built it. That includes Gemini 3.5 Flash, 3.1 and 2.5, which accept a prefill and continue it.

An OpenRouter alias such as `~anthropic/claude-sonnet-latest` counts as the model OpenRouter’s model list says it points to (Sonnet 5.5 for that one), so its requests are fixed as that model’s are. On `~anthropic/claude-haiku-latest` and the Gemini `-latest` aliases OpenRouter used to accept such a request by quietly answering it with an older model that takes a prefill (Haiku 4.5, Gemini 3.5 Flash, Gemini 3.1 Pro Preview); now the request goes to the model the alias points to, at its price, and the prefill no longer steers the reply. An alias that points to any other model goes out unchanged.

It is on by default. To send SillyTavern’s request unchanged, and get the error back, clear **Continue and prefill on Claude 4.6+ and Gemini 3.6+** in **Extensions → SillyTavern QoL Pack → Settings**.

## Prompt caching

Tick **Prompt caching** in **Extensions → SillyTavern QoL Pack → Settings** to use it with Claude, Qwen and OpenAI GPT-5.6 and later models through OpenRouter. The pack marks the part of each chat request that repeats the previous request, and the model charges that part at about a tenth of the normal price for an hour after it was last used. Saving it costs more than the normal price once (twice for Claude, 1.25 times for Qwen), so the pack saves only what it expects to be read often enough, and pauses caching in a chat that costs more with it than without it.

OpenAI GPT-5.6 and later (Astra, Sol, Terra, Luna) cache on their own and charge 1.25 times the normal price for every save, with or without the pack, for half an hour. Their own caching reads only the prompts before the chat history when you use a prompt placed in the chat at a depth, such as an Author’s Note, and once a chat outgrows its context size. The pack marks the message before such a prompt, so the next message reads up to it, and **Cache long chats** keeps an outgrown chat’s history readable.

The line under the checkbox says whether caching is active, and why not when it is not. Some models cache by themselves, without markers (OpenAI before GPT-5.6, Gemini, DeepSeek and others): the line says that the model takes no cache markers, and what its own caching saved still shows beside the reply and in the **Saved by caching** row.

<a id="what-reduces-the-saving"></a><a id="a-preset-prompt-you-switch-on-and-off"></a><a id="caching-diagnostics"></a><a id="cache-long-chats"></a>The rest is in the [prompt caching guide](PROMPT_CACHING.md):

- [What reduces the saving](PROMPT_CACHING.md#what-reduces-the-saving): what in a preset, a lorebook or a chat stops a prompt from repeating and what to do about each, with [a preset prompt you switch on and off](PROMPT_CACHING.md#a-preset-prompt-you-switch-on-and-off).
- [Caching diagnostics](PROMPT_CACHING.md#caching-diagnostics): how to record a session and report that caching did not save what it should.
- [Cache long chats](PROMPT_CACHING.md#cache-long-chats): caching for a chat that no longer fits its context size.

## What the pack reads, sends and changes

The pack is a browser extension and a server plugin. A server plugin runs inside SillyTavern's server and can reach whatever SillyTavern can, your saved keys included. That holds for every server plugin, so this is what this one does.

- Your OpenRouter key: the server plugin reads the key you saved in SillyTavern and sends it to `openrouter.ai` alone, to read the key's limit and usage and to ask what a stopped reply cost. SillyTavern's own credits check reads the key the same way. The key never goes to the browser, into a file of the pack's or into the server's console, and the pack does not need `allowKeysExposure`.
- What leaves your machine: requests to OpenRouter, as above, and to GitHub, for the update check (at most once in six hours unless you press **Check for updates**) and for a release you choose to install. Nothing else: no statistics, no error reports, nothing to the author. The browser extension talks to your own SillyTavern only.
- Your chats: the extension reads the requests SillyTavern sends to OpenRouter and the usage that comes back, to show what a reply cost. It changes a request where a feature says so: [prompt caching](#prompt-caching) marks it once you switch that on, the Continue and Reasoning Effort fixes change one the model would refuse, and a request to a Claude 5 model gets back the Reasoning Effort SillyTavern leaves out. It keeps no chat text, with one exception you start yourself: a diagnostic session keeps short excerpts in your browser ([Caching diagnostics](PROMPT_CACHING.md#caching-diagnostics)). A chat gets its reply costs and, for caching, fingerprints of its messages.
- What it keeps on the server: in your SillyTavern user's data folder, under `openrouter-key-budget`, one entry per request (time, model, provider, cost, token counts) and the figures of the last key check. The folder is named by a value made from the key that neither holds it nor confirms a guess; the random secret behind it is saved in SillyTavern's `secrets.json` as `qol_pack_key_identity`. [Removing the pack](#removing-the-pack) deletes all of this for your SillyTavern user.
- What the installer changes: it copies two folders, `plugins/openrouter-key-budget` and `public/scripts/extensions/third-party/openrouter-key-budget`, and sets `enableServerPlugins: true` in `config.yaml` (and `extensions.enabled`, if it was off). That setting lets SillyTavern load any plugin in `plugins/`, not this one alone. The config and the replaced folders are copied to `backups/openrouter-key-budget` first and stay there until you delete them. The installer reads no key.
- SillyTavern's internals: SillyTavern gives plugins and extensions no interface for much of this, so the pack uses internal parts of it, such as its secrets functions, its model list and its prompt manager. A SillyTavern update can therefore break a feature until the pack follows. If it changes how the key is read, the key widget says that the pack does not support that SillyTavern version yet, and **About & updates** still installs the release that does.
- Facts about models: OpenRouter's model list is read as it is, but it leaves out two things the pack needs for each Claude model, its smallest cacheable prompt and where OpenRouter puts a system message. Those are written into the pack. A model newer than your version works; prompt caching is more careful with it until a release names it.
- The source: the source repository is private. What you install is not hidden: the extension and the server plugin are plain, unminified JavaScript in the ZIP's `resources` folder (`index.js`, `server/*.mjs`). [Checking the download](#checking-the-download) has the checksums.

## Removing the pack

1. Open **Extensions → Manage extensions**, click the trash can on the **SillyTavern QoL Pack** row and tick **Also clean up extension data**.
2. Delete the `plugins/openrouter-key-budget` folder inside your SillyTavern folder.
3. Restart SillyTavern.

## Troubleshooting

### “Install extension” fails

Use the ZIP installer for this pack. **Install extension** clones browser extensions from Git repositories and cannot install the server component.

A release-page URL produces `not valid: is this a git repository?`. Follow the installation steps above instead.

### Updating from v0.4.0

Run the latest installer once, then use the widget for future updates.

## Repository

This repository hosts downloads and user documentation. The source repository is currently private.
