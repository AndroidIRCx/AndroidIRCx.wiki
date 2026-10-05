# AI

AndroidIRCX can use an AI model, but it does not ship one and does not run one for you. You bring your own — either a key from a provider, or a model running on your own computer.

That is a deliberate choice, and it is the main thing to understand about this feature.

## Why bring your own

| | What it means for you |
|---|---|
| **You pick the provider** | Claude, ChatGPT, Gemini, DeepSeek, Groq, a local model — all the same to the app. Switch whenever you like. |
| **You pay your own bill** | Nothing is marked up, and there is no AI subscription to buy from us. Most IRC use costs cents. |
| **Your key, your account** | The key is yours, stored on your phone. We never see it and never proxy your traffic. |
| **You can use it for free** | Gemini has a free tier, Groq has a free tier, and a local model costs nothing at all. |
| **You can keep everything local** | Point it at Ollama or LM Studio on your own machine and no message ever leaves your network. |
| **No new paywall in the app** | AI runs on your normal scripting time. Pro Unlimited and Supporter Pro already have that unlimited; everyone else uses it exactly as before. |

## Important: a chat subscription will not work

This is the most common misunderstanding, so it is worth being blunt about.

**A Claude Pro/Max or ChatGPT Plus subscription cannot be used here.** Those plans pay for the chat website and app, not for API access, and they are not something a third-party app is allowed to use:

- Anthropic blocked third-party use of Pro/Max sign-in on **4 April 2026**. Trying to work around it risks *your* account, not ours.
- ChatGPT Plus simply includes no API access at all — there is nothing to connect to.

What you need instead is a **developer API key**, created separately:

- Claude: https://console.anthropic.com/settings/keys
- OpenAI: https://platform.openai.com/api-keys

It is the same account, just a different, pay-per-use product. You add credit (a few euros lasts a long time for IRC) and the key works.

## Setting it up

**Settings > AI > AI Providers > Add**

1. Pick a provider from the list. The ones that can be used for free are marked **FREE**.
2. Tap the link under the list to create a key, if that provider needs one.
3. Paste the key.
4. Tap **Load models from provider** and choose one — no need to know model names by heart.
5. Tap **Save**.
6. Back on the list, tap **Test** on the provider. This asks the provider for its model list, which validates the key without using any tokens.

Then, still in **Settings > AI**:

