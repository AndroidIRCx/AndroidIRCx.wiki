# Scripting

AndroidIRCX includes a built-in JavaScript scripting engine.

This page follows the in-app **Scripting Help** content and documents hooks, API, examples, and usage tips.

## Quick Start

Scripts are plain JavaScript modules. Export hooks to react to events:

```js
module.exports = {
  onConnect: (networkId) => { /* ... */ },
  onDisconnect: (networkId, reason) => { /* ... */ },
  onMessage: (msg) => { /* msg.channel, msg.from, msg.text */ },
  onNotice: (msg) => { /* notice messages */ },
  onJoin: (channel, nick, msg) => { /* ... */ },
  onPart: (channel, nick, reason, msg) => { /* ... */ },
  onQuit: (nick, reason, msg) => { /* ... */ },
  onNickChange: (oldNick, newNick, msg) => { /* ... */ },
  onKick: (channel, kickedNick, kickerNick, reason, msg) => { /* ... */ },
  onMode: (channel, setterNick, mode, target, msg) => { /* ... */ },
  onTopic: (channel, topic, setterNick, msg) => { /* ... */ },
  onInvite: (channel, inviterNick, msg) => { /* ... */ },
  onCTCP: (type, from, text, msg) => { /* ... */ },
  onAction: (target, nick, text, msg) => { /* /me actions */ },
  onHighlight: (msg) => { /* your nick / a highlight word was matched */ },
  onRaw: (line, direction, msg) => { /* return modified line or { cancel: true } */ },
  onCommand: (text, ctx) => { /* return newText or { cancel: true } */ },
  onTimer: (name) => { /* timer fired */ },
};
```

## API

### Available Functions

- `api.log(text)` - log to script log buffer
- `api.sendMessage(channel, text, networkId?)`
- `api.sendCommand(command, networkId?)`
- `api.sendNotice(target, text, networkId?)`
- `api.sendCTCP(target, type, params?, networkId?)`
- `api.getChannelUsers(channel, networkId?)` - returns `string[]`
- `api.getChannels(networkId?)` - returns `string[]`
- `api.setTimer(name, delayMs, repeat?)` - set timer
- `api.clearTimer(name)` - clear timer
- `api.getNetworkId()` - current network ID
- `api.isConnected(networkId?)` - check connection
- `api.userNick` - current nick
- `api.getConfig()` - script config JSON

### Custom Commands and Menu Items

- `api.registerCommand(name, (args, ctx) => {})` - register a user `/command`.
  The user typing `/name a b c` calls the handler with `args = ['a','b','c']`
  and `ctx = { channel?, networkId?, nick? }`. Return `null`/`undefined` to
  consume the command, a string to replace it, or `{ cancel: true }`.
- `api.addMenuItem({ menu, label, onSelect })` - add a context-menu entry.
  `menu` is `'nick'`, `'channel'` or `'tab'` (default `'nick'`); `onSelect`
  receives `(target, ctx)` where `target` is the nick/channel/tab tapped and
  `ctx = { channel?, networkId?, nick? }`.

> Call `registerCommand` and `addMenuItem` at **load time** (top level of the
> script), not inside a hook. Commands and menu items are cleared automatically
> when a script is disabled, removed or recompiled.

### Action Helpers

Sugar over `sendCommand`, each takes an optional trailing `networkId`:

- `api.join(channel)` / `api.part(channel, reason?)`
- `api.kick(channel, nick, reason?)`
- `api.mode(target, modes)`
- `api.op(channel, nick)` / `api.deop(channel, nick)`
- `api.voice(channel, nick)` / `api.devoice(channel, nick)`
- `api.ban(channel, mask)` / `api.unban(channel, mask)`
- `api.setTopic(channel, topic)`
- `api.changeNick(newNick)`
- `api.setAway(reason?)` / `api.back()`
- `api.whois(nick)`
- `api.action(target, text)` - send a `/me` action

