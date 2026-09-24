# Writing an addon

AndroidIRCX add-ons are JavaScript, packaged as a signed `.ircx-addon` file,
running inside a permission model. This page is the author's reference: what a
package contains, what it may ask for, and what the app refuses to let it do.

> **Status (1.10.0).** The platform is built and unit-tested, and the native
> runtime now compiles into the release build — but **imported packages have
> not been run on a device yet**, so treat importing as unproven until a
> release says otherwise. Everything described here is reachable today from the
> in-app **script editor**, which uses the same API.

---

## The shape of an addon

```
my-addon.ircx-addon      (a ZIP)
├── manifest.json
├── main.js              (the entry named in the manifest)
├── data/words.txt       (only if declared in `assets`)
└── SIGNATURE            (optional, but see Trust below)
```

### manifest.json

```json
{
  "id": "rs.example.greeter",
  "name": "Greeter",
  "author": "Your Name",
  "version": "1.0.0",
  "description": "Greets people you already know.",
  "license": "GPL-3.0-or-later",
  "apiVersion": 1,
  "minAppVersion": "1.10.0",
  "entry": "main.js",
  "permissions": ["irc.read", "irc.send"],
  "assets": ["data/words.txt"],
  "groups": [
    {
      "id": "auto-reply",
      "name": "Auto reply",
      "description": "Answers when you are away.",
      "permissions": ["irc.send"]
    }
  ]
}
```

An unknown field fails validation rather than being ignored: a manifest the app
does not fully understand is one the install dialog cannot describe honestly.

**Feature groups** are parts of your addon the user can switch off without
uninstalling it. A group's permissions must already be in the addon's own
`permissions` — a group cannot widen what install review showed — and **a group
that needs any permission never starts enabled**, whatever `enabledByDefault`
says.

---

## Permissions

Nineteen capabilities, each with a plain-language disclosure the user sees
before enabling anything.

| Capability | What it allows |
|---|---|
| `irc.read` | Read live events and identities |
| `irc.send` | Send messages and commands as you |
| `irc.moderate` | Kick, ban, change channel modes |
| `irc.raw.observe` | Inspect raw protocol traffic |
| `irc.raw.modify` | **Rewrite outgoing protocol lines** |
| `history.read` | Read locally stored conversations |
| `tabs.read` / `tabs.write` | See / manage open tabs |
| `ui.extend` | Add app-managed menus, panels and actions |
| `theme.read` / `theme.write` | Read / change the active theme |
| `storage` | Its own quota-limited tables and files |
| `secrets` | Its own Keychain namespace |
| `network` | Contact public internet services |
| `network.private` | **Contact devices on private networks** |
| `files.userSelected` | Files you explicitly pick |
| `notifications` | Show system notifications |
| `clipboard.write` | Replace clipboard contents |
| `ai` | Send approved content to your configured AI provider |

**`irc.raw.modify` and `network.private` can never be granted permanently.**
They are re-confirmed each session, on purpose.

### Denial and revocation

A grant can be taken away at any time from the addon's settings page, and it
takes effect immediately — no reinstall, no reload. Grants are re-checked on
**every** call, not once at registration, so write for it:

```js
const result = await api.files.write('notes.txt', text);
if (!result.ok) {
  api.echo(null, 'Could not save: ' + result.reason);
  return;                       // degrade, do not throw
}
```

Nothing in the API throws on a denial or a quota. Everything returns
`{ ok, value?, reason? }`, because a permission the user took back is a normal
state, not an exception.

---

## Events

```js
module.exports = {
  onMessage: msg => { /* ... */ },
  onJoin: (channel, nick, msg) => { /* ... */ },
};
```

Events arrive in priority bands — app safety, built-in core, user-trusted
addon, normal addon — and FIFO inside a band. Package-declared subscriptions
always enter the **normal** band; an addon cannot promote itself.

---

## Safe versus expert raw

**`irc.raw.observe`** shows you every line, in and out. It cannot change
anything, and it is the right permission for almost everything.

**`irc.raw.modify`** rewrites lines the app is about to send. Three things are
true whether you like them or not:

1. **Incoming traffic cannot be modified.** Holding an inbound line while an
   isolated runtime decides would stall protocol processing. Inbound hooks
   observe; a replacement you return is ignored, and recorded as ignored.
2. **PING, PONG, CAP, AUTHENTICATE, ERROR and PASS are never shown to you**,
   and a replacement that *becomes* one of them is refused. There is no
   "really unsafe" mode; the answer was considered and is no.
3. **A CR or LF in your replacement is refused outright**, not stripped. It is
   the one way to smuggle a second command into a line.

Exceed the per-line deadline, throw, or return something malformed, and the
original line goes out unchanged. Three failures auto-disable the addon.

### Recovery

If a raw-modifying addon breaks the connection, the app notices the
connect/drop cycle and disables the **last registered** modifier by itself. The
addon's settings page has **Reconnect without raw add-ons**, and Settings has a
global Safe Mode that starts the app with every third-party addon off.

---

## Storage

```js
const table = api.store.table('seen');
await table.set('fred', Date.now(), 7 * 24 * 3600_000);  // with a TTL
table.get('fred');
await table.increment('messages');                       // atomic
await table.compareAndSet('lock', null, 'mine');
await table.batch([{ op: 'set', key: 'a', value: 1 }]);   // all or nothing
```

**Use `increment` rather than read-modify-write.** Reading a value, adding one
and writing it back is not atomic across an `await`: two events arriving
together both read the same number and one is lost.

