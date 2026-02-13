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

AndroidIRCX includes a lightweight scripting engine for automation.

### Script Types

1. **On TEXT** - Triggered on messages
2. **On JOIN** - When users join
3. **On PART** - When users leave
4. **On QUIT** - When users quit
5. **On NICK** - When users change nicks
6. **On CONNECT** - When you connect
7. **On DISCONNECT** - When you disconnect
8. **On INPUT** - When you type (before sending)

### Script Format

```
ON <event>:<target>:<pattern>:<command>
```

### Events Reference

| Event | When | Variables |
|-------|------|-----------|
| TEXT | Message received | `$nick`, `$chan`, `$1-` |
| JOIN | User joins | `$nick`, `$chan`, `$address` |
| PART | User leaves | `$nick`, `$chan`, `$1-` |
| QUIT | User quits | `$nick`, `$1-` |
| NICK | Nick change | `$nick`, `$newnick` |
| KICK | User kicked | `$nick`, `$knick`, `$chan`, `$1-` |
| MODE | Mode change | `$nick`, `$chan`, `$1-` |
| CONNECT | You connect | `$server` |
| DISCONNECT | You disconnect | `$server`, `$1-` |
| INPUT | You type | `$1-` (text typed) |
| ACTION | /me received | `$nick`, `$chan`, `$1-` |
| NOTICE | Notice received | `$nick`, `$1-` |
| INVITE | Invited | `$nick`, `$1-` (channel) |

### Script Examples

**Auto-greet on join:**
```
ON JOIN:#welcome:/msg $chan Welcome, $nick! Type !help for info
```

**Simple bot response:**
```
ON TEXT:*:!help:/msg $chan Available commands: !time !version
```

**Anti-flood protection:**
```
ON TEXT:*:*http*spam*:ignore
```

**Log joins/parts:**
```
ON JOIN:#important:/echo [JOIN] $nick ($address) joined $chan at $time
```

**Custom kick message:**
```
ON KICK:#mychannel:/msg $chan $knick was kicked by $nick: $1-
```

### Script Variables

| Variable | Description |
|----------|-------------|
| `$me` | Your nick |
| `$nick` | User who triggered event |
| `$chan`/`$channel` | Channel name |
| `$1`, `$2`, ... | Word 1, 2, etc. |
| `$1-` | All words from 1 |
| `$2-` | All words from 2 |
| `$0` | Number of words |
| `$address` | User's address (nick!user@host) |
| `$host` | User's hostname |
| `$ident` | User's ident |
| `$time` | Current time |
| `$date` | Current date |
| `$server` | Server name |
| `$network` | Network name |

### Script Commands

Within scripts, you can use:

| Command | Description |
|---------|-------------|
| `/msg target text` | Send message |
| `/notice target text` | Send notice |
| `/me action` | Send action |
| `/echo text` | Show locally only |
| `/ignore` | Stop processing |
| `/halt` | Stop processing |

### Managing Scripts

Add/edit scripts:
1. Settings > Customization > Scripts
2. Tap "+ Add"
3. Or import from file

Script file format (.ircs):
```
; Comments start with semicolon
ON JOIN:#lobby:/msg $chan Welcome!
ON TEXT:#help:!help:/msg $chan I can help!
```

## Advanced Usage

### Command Chaining

Chain multiple commands with `|`:
```
/mode #channel +o Alice | /msg Alice You're now an op!
```

### Conditionals in Scripts

Basic conditionals:
```
ON TEXT:#channel:!op:if ($nick == Admin) /mode $chan +o $nick
```

### Timers

Schedule delayed commands:
```
/timer 1 5 /msg #channel This appears in 5 seconds
/timer 5 60 /msg #channel This repeats 5 times, every 60 seconds
/timer -r 10 /msg #channel This repeats every 10 seconds
/timer -c 10 /timer 10 off (cancel timer 10)
```

## Tips

- Test scripts in a private channel first
- Use `$me` instead of hardcoding your nick
- Scripts run with your user permissions
- Complex scripts may impact performance
- Backup your scripts before major updates
