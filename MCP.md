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

### How tool names work

Tools from a server are shown to the model as `mcp__<server name>__<tool name>`. The prefix is not decoration: a remote server has no idea what the app's own tools are called, and without it a server offering a tool called `send_message` would silently hijack your IRC send.

### Safety

**Every remote tool asks you before it runs.** A remote server is code you do not control, so the default is that nothing from it happens without a tap.

MCP lets a server mark a tool as read-only, and the app can honour that — but only for a server you have explicitly marked as trusted, with the **Trust this server** switch on that server's entry. The reason is simple: that mark is the *server's own claim about itself*, and a server that wanted to do something quietly would claim it too.

A server that is unreachable is skipped, not fatal. One dead endpoint does not cost you every other tool.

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
| **My network** | Binds this phone's own address on the network it is attached to. One interface, so mobile data, USB tethering and a VPN are left out. | The client is your computer on the same Wi-Fi. |
| **Every connection** | Binds `0.0.0.0`. Every interface the phone has. | The address changes, or the connection arrives over something other than Wi-Fi. |

**Every connection** is the one to be deliberate about: it puts your IRC session on every network you join, including cafe and airport Wi-Fi. Turn it off when you are done.

Both the switch and the choice are **remembered** between visits, and both are locked while the server is running, so what is listening is always what you agreed to. A fresh access token is generated every time you start it.

---

## Direction 3: let the provider do it (Claude only)

There is a third arrangement where **the AI provider** connects to an MCP server, and your phone is not involved at all. When you edit a Claude provider in **Settings > AI > AI Providers**, you can list MCP servers there.

- Nothing runs on the phone, so it costs no battery and works while the app is closed
- Only works with providers that offer it — currently Anthropic
- Only for servers reachable from the internet, since it is Anthropic's servers doing the connecting

Use this for public MCP endpoints. Use Direction 1 for anything on your own network.

---

## Limits, and why

**Remote servers only.** MCP has two transports: stdio, where the client launches the server as a program on the same machine, and Streamable HTTP over the network. AndroidIRCX supports HTTP.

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