### Small Helpers

- `api.rand(min, max)` - random integer in `[min, max]`.
- `api.list(name)` - a persistent, per-script named text list (a `$read`
  equivalent). Returns `{ add(line), all(), random(), clear() }`. **All methods
  are async — remember to `await` them.**

### Sound and Links

- `api.playSound(name)` - play a sound. `name` is **either** a built-in event -
  one of: `mention`, `private_message`, `join`, `kick`, `notice`, `notify`,
  `ctcp`, `disconnect`, `login`, `send`, `fail`, `ring`, `flood`, `op`, `deop` -
  **or** the name of a custom sound you added in **Settings → Sounds → Custom
  Sounds**. Respects your sound settings (muted stays muted) and is rate-limited
  to 1 per second.
- `api.openLink(url)` - open an external `http`/`https` link. It **always asks
  you to confirm** (showing the script name and URL) before opening, rejects
  non-http(s) schemes, and is rate-limited to 1 every 3 seconds.

#### Using your own sound from your phone

`playSound` deliberately does not take a file path (a script must not be able to
read arbitrary files). Instead you pick the file once, safely, through the app,
and the script references it by name. There are two ways:

**Preferred — named custom sound:**

1. Open **Settings → Sounds → Custom Sounds**.
2. Add a sound, give it a **name** (e.g. `tada`) and pick a file from your phone.
3. In your script, call `api.playSound('tada')`. It plays your custom file.

**Alternative — event slot:**

1. Open **Settings → Sounds**.
2. Pick an event slot (e.g. **Mention**), and choose a sound file from your
   phone for it. (Slots you don't otherwise use — e.g. `ring` or `notify` — make
   good "custom" slots.)
3. In your script, call `api.playSound` with that event's name, e.g.
   `api.playSound('mention')`. It plays the custom file you assigned.

## Hooks

### Connection Events

- `onConnect(networkId)` - when connected
- `onDisconnect(networkId, reason?)` - when disconnected

### Message Events

- `onMessage(msg)` - channel/query messages
- `onNotice(msg)` - notice messages
- `onCTCP(type, from, text, msg)` - CTCP requests
- `onAction(target, nick, text, msg)` - `/me` actions
- `onHighlight(msg)` - your nick or a highlight word was matched

### Channel Events

- `onJoin(channel, nick, msg)` - user joined
- `onPart(channel, nick, reason, msg)` - user parted
- `onQuit(nick, reason, msg)` - user quit
- `onNickChange(oldNick, newNick, msg)` - nick changed
- `onKick(channel, kickedNick, kickerNick, reason, msg)` - user kicked
- `onMode(channel, setterNick, mode, target?, msg)` - mode changed
- `onTopic(channel, topic, setterNick, msg)` - topic changed
- `onInvite(channel, inviterNick, msg)` - channel invite

### Other Events

- `onRaw(line, direction, msg?)` - raw IRC line (`in`/`out`)
- `onCommand(text, ctx)` - outgoing command
- `onTimer(name)` - timer fired

## Examples

### Auto-op

```js
module.exports = {
  onJoin: (channel, nick, msg) => {
    if (nick === api.userNick) return;
    api.sendCommand('MODE ' + channel + ' +o ' + nick);
  },
};
```

### Welcome

```js
module.exports = {
  onJoin: (channel, nick) => {
    api.sendMessage(channel, 'Welcome, ' + nick + '!');
  },
};
```

### Alias (`/hello`)

```js
module.exports = {
  onCommand: (text) => {
    if (text.startsWith('/hello')) return '/say Hello there!';
    return text;
  },
};
```

### CTCP Responder

```js
module.exports = {
  onCTCP: (type, from, text) => {
    if (type === 'VERSION') {
      api.sendCTCP(from, 'VERSION', 'AndroidIRCX');
    }
  },
};
```

### Timer Example

