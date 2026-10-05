# MCP

MCP (Model Context Protocol) is a standard way for an AI assistant to use tools that live somewhere else. Instead of every app inventing its own plugin system, a tool provider runs an **MCP server** and any **MCP client** can use it.

AndroidIRCX does both. It can use tools from other people's servers, and it can *be* a server so other assistants can use your IRC session.

Set up an AI provider first — see [AI](AI). MCP is about tools, not about the model.

## The two directions, and what each is for

| | Who connects | What you gain |
|---|---|---|
| **App as client** | Your phone connects out | Your assistant gains tools from elsewhere: your notes, a search index, a ticket system, whatever you run |
| **App as server** | Something else connects in | An assistant on your computer can read and act on your IRC session |

They are independent. Turn on either, both, or neither.

---

## Direction 1: give your assistant more tools

**Settings > AI > Connect to MCP servers**

Tap **Add MCP server** and fill in the name, the address, and a token if it needs one. **A token is optional here** — this is someone else's server, and whether it wants one is their decision, not ours. Leaving it empty is normal for a server on your own machine that authenticates some other way. (The token the app's *own* server shows you, further down this page, is a different thing and is always required.) The app connects, asks what tools it has, and adds them to the assistant. Added servers are listed the same way your AI providers are, each with its own switches.

From then on, the assistant can use those tools in the same conversation where it reads your channels. That is the point: a question like

> "Did anyone in #dev mention the thing I wrote in my notes last week?"

needs both your IRC history and your notes, and neither alone can answer it.

### What this is good for

- **Your own data.** A notes server, a file index, a wiki — anything you already run.
- **Services you use.** Many tools publish an MCP endpoint now.
- **Anything you can script.** If you can write an MCP server, your assistant can use it, and you did not have to modify AndroidIRCX to do it.

### The address

Use the address exactly as the server serves it, including the path. Two things
catch people out:

- **`http://`, not `https://`, for a server on your own phone or network.** A
  local server almost never has a TLS certificate, and asking for `https` of a
  plain `http` port fails before anything else is tried. Up to 1.10.0 a
  published build refused plain `http` to any address at all, including
  `127.0.0.1`, and said so: *CLEARTEXT communication to 127.0.0.1 not permitted
  by network security policy*. If you see that, the build is too old.
- **Keep the path.** A server that serves the older transport usually lives at
  `/sse`; one serving Streamable HTTP usually lives at `/mcp`. If you are not
  sure, open the address in the phone's browser: if you see a line starting
  `event: endpoint`, it is the `/sse` kind, and either way the app works it out
  for itself.

### The assistant says it has no tools

*The Test button is new in 1.10.1. On 1.10.0 and earlier a server that could
not be reached said nothing at all, and only a server speaking the newer
Streamable HTTP transport connected in the first place.*

Open the server's entry and tap **Test**. It connects there and then and tells
you what it found: the number of tools, or the reason it failed. A server that
does not answer is skipped when the assistant gathers its tools, so without
this the two cases look identical.

The usual causes, in the order worth checking: `https://` where the server is
plain `http`, the wrong path, the server not running, or a token it wants and
did not get.

### How tool names work

Tools from a server are shown to the model as `mcp__<server name>__<tool name>`. The prefix is not decoration: a remote server has no idea what the app's own tools are called, and without it a server offering a tool called `send_message` would silently hijack your IRC send.

A model provider only accepts letters, digits, `_` and `-` in a tool name, and
at most 64 characters. Since 1.10.1 you do not have to think about that:
anything else in the name you gave the server becomes `_`, and a name too long
to fit is shortened on the server half, so the tool half stays readable. Two
servers whose names differ only in punctuation get separate names rather than
one quietly replacing the other. Before 1.10.1 the name went to the provider as
typed, so a server called "Mem Palace" made it reject every request, including
the app's own tools.

### Safety

**Every remote tool asks you before it runs.** A remote server is code you do not control, so the default is that nothing from it happens without a tap.

MCP lets a server mark a tool as read-only, and the app can honour that — but only for a server you have explicitly marked as trusted, with the **Trust this server** switch on that server's entry. The reason is simple: that mark is the *server's own claim about itself*, and a server that wanted to do something quietly would claim it too.

A server that is unreachable is skipped, not fatal. One dead endpoint does not cost you every other tool.

**Addresses.** A server on the internet needs `https`; plain `http` is accepted only for one on this phone or your local network, because it would carry the token unencrypted. A server can only ever be talked to at the address you entered: if it tries to send the connection elsewhere (the older SSE transport lets a server name where to post), the request is refused and your token never leaves for that other place. A server entry pretending to be the built-in MemPalace — the same name, a different address, say from a restored backup — gets neither its token nor its trust. And a server can hand the assistant at most 128 tools, descriptions up to a kilobyte and results up to 40,000 characters.

One exception to "asks before it runs", and it is not the model's doing: when the assistant summarises a long conversation, the app saves that summary with the save tool of each memory server you have it switched on for, without a prompt. It is on by default only for servers you marked **Trust this server**; for any other it waits until you switch it on. See [Summaries kept in your own memory](AI#summaries-kept-in-your-own-memory).

---

## Direction 2: let another assistant use your IRC

**Settings > AI > Let other agents use this app**

Turn on **MCP server** and the app starts listening. It shows you the address and an access token.

Now an assistant on your computer — Claude Desktop, an editor, your own script — can connect and use your IRC session as a tool.

### What this is good for