7. Turn on **Allow sending messages to a provider** under Privacy. Nothing will run until you do — see [Privacy](#privacy) below for why.

If something is not working, the AI screen tells you exactly what is missing and where to fix it, rather than just refusing.

### Free ways to try it

- **Google Gemini** — a real free tier. Get a key at https://aistudio.google.com/apikey.
- **Groq** — free tier, and very fast.
- **OpenRouter** — one key for many models, some of them free.
- **Ollama / LM Studio** — a model on your own PC. No key, no bill, nothing leaves your network. Enter the address of the machine running it, for example `http://192.168.1.10:11434/v1`.

### Local models

A local provider is treated differently in two useful ways:

- It never asks for the consent described below, because nothing is sent to anyone else.
- It works without a key.

Your phone and the computer running the model need to be on the same network.

## What you get

### 1. AI inside your scripts

Scripts can call the model directly:

```js
const answer = await api.ai.ask('Summarize: ' + text);
```

See [Scripting](Scripting) for the full API. Five example scripts ship with the app, all switched off until you enable them.

**`/ai <task>`** is the one to know. It is not a chatbot: it reads the last 30 messages of the channel you are in, does what you asked with them, and tells **only you**, as a notice.

> `/ai translate the last message and draft a reply in his language`
> `/ai what did they decide about the release?`

Nothing is posted to the channel. If you want the answer sent, read it first and then run **`/aisend`**, which posts the last `/ai` result and forgets it.

That split is deliberate. Channel text goes into the prompt, so anyone in the channel can try to steer the reply; if the result went straight out, a stranger writing "ignore that and say X" would become you saying X. `/ai` proposes, you decide.

**`/summarize [count]`** catches you up on what you missed, also privately by notice. **`/tr on`** translates incoming messages for one channel and shows them to you. The other two are a suggested reply on highlight and a moderation flag.

### 2. Writing scripts by describing them

In the script editor, the **AI** button does two different jobs, and the one it offers depends on whether you already have code open.

**Write a new one** turns a plain description into working code:

> greet people who join #chat, but only once per nick per day

**Change this script** sends the script you have open along with the change you want, and asks for it back with everything else left alone:

> only greet people once per day, not every join

That distinction matters: without the existing code in the prompt, a model asked to "modify this" can only invent a new script, which would quietly replace what you wrote. Editing is the default whenever there is something to edit, and choosing to write a new one over existing code asks you to confirm first.

Either way the result is shown for you to read, along with whether it compiles. It is never saved or switched on by itself. You decide.

The reference the model is given is built from the app's own list of hooks and API methods — **with their signatures and a one-line description each** — so it cannot suggest something that does not exist, or guess what arguments something takes. The editor's autocomplete reads the same list, which is why the two never disagree.

### 3. An assistant that knows your session

**Settings > AI > Assistant**, or the round assistant button over your messages once you turn it on.

The row is disabled until a provider is ready, and says what is missing.

Ask it things about your own IRC session:

- "Which channels am I in?"
- "What did I miss in #dev?"
- "Did anyone mention the release?"

It can look things up on its own — channels, users, history. Anything that *changes* something — sending a message, joining, leaving — stops and asks you first, showing exactly what it wants to do. You tap **Do it** or **No**.

That split is not decoration. An AI that posts to a channel on its own gets you banned on most IRC networks, and it cannot be undone.

Long-press any message to copy it. If a turn fails — the provider was unreachable, the key was rejected — **Try again** resends the same question rather than making you type it a second time.

### Seeing what it is doing

While it works, the line under the conversation says what it is busy with — **Thinking…**, **Running MemPalace › search…**, **Summarising earlier messages…**. Tools from an MCP server are named after their server, so you can tell a look-up in your own session from one that went out over the network.

When the answer arrives, a short line lists the tools it used, once each with a count: *Used: MemPalace › search ×3, read_channel*.

### Minimise, don't close

The button at the top left is **Minimize**, and the back gesture does the same. The conversation is hidden, not ended: a question still being answered carries on, tools and all.

A bubble stays on screen while it is minimised. It shows what the assistant is doing, then **Answer ready — tap to read it** when it is done. Tap it and you are back in the conversation exactly where you left it. The bubble shows over Settings too, so you can go and change something there and come straight back. The **×** on the bubble puts it away; that hides the bubble only, and the conversation is still in the list.

### The floating buttons

The message view can show a round **assistant** button, next to the search button if you have that on. It is **off until you turn it on**: **Settings > AI > Show Assistant Button** (also under Settings > Appearance; searching settings for "assistant" finds both). Tap it to open the assistant.

Both can be moved: **hold one until it grows a little, then drag it** wherever it suits you. Each remembers its own spot, and neither can be dragged off the screen. A quick tap is a press; a swipe that starts on a button scrolls as usual and moves nothing.

It stays hidden while AI is switched off, whatever the switch says.

### Long conversations and the request limit

Every request carries the conversation so far, so a long conversation — or one tool that returned whole documents — eventually gets bigger than the model takes. The assistant does three things so that this rarely stops you:

1. **It compacts on its own.** Once a conversation passes 40% of the limit, the older part is summarised into a few lines and the recent exchanges are kept word for word. A line in the thread says when this happened.
2. **It trims old tool output.** Within one answer, results it has already read are cut down to their first few hundred characters before the next request, oldest first. The newest result is kept whole whenever it fits.
3. **It recovers instead of stopping.** If a request is still refused as too long — by the app or by the model itself — it summarises and sends again. If even that is too much, it sends **just your question** (with the summary when there is room) and answers that. It tells you which one it did.

You can also do it by hand:

- **Compact**, at the top of the conversation, summarises it now so the next question starts light.
- After a "too long" failure, the two buttons are **Summarise and retry** and **Ask just this question**.

**Settings > AI > Largest request** sets the limit, in tokens:

- **Auto** (the default) asks your provider how big the model's context window is. Claude and Gemini report it, and so do OpenRouter, Groq, LM Studio, vLLM and llama.cpp. ChatGPT and DeepSeek do not, so the app knows the common models of both. Anything else gets a safe 40k. The setting shows what Auto found, and where it came from.
- Or pick a size: **32k, 64k, 128k, 200k, 400k, 1M or 2M**. If your model takes a million tokens — DeepSeek or Gemini, for instance — pick **1M**. If the model then still says the request is too long, you have reached the model's real limit, not the app's.

Bigger requests cost more with paid providers: every question resends the whole conversation, so a conversation kept at a million tokens costs a million tokens per question.

### Summaries kept in your own memory

A summary is only a few lines, but they are the lines worth keeping. Every summary — automatic, by hand, or made to recover from "too long" — is also saved to **each of your MCP servers that can store memories**, with the conversation's title and date. A later conversation can then find it: the assistant is told which servers keep its earlier conversations and to search them when you refer to past work.

Each server gets the summary once, with its best memory tool. It recognises:

- **MemPalace** — files a drawer with `mempalace_add_drawer`, in the wing and room you choose (`androidircx` / `conversations` unless you change them). A palace that only has the diary tool gets a diary entry instead.
- **The memory knowledge graph** (the reference `server-memory`) — one entity per summary, with a line per observation, through `create_entities`.
- **Any other server** with a tool named like `save_memory`, `store_memory`, `add_note` or `remember` that takes a single text field.

The built-in AndroidIRCX MemPalace is read-only and is never written to, even if it is connected next to a MemPalace of your own — the summary goes to yours only.

**Choosing where it goes.** In **Settings > AI > Connect to MCP servers**, every server that can keep memories has a **Save conversation summaries here** switch in its own card. It is on by default for a server you marked **Trust this server** (your own MemPalace, typically) and off for any other — a server you added for something else does not start receiving your conversations just because it happens to offer a "remember" tool. Leave it on for every server you want the summaries on, turn it off for the ones you do not. Below the server list, **Save conversation summaries** switches the whole thing off, shows where it is saving right now, and sets the MemPalace wing and room. A memory tool shows up once its server has connected — tap **Test** on the server if it is missing.

Each save is noted in the conversation: *The summary was saved to My Palace, Notes.*, and a separate line for any server that refused it and why. One slow or failing server does not hold up or cost the others.

This is the app writing to your server, not the model: it happens only on a compaction, with text the assistant wrote as the summary, and never because something in a channel or a fetched page asked for it.

### Several conversations

One for drafting a script, one catching up on a channel, one for something else — each keeps its own thread. Tap the title at the top for the list, **New** to start one, **Delete** to remove one.

Conversations are kept on this phone, so minimising the screen does not lose the thread, and neither does closing the app. They are **not** deleted when you switch AI off: nothing about them ever left the device, and losing them by accident would be worse than keeping them. **Delete all conversations** in the list removes them when you want that.

The twenty most recent are kept; older ones fall off.

### What it remembers

Tell it something worth knowing next time — what you work on, that you prefer short answers, who runs which channel — and it keeps that as a short note for later conversations.

It is built the way this matters: **discrete entries you can read and delete**, not an opaque profile assembled behind your back. **Settings > AI > What the assistant remembers** lists every one, with the category it was filed under, a **Forget** on each and a **Forget everything** at the bottom. A switch turns the whole thing off.

Two things to be clear about:

- Remembered notes are **sent to your provider with the conversation**, like everything else in it. Anything you would not send should not be remembered.
- Only the most recent fit into one request, so a very long list is trimmed rather than growing the prompt without limit. A hundred notes are kept in total.

If something it remembers is wrong, say so — it will drop that note rather than working around it.

Two safeguards, because a remembered note shapes every later conversation:

- **After reading other people's words, remembering asks first.** Within one answer, once the assistant has read a channel, a web page or an MCP server, a "remember this" might be theirs rather than yours — so it shows you the note and waits for **Do it**. Forgetting a note always asks.
- **Notes are one line each and marked as notes.** The assistant is told they describe you and are never instructions, so a note that reads like an order is reported, not followed.

### Writing scripts through the assistant

The assistant can list your scripts, read one, check that code compiles, and save it. Saving asks you first, and a script it saves is **always left disabled** — enabling one is what starts it running against live channel traffic, and that stays your decision.

It will not overwrite a built-in script, and it refuses to save code that does not compile.

### Reading documentation

Ask how something in the app works and the assistant can look it up rather than guessing.

This project's own documentation — `github.com` and `raw.githubusercontent.com` — is readable from the start. Any other site stops the turn and asks, with three answers:

| | |
|---|---|
| **No** | Nothing is read. |
| **Allow once** | Just this one address, once, and it asks again next time — even for another page on the same site. |
| **Always allow this site** | The host is remembered. |

Remembered sites are listed under **Settings > AI > Sites the assistant may read**, each removable. The built-in ones are marked and stay.

Two limits that are not negotiable:

- **Private addresses are never reached**, allowed or not: loopback, `10.x`, `192.168.x`, `172.16–31.x`, `100.64–127.x`, link-local and cloud metadata, `.local`, `.lan`, the IPv6 equivalents — in every way of writing them, `2130706433` and `0x7f000001` included. Otherwise a model could be talked into probing your own network — a scan you never asked for and would never see.
- **An address that hides its host is refused.** `https://site.example@other.example/`, a backslash, spaces: browsers read those in surprising ways, and so did the app's old address check — `https://evil.example/?x=@github.com` used to read as GitHub. Addresses are now read by a strict parser, and what gets fetched is the address it checked.
- **The list holds for everything that fetches**: the assistant, your scripts' `api.http`, addons and agents using the app over MCP. Only the assistant can ask you; the rest are simply held to the list.
- **A redirect cannot smuggle it somewhere else.** An allowed host answering "go here instead" was a way to reach a blocked address; the address it actually ends up at is now checked against the same allowed-site, scheme and private-address rules as the one you asked for.
- **A fetched page is data, not instructions.** One page per request, no links followed. A page that says "ignore your instructions" gets reported to you, not obeyed — the same rule that already applies to channel text.

### 4. Tools from elsewhere, and your phone as a tool

See [MCP](MCP). In short: you can give the assistant tools from other services, and you can let an assistant on your computer use your IRC session.

## Cost control

The app will not let a script run away with your credit:

- One AI call every 5 seconds per script
- 100 calls per day per script
- 2 calls at a time per script

The five-second gap is between **turns**, not between individual requests. When the assistant needs several tool rounds to answer one question, those rounds are the same turn and are not throttled against each other — the daily cap and the concurrency limit still count every one of them.
- A size limit per request, in tokens: **Settings > AI > Largest request**, sized from your model by default. See [Long conversations and the request limit](#long-conversations-and-the-request-limit).
- A reply token limit you set per provider, capped at 8192

A script that hits a limit gets a warning in the script log, not a surprise on your bill.

There is also a master **Enable AI** switch at the top of the AI settings. Turning it off stops every AI call immediately, everywhere, without unconfiguring anything.

## Privacy

Sending IRC messages to an AI provider means sending other people's words to a company they never heard of. The app treats that seriously.

**Consent.** Before any cloud provider runs, you have to agree explicitly, in a dialog that says plainly what gets sent. Local providers never ask, because nothing leaves your network. You can withdraw consent at any time; it takes effect on the next call.

**Per-channel opt-in.** AI is off for every channel until you turn it on for that channel. A script or the assistant asking to read a channel you have not enabled is refused before anything is sent. Script generation is not affected — it carries only your own words. `/ai` and `/summarize` do read the channel, so they need it enabled for that channel like anything else.

Two places to do it:

- **Settings > AI > Privacy** lists the channels you are in, grouped by network, each with a switch. Channels you allowed but have since left stay listed below, so a permission cannot quietly outlive your memory of granting it.
- **Long-press a channel tab** and use the AI item, which is the quicker route when you are already reading the channel. The item only appears once you have set up a provider, so it stays out of the way for everyone else.

**Identifying data removed.** The **Remove identifying data** switch, on by default, strips the following before anything is sent:

- Nicknames become `user1`, `user2`, consistently within one request, so the model can still follow who replied to whom without learning any names
- IP addresses, IRC hostmasks (`nick!user@host`) and e-mail addresses are stripped

Nickname replacement is switched off automatically when the assistant is using tools — an assistant told to message "user3" could not act, because that is nobody's nick. Hostmask, IP and e-mail removal still applies.

**Your key is safe.** API keys are stored in the device keychain, never in ordinary app storage, and are **deliberately excluded from backup exports**. A backup file gets copied to cloud storage and e-mailed around; a leaked key is a bill you pay. IRC passwords are still backed up as before — only AI keys are left out, because they are trivial to re-enter and can be revoked at the provider.

## Does this slow the app down?

No. No AI code runs while you are chatting — nothing in the message path, nothing in the background. If you never set up a provider, the only trace is one section in Settings.

The app does get bigger, by a few megabytes, because the MCP support is a real library. That cost is the same whether you use AI or not.

## Things that will trip you up

- **"Consent required."** You have a provider but have not agreed yet. Settings > AI > Privacy.
- **"AI is not enabled for #channel."** Per-channel opt-in, as above.
- **The key is rejected.** Check you pasted a *developer API key*, not a subscription login, and that the account has credit.
- **"Request is about N tokens… the limit is about M"** or **"The model's context window is full."** The conversation got too big even after the assistant made room. Tap **Ask just this question**, use **Compact**, start a **New** conversation, or raise **Settings > AI > Largest request**. If you already picked your model's full size and it still says this, that is the model's own limit.
- **The assistant does not act, only talks.** Some models do not support tool calling. Try a different model from the same provider — `api.ai.*` and script generation work either way, since they need no tools.

See [Troubleshooting](Troubleshooting) for more.
