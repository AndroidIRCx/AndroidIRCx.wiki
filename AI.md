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

**Settings > AI > Assistant**

The row is disabled until a provider is ready, and says what is missing.

Ask it things about your own IRC session:

- "Which channels am I in?"
- "What did I miss in #dev?"
- "Did anyone mention the release?"

It can look things up on its own — channels, users, history. Anything that *changes* something — sending a message, joining, leaving — stops and asks you first, showing exactly what it wants to do. You tap **Do it** or **No**.

That split is not decoration. An AI that posts to a channel on its own gets you banned on most IRC networks, and it cannot be undone.

Long-press any message to copy it. If a turn fails — the provider was unreachable, the key was rejected — **Try again** resends the same question rather than making you type it a second time.

### Several conversations

One for drafting a script, one catching up on a channel, one for something else — each keeps its own thread. Tap the title at the top for the list, **New** to start one, **Delete** to remove one.

Conversations are kept on this phone, so closing the screen does not lose the thread, and neither does closing the app. They are **not** deleted when you switch AI off: nothing about them ever left the device, and losing them by accident would be worse than keeping them. **Delete all conversations** in the list removes them when you want that.

The twenty most recent are kept; older ones fall off.

### What it remembers

Tell it something worth knowing next time — what you work on, that you prefer short answers, who runs which channel — and it keeps that as a short note for later conversations.

It is built the way this matters: **discrete entries you can read and delete**, not an opaque profile assembled behind your back. **Settings > AI > What the assistant remembers** lists every one, with the category it was filed under, a **Forget** on each and a **Forget everything** at the bottom. A switch turns the whole thing off.

Two things to be clear about:

- Remembered notes are **sent to your provider with the conversation**, like everything else in it. Anything you would not send should not be remembered.
- Only the most recent fit into one request, so a very long list is trimmed rather than growing the prompt without limit. A hundred notes are kept in total.

If something it remembers is wrong, say so — it will drop that note rather than working around it.

### Writing scripts through the assistant

The assistant can list your scripts, read one, check that code compiles, and save it. Saving asks you first, and a script it saves is **always left disabled** — enabling one is what starts it running against live channel traffic, and that stays your decision.

It will not overwrite a built-in script, and it refuses to save code that does not compile.

### Reading documentation

Ask how something in the app works and the assistant can look it up rather than guessing.

This project's own documentation — `github.com` and `raw.githubusercontent.com` — is readable from the start. Any other site stops the turn and asks, with three answers:

| | |
|---|---|
| **No** | Nothing is read. |
| **Allow once** | Just this page, and it asks again next time. |
| **Always allow this site** | The host is remembered. |

Remembered sites are listed under **Settings > AI > Sites the assistant may read**, each removable. The built-in ones are marked and stay.

Two limits that are not negotiable:

- **Private addresses are never reached**, allowed or not: loopback, `10.x`, `192.168.x`, `172.16–31.x`, link-local, `.local`. Otherwise a model could be talked into probing your own network — a scan you never asked for and would never see.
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
- 8000 characters maximum per prompt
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
- **The assistant does not act, only talks.** Some models do not support tool calling. Try a different model from the same provider — `api.ai.*` and script generation work either way, since they need no tools.

See [Troubleshooting](Troubleshooting) for more.