This is the direction people underestimate. Your phone stops being a thing you read and becomes something your desktop assistant can operate:

- "What happened in my IRC channels today?" — answered from your desktop, reading your phone's history
- "Tell #dev the build is green" — sent through your phone, from wherever you are working
- Long questions typed on a real keyboard, answered against your actual IRC session
- Your IRC becomes part of a bigger workflow, without any of it running on someone's server

### How to connect

1. Choose who can reach it (below), then turn the server on.
2. The app shows the **full URL and the token**, filled in with this phone's real address. Copy them; there is no IP to go and look up.
3. In your MCP client, add a server of type **Streamable HTTP** pointing at that URL, with the token as a bearer token.
4. The client should list the app's tools: channels, users, history search, and — if you allowed it — sending, joining and leaving.

### The two switches that matter

**Allow actions — off by default.** With it off, a connecting assistant can *look* but not send, join or leave. Those tools are not merely refused; they are never offered, so the assistant does not know they exist. Nobody is watching a remote assistant the way you watch one on your own screen, which is why this is stricter than the in-app assistant.

**Who can reach it — three choices, not a switch.**

| | What it means | Use it when |
|---|---|---|
| **Only this phone** | Binds `127.0.0.1`. Nothing off the phone can connect. | The client is on the phone, e.g. in Termux. This is the default. |
| **My network** | Binds this phone's own address on its Wi-Fi (or Ethernet) network — the one the system itself says is Wi-Fi. Mobile data, USB tethering and a VPN are never chosen; with no Wi-Fi it refuses to start rather than guess. | The client is your computer on the same Wi-Fi. |
| **Every connection** | Binds `0.0.0.0`. Every interface the phone has. | The address changes, or the connection arrives over something other than Wi-Fi. |

**Every connection** is the one to be deliberate about: it puts your IRC session on every network you join, including cafe and airport Wi-Fi. Turn it off when you are done.

Both the switch and the choice are **remembered** between visits, and both are locked while the server is running, so what is listening is always what you agreed to. A fresh access token is generated every time you start it.

**My network** and **Every connection** are plain HTTP: anyone on the same Wi-Fi who can watch the traffic sees the token and everything the tools return. Use them on networks you trust, and prefer **Only this phone** with `adb forward` or an SSH tunnel when you can.

What a connected assistant is held to, whatever it asks:

- **Turning AI off stops the server**, and while AI is off every call is refused.
- **What the in-app assistant remembers counts as a write.** Remembering and forgetting notes need **Allow actions**, like sending does.
- **It sees only channels you opted into.** Messages with no channel (private notices, service replies) are left out, member lists are limited to opted-in channels, and ban masks — other people's hosts — are not available to it at all.
- **Messages are messages.** Sending text that starts with `/` is refused, so it cannot run IRC commands, and a target must be one nick or one channel.
- **Pages only from your allowed sites.** There is nobody to ask, so a site not on your list is refused.
- **Two calls at a time, sixty a minute.** Enough for any real work, and a runaway loop cannot freeze the app.

---

## Direction 3: let the provider do it (Claude only)

There is a third arrangement where **the AI provider** connects to an MCP server, and your phone is not involved at all. When you edit a Claude provider in **Settings > AI > AI Providers**, you can list MCP servers there.

- Nothing runs on the phone, so it costs no battery and works while the app is closed
- Only works with providers that offer it — currently Anthropic
- Only for servers reachable from the internet, since it is Anthropic's servers doing the connecting

Use this for public MCP endpoints. Use Direction 1 for anything on your own network.

---

## Limits, and why

**Remote servers only.** MCP has three transports: stdio, where the client
launches the server as a program on the same machine, and two over the network
— Streamable HTTP, which is the current one, and the older HTTP+SSE pair of a
`GET /sse` stream with a `POST` for each message. **Since 1.10.1 AndroidIRCX
speaks both network transports** and works out which one a server wants, so a
server built with the Python or TypeScript SDK, which still serve the older one
by default, connects without you configuring anything. Up to 1.10.0 only
Streamable HTTP was tried, and a server serving `/sse` looked to the app like a
server with no tools.

stdio is not available to you, for a practical reason rather than a technical ban: a typical MCP server is started with `npx` or `python`, and an Android phone has neither. Android also refuses to run programs downloaded into an app's own storage, so the app cannot install one for you.

**But local servers still work — over HTTP.** If you want an MCP server running on the phone itself, run it in Termux and point the app at `http://127.0.0.1:<port>`. It is a remote server as far as the app is concerned, it just happens to be very close. Everything in Direction 1 applies.

---

## Frequently asked

**Do I need MCP to use AI?** No. Scripting AI, script generation and the assistant all work without it. MCP adds tools; it is not the engine.

**Does the MCP server drain my battery?** It only listens while you have it switched on, and only answers when something asks. Turn it off when you are not using it.

**Can someone find my server and use it?** They need the address and the token, and by default the server is not reachable from the network at all. If you do turn that on, treat the token like a password.

> **Fixed in 1.10.0 — read this if you ran the server in 1.9.56.** The token was
> generated and displayed, but **never actually checked**. Any request that
> reached the port was served. On the default bind that meant this phone only,
> but if you had chosen *your network* or *every connection*, anything that could
> reach the port could use your IRC session. The token is verified on every
> request now, and compared in constant time. If you ran it on a non-loopback
> bind, assume it was open for that period.

**Does the assistant see MCP tools automatically?** Yes, as soon as they are connected. Open the Assistant and it tells you how many tools it picked up.
