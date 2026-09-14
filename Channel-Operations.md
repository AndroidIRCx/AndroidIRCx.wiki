# Channel Operations

This guide covers channel moderation, operator commands, and user management in AndroidIRCX.

## Operator Status

### Getting Operator Status

- Register channel with ChanServ (see [IRC Services](IRC-Services-and-Commands))
- Be granted +o by another op
- Have an existing op run `/mode #channel +o yournick`

### Operator Powers

As an operator (+o), you can:
- Kick and ban users
- Change channel modes
- Set/change topic (if +t mode)
- Invite users to +i channels
- Give voice to users

## Kick and Ban

### Kicking Users

**Method 1 - Context Menu:**
1. Long-press the user's nick
2. Open the **Operator Controls >** submenu (only shown when you are op/half-op)
3. Choose **Kick** or **Kick (with message)**

**Method 2 - Slash Command:**
```
/kick #channel nickname Reason here
```

### Banning Users

**Ban Types (12 options):**

When banning via context menu, choose the mask type:

| Type | Mask | When to Use |
|------|------|-------------|
| 0 | `*!user@host` | Ban by exact ident@host |
| 1 | `*!*user@host` | Ban with partial ident match |
| 2 | `*!*@host` | Ban by host only (common) |
| 3 | `*!*user@*.host` | Ban by partial ident and domain |
| 4 | `*!*@*.host` | Ban by domain only |
| 5 | `nick!user@host` | Exact full match |
| 6 | `nick!*user@host` | By nick and partial ident |
| 7 | `nick!*@host` | By nick and host |
| 8 | `nick!*user@*.host` | By nick, partial ident, domain |
| 9 | `nick!*@*.host` | By nick and domain |
| 10 | `nick!*@*` | Ban by nick only |
| 11 | `*!user@*` | Ban by ident only |

**Recommended:** Type 2 (`*!*@host`) for most bans - bans by hostname regardless of nick or ident.

### Kick + Ban

Quick action to remove and ban simultaneously:
1. Long-press user
2. Open the **Operator Controls >** submenu
3. Choose **Ban**, **Kick + Ban**, or **Kick + Ban (with message)**
4. Choose ban mask type

## Voice Mode

Give users voice (+v) to allow speaking in +m (moderated) channels.

### Giving Voice

- `/mode #channel +v nickname`
- Or long-press user → "Give Voice"
- Via ChanServ: `/msg ChanServ VOICE #channel nickname`

### Taking Voice

- `/mode #channel -v nickname`
- Or long-press user → "Take Voice"

## Channel Modes Reference

### Setting Modes

```
/mode #channel +ntk key
```

### Common Modes

| Mode | Description |
|------|-------------|
| `+n` | No external messages (prevent spam) |
| `+t` | Only ops change topic |
| `+i` | Invite-only channel |
| `+m` | Moderated (ops/voice only speak) |
| `+k <key>` | Password required |
| `+l <number>` | Max users limit |
| `+s` | Secret (hidden from /list) |
| `+p` | Private (shown as "*" in /whois) |
| `+c` | No colors allowed |
| `+C` | No CTCP allowed |
| `+N` | No nick changes |

### List Modes

Requires additional parameters:

```
/mode #channel +b          # List bans
/mode #channel +b *!*@host # Add ban
/mode #channel -b *!*@host # Remove ban

/mode #channel +e          # List exceptions
/mode #channel +I          # List invite exceptions
```

## User Management Commands

### User Lists

- `/names #channel` - Show users in channel
- `/who #channel` - Show detailed user info
- `/whois nickname` - Info about specific user

### Channel Information

- `/topic #channel` - Show current topic
- `/topic #channel New topic` - Set new topic (if op)
- `/list` - List channels on network

## Advanced Moderation

### Quiet Mode

Some networks support +q (quiet) to silence users without kicking:

```
/mode #channel +q *!*@host
```

### Exempt from Bans

Allow users through bans:

```
/mode #channel +e *!user@host
```

### Invite Exceptions

Let users join +i channels without invite:

```
/mode #channel +I *!user@host
```

## Auto-Voice and Auto-Op

Configure via ChanServ (see IRC Services guide):

```
/msg ChanServ FLAGS #channel nickname +v  # Auto-voice
/msg ChanServ FLAGS #channel nickname +o  # Auto-op
```

## Moderation Tips

1. **Use Ban Type 2** (`*!*@host`) for most bans
2. **Don't ban by nick alone** - users can just change nicks
3. **Use +e exceptions** for trusted users when doing wide bans
4. **Combine modes**: `+nt` is standard for most channels
5. **Use ChanServ** for permanent access levels
6. **Log moderation actions** via channel logging

## Masks in Detail

A mask has the format: `nick!ident@host`

Examples:
- `user!~john@192.168.1.5`
- `user!~john@isp.com`
- `user!webchat@123.45.67.89`

Wildcards:
- `*` - Matches any number of characters
- `?` - Matches exactly one character

Common patterns:
- `*!*@*.isp.com` - Ban entire ISP
- `*!*@192.168.*` - Ban IP range
- `*bot*!*@*` - Ban nicks containing "bot"