```js
module.exports = {
  onConnect: () => {
    api.setTimer('periodic', 60000, true); // every 60s
  },
  onTimer: (name) => {
    if (name === 'periodic') {
      api.log('Timer fired!');
    }
  },
  onDisconnect: () => {
    api.clearTimer('periodic');
  },
};
```

### Kick Protection

```js
module.exports = {
  onKick: (channel, kickedNick, kickerNick, reason) => {
    if (kickedNick === api.userNick) {
      api.sendCommand('JOIN ' + channel);
    }
  },
};
```

### Custom `/opall` Command

```js
// Register at load time (top level), not inside a hook.
api.registerCommand('opall', (args, ctx) => {
  const channel = ctx.channel;
  if (!channel) return;
  for (const nick of api.getChannelUsers(channel)) {
    if (nick !== api.userNick) api.op(channel, nick);
  }
});

module.exports = {};
```

### Context-Menu Item

```js
api.addMenuItem({
  menu: 'nick',
  label: 'Slap',
  onSelect: (target, ctx) => {
    if (ctx.channel) {
      api.action(ctx.channel, 'slaps ' + target + ' with a large trout');
    }
  },
});

module.exports = {};
```

### Random Greeter (text list)

```js
module.exports = {
  onJoin: async (channel, nick) => {
    if (nick === api.userNick) return;
    const line = await api.list('greetings').random();
    if (line) api.sendMessage(channel, line.replace('$nick', nick));
  },
};
```

### Play your own sound on an event

A complete walkthrough for playing a custom sound from your phone.

**Step 1 — add the sound (once, in the app):**

1. Open **Settings → Sounds → Custom Sounds**.
2. Tap **Add custom sound**, pick the audio file from your phone.
3. Give it a name, e.g. `tada`, and save.

**Step 2 — use it in a script:**

```js
module.exports = {
  // Play "tada" whenever you are highlighted (your nick / a highlight word).
  onHighlight: msg => {
    api.playSound('tada');
  },

  // Play it when someone joins a channel you're in.
  onJoin: (channel, nick) => {
    if (nick !== api.userNick) api.playSound('tada');
  },

  // Play it for your own custom /command.
  onConnect: () => {
    api.registerCommand('tada', () => {
      api.playSound('tada');
    });
  },
};
```

Notes:

- The name is matched case-insensitively, so `api.playSound('Tada')` also works.
- `playSound` respects your sound settings — if sounds are muted, nothing plays.
- It is rate-limited to once per second, so it can't spam audio on a busy channel.
- You can also pass a built-in event name instead of a custom one, e.g.
  `api.playSound('mention')` (see the list under **Sound and Links**).

### Play a sound and offer a link on highlight

```js
module.exports = {
  onHighlight: msg => {
    api.playSound('tada');
    // Optional: offer to open a link (you'll be asked to confirm first).
    // api.openLink('https://example.com/');
  },
};
```

## Tips

- Scripts are disabled by default; enable each one.
- Use Lint to catch syntax errors.
- Enable logging to see script output/errors in the log tab.
- `onCommand` can cancel send by returning `{ cancel: true }`.
- `onRaw` can modify or cancel raw IRC lines.
- Use timers for periodic tasks; clear them on disconnect.
- Check `api.isConnected()` before sending commands.
- Call `registerCommand` / `addMenuItem` at load time (top level), then export
  your hooks; both are cleared automatically on disable/remove/recompile.
- `api.list(...)` methods are async — always `await` them.
- Prefer the action helpers (`api.op`, `api.kick`, …) over hand-built
  `sendCommand` strings for readability.

## Managing Scripts In App

1. Open `Settings`.
2. Go to `Scripting & Ads`.
3. Open `Scripts (Scripting Time & No-Ads)`.
4. Add/edit scripts and enable them.
5. Use `Script Logs` to inspect output and errors.

## Related

- [Commands and Scripting](Commands-and-Scripting)
- [App Features](App-Features)
- [Advanced Settings](Advanced-Settings)
