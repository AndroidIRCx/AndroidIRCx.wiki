# Commands and Scripting

AndroidIRCX supports extensive slash commands and a built-in scripting engine.

For a focused scripting-only guide (hooks, API, timers, examples), see
[Scripting](Scripting).

## Built-in Commands

### Basic IRC Commands

| Command | Description | Example |
|---------|-------------|---------|
| `/join #channel [key]` | Join a channel | `/join #general` |
| `/part [#channel] [msg]` | Leave a channel | `/part #general` |
| `/quit [message]` | Disconnect from IRC | `/quit Goodbye!` |
| `/nick newnick` | Change nickname | `/nick JohnDoe` |
| `/msg user message` | Send private message | `/msg NickServ help` |
| `/query user` | Open private chat | `/query Alice` |
| `/whois user` | Get user info | `/whois Bob` |
| `/whowas user` | Get offline user info | `/whowas Alice` |
| `/away [message]` | Set away status | `/away Having dinner` |
| `/back` | Return from away | `/back` |

### Channel Commands

| Command | Description | Example |
|---------|-------------|---------|
| `/topic [#channel]` | View topic | `/topic #general` |
| `/topic #channel text` | Set topic | `/topic #general Welcome!` |
| `/invite user #channel` | Invite user | `/invite Alice #secret` |
| `/kick #channel user [reason]` | Kick user | `/kick #general Spammer Go away` |
| `/ban #channel mask` | Ban mask | `/ban #general *!*@bad.host` |
| `/unban #channel mask` | Remove ban | `/unban #general *!*@bad.host` |
| `/op #channel user` | Give operator | `/op #general Alice` |
| `/deop #channel user` | Remove operator | `/deop #general Bob` |
| `/voice #channel user` | Give voice | `/voice #general Charlie` |
| `/devoice #channel user` | Remove voice | `/devoice #general Dave` |
| `/mode #channel +/-mode` | Set mode | `/mode #general +i` |
| `/umode +/-mode` | Set user mode | `/umode +w` |

### List and Search Commands

| Command | Description |
|---------|-------------|
| `/list` | List all channels |
| `/list >10` | List channels with 10+ users |
| `/list *help*` | Search channel names |
| `/names [#channel]` | Show channel members |
| `/who #channel` | Detailed member list |
| `/links` | Show server links |
| `/motd` | Show server MOTD |
| `/version` | Show server version |
| `/admin` | Show server admin |
| `/info` | Show server info |
| `/time` | Show server time |
| `/stats [type]` | Show server stats |

### CTCP Commands

| Command | Description |
|---------|-------------|
| `/ctcp user PING` | Check latency |
| `/ctcp user VERSION` | Get client version |
| `/ctcp user TIME` | Get local time |
| `/ctcp user FINGER` | Get user info |
| `/ctcp user USERINFO` | Get user info |
| `/ctcp user CLIENTINFO` | List CTCP commands |

### DCC Commands

| Command | Description |
|---------|-------------|
| `/dcc chat user` | Start DCC chat |
| `/dcc send user file` | Send file |
| `/dcc send -r user file` | Reverse DCC send |
| `/dcc get user file` | Get file |
| `/dcc close user` | Close DCC |
| `/dcc list` | Show transfers |

### App Commands

| Command | Description |
|---------|-------------|
| `/clear` | Clear current buffer |
| `/clearall` | Clear all buffers |
| `/echo message` | Display message locally |
| `/notify user [note]` | Add to notify list |
| `/unnotify user` | Remove from notify |
| `/ignore user` | Add to ignore |
| `/unignore user` | Remove from ignore |
| `/alias name command` | Create alias |
| `/unalias name` | Remove alias |

## Aliases

Aliases create shortcuts for frequently used commands.

### Creating Aliases

**In Settings:**
1. Settings > Customization > Aliases
2. Tap "+ Add"
3. Enter:
   - Alias name
   - Command (with parameters)

**Via Command:**
```
/alias name command here
```

### Alias Parameters

Use placeholders in aliases:

| Placeholder | Description |
|-------------|-------------|
| `$1` | First parameter |
| `$2` | Second parameter |
| `$*` | All parameters |
| `$me` | Your current nick |
| `$channel` | Current channel |
| `$server` | Current server |
| `$time` | Current time |
| `$date` | Current date |

### Example Aliases

```
/alias opme /msg ChanServ OP $channel $me
/alias deopme /msg ChanServ DEOP $channel $me
/alias id /msg NickServ IDENTIFY $1
/alias hi /msg $channel Hello $1!
/alias j /join $1
/alias p /part $channel
/alias q /query $1
/alias slap /me slaps $1 around a bit with a large trout
/alias k /kick $channel $1 $2-
/alias kb /ban $channel $1 | /kick $channel $1 $2-
```

## Scripting Engine

AndroidIRCX scripting uses JavaScript hook exports (not mIRC `ON ...` syntax).

### Actual AndroidIRCX Hooks

- `onConnect(networkId)`
- `onDisconnect(networkId, reason?)`
- `onMessage(msg)`
- `onNotice(msg)`
- `onJoin(channel, nick, msg)`
- `onPart(channel, nick, reason, msg)`
- `onQuit(nick, reason, msg)`
- `onNickChange(oldNick, newNick, msg)`
- `onKick(channel, kickedNick, kickerNick, reason, msg)`
- `onMode(channel, setterNick, mode, target?, msg)`
- `onTopic(channel, topic, setterNick, msg)`
- `onInvite(channel, inviterNick, msg)`
- `onCTCP(type, from, text, msg)`
- `onRaw(line, direction, msg?)`
- `onCommand(text, ctx)`
- `onTimer(name)`

### Hook Export Format

```js
module.exports = {
  onMessage: (msg) => {},
  onCommand: (text, ctx) => text,
};
```

### Actual AndroidIRCX Script API

- `api.log(text)`
- `api.sendMessage(channel, text, networkId?)`
- `api.sendCommand(command, networkId?)`
- `api.sendNotice(target, text, networkId?)`
- `api.sendCTCP(target, type, params?, networkId?)`
- `api.getChannelUsers(channel, networkId?)`
- `api.getChannels(networkId?)`
- `api.setTimer(name, delayMs, repeat?)`
- `api.clearTimer(name)`
- `api.getNetworkId()`
- `api.isConnected(networkId?)`
- `api.userNick`
- `api.getConfig()`

### Managing Scripts

1. Open `Settings`.
2. Go to `Scripting & Ads`.
3. Open `Scripts (Scripting Time & No-Ads)`.
4. Add/edit scripts and enable them.
5. Use `Script Logs` for output/errors.

For full API, detailed examples, and all tips, see:
[Scripting](Scripting)