**Files** live in a directory of your own. Paths are relative and traversal is
refused; there is no API that accepts an absolute path.

```js
await api.files.write('notes/today.txt', text);   // atomic
const read = await api.files.read('notes/today.txt');
api.parse.lines(read.value);   // also: parse.json, parse.csv, parse.ini
```

Every parser is total — malformed input gives you a value, never a throw.

**Secrets** go to the Keychain, are excluded from every backup and export, and
cannot be enumerated. `api.secrets.keys()` returns names only.

---

## Interface

An addon supplies **data**, never a React element. Menus, panels, toolbar items
and settings forms are described in a schema the app renders with its own
components, which is what keeps theming, font scaling, rotation and
accessibility working on your panel without you thinking about any of it.

```js
[
  { kind: 'text', text: 'Recent joins', tone: 'info' },
  { kind: 'table', columns: ['Nick', 'When'], rows: [['fred', '12:04']] },
  { kind: 'buttons', buttons: [{ id: 'refresh', label: 'Refresh' }] },
]
```

Say `tone: 'warning'` rather than picking a colour — the active theme decides
what a warning looks like. An unknown node kind is an **error**, not something
skipped: an addon written for a newer app is told its panel will not render
rather than showing the user a blank box.

Two things are enforced rather than requested:

- **Bidirectional overrides, zero-width characters and the byte-order mark are
  stripped** from every label and cell. Text that renders as something other
  than what it says is a way to get a tap the user did not mean. Real
  right-to-left script is untouched.
- **A panel image must be on the user's allowed host list**, https, and not a
  private address. An image URL is a network request fired when the panel
  renders, so it is not a way around the network permission.

---

## What the sandbox does and does not do

Worth being exact about, because the honest answer is not "it is sandboxed".

**Imported packages** run in a separate QuickJS context with memory, stack and
deadline limits, and no Android, React Native, network, filesystem, timer or
Metro objects injected. That is real isolation.

**Scripts written in the app's editor** are compiled in-process. `fetch`,
`global`, `globalThis`, `process`, `require` and `Function` are shadowed, so
they are `undefined` inside your script and `api.http` is the only network you
have. But a determined author still reaches the real global object through a
constructor chain, and that cannot be closed from inside the same realm. Editor
scripts are code you wrote or pasted; treat pasted ones the way you would treat
any pasted code.

### Limits that exist so one addon cannot spoil the app

| | |
|---|---|
| Raw line deadline | 250 ms |
| Outbound lines | 60 burst, then 10 a second, per script |
| Slow hooks | 3 runs over 2 s disables the script |
| Table quota | 2 MB per addon, 64 KB per value |
| Workspace quota | 8 MB per addon, 1 MB per file |
| Signals | 20/second, nesting depth 5 |
| Scheduler | 30 s minimum interval, 10 jobs per addon |
| Menus / panels / toolbar | 8 / 3 / 3 per addon |

The outbound budget is set to be invisible to anything legitimate — `/opall` on
a fifty-user channel fits inside the burst — and fatal to a runaway loop, which
would otherwise get you banned by your own client.

**Nothing promises background execution.** Android may doze the process, kill
it, or defer a timer indefinitely.

### Inspecting your own diagnostics

The addon's page in Settings shows events and events-per-minute, total and
slowest execution time, errors, timeouts, IRC sends, network calls and storage
use, plus the last error and the hook it came from. **Export recovery log**
produces a report containing counters and error messages only — never a channel
name, nick, hostmask, URL or message text.

---

## Trust

A signature proves **continuity, not safety**. It says a package came from
whoever signed the previous one. It says nothing about what the code does.

| State | What the user sees |
|---|---|
| `valid-known-key` | Signed by the same key as the installed version |
| `valid-new-key` | **Signed by a different key** — must be acknowledged |
| `unsigned` | Requires Developer Mode to install |
| `invalid` | Blocked outright; cannot be approved past |

A key change on an update is what taking over an addon looks like, so it is
never silent. Losing a signature on update asks the same question in reverse. A
failed signature check **never deletes the copy you have installed**.

---

## Before you package

Run the conformance check. It compares what your code uses against what your
manifest declares:

- **Error** — you use a capability you did not declare. At runtime that is a
  denial you did not expect, usually in front of a user.
- **Warning** — you declared something nothing uses. It works, but every extra
  line in the install dialog makes the ones that matter easier to skip.
- **Info** — you index into `api` dynamically, so the check could not see every
  call you make.

It is a lint, not a security boundary: it reads source text, and the runtime
permission checks are what actually decide.

---

## Versioning

- `apiVersion` is the addon API you were written against. An addon declaring a
  version the app does not know **fails closed**.
- `minAppVersion` stops your addon loading on an app too old for it.
- Your own `schemaVersion` for stored data is separate, and migrations run
  against a copy — a migration that throws keeps nothing.

---

## What will not be added

Not oversights — decisions, with reasons:

- **Filesystem access outside your workspace.** Android's storage model and
  Play's policies make a scripting engine handing out file access a different
  product. Use the workspace, or a file the user picks.
- **Raw sockets.** A botnet primitive. `api.http` through the allowlist covers
  the honest uses.
- **Custom windows.** The tab model is the app's, and an addon inventing its
  own windows would fight every layout decision in it.
- **Native or DLL loading.** These exist to reach outside the client, which an
  app in a store cannot offer.
- **Modifying inbound raw traffic.** See above.
