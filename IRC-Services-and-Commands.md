# IRC Services & Commands

AndroidIRCX provides built-in support for IRC services (NickServ, ChanServ, HostServ, OperServ) and their commands.

## Services Support

The app auto-detects IRC services on major networks and provides quick-access commands.

### Supported Services

- **NickServ** - Nickname registration and management
- **ChanServ** - Channel registration and management
- **HostServ** - Virtual host (vHost) management
- **OperServ** - Network operator services

### Auto-Detection

When you connect, the app detects which services are available and:
- Shows service commands in context menus
- Enables service-specific UI panels
- Provides command completion

## NickServ Commands

Access via: Long-press user → IRC Services → NickServ

| Command | Description |
|---------|-------------|
| `IDENTIFY <password>` | Identify to your registered nick |
| `REGISTER <password> <email>` | Register current nickname |
| `GHOST <nick> <password>` | Disconnect a nick you're using elsewhere |
| `RECOVER <nick> <password>` | Recover a stolen nick |
| `RELEASE <nick> <password>` | Release a held nick |
| `GROUP` | Group current nick to main account |
| `INFO <nick>` | Show account information |

### Auto-Identify

There is no "Auto-Identify" toggle, and the NickServ password is not stored in Network Settings. Set the **NickServ Password** field on your Identity Profile:
1. Settings > Identity Profiles > [Your Profile]
2. Set the NickServ Password

Once set, the app sends IDENTIFY automatically after connecting.

Or use SASL for more secure authentication (see [SASL](SASL-EXTERNAL-Certificates)).

## ChanServ Commands

Access via: Long-press in channel → IRC Services → ChanServ

| Command | Description |
|---------|-------------|
| `REGISTER <channel> <password> [description]` | Register a channel |
| `IDENTIFY <channel> <password>` | Identify as channel founder |
| `SET <channel> <option> <value>` | Configure channel settings |
| `FLAGS <channel> <user> <flags>` | Modify user access |
| `OP <channel> [nick]` | Give operator status |
| `VOICE <channel> [nick]` | Give voice status |
| `KICK <channel> <nick> [reason]` | Kick a user |
| `BAN <channel> <mask>` | Ban a mask |
| `UNBAN <channel> <mask>` | Remove a ban |

### Channel Access Flags

Common flags for FLAGS command:
- `+o` - Auto-op
- `+v` - Auto-voice
- `+A` - Auto-protect (cannot be kicked)
- `+O` - Channel ownership
- `+s` - Can use SET command
- `+i` - Can invite users

## HostServ Commands

Access via: Settings > Users & Services > HostServ (if available)

| Command | Description |
|---------|-------------|
| `REQUEST <vhost>` | Request a virtual host |
| `ACTIVATE <vhost>` | Activate requested vHost (oper only) |
| `REJECT <vhost>` | Reject vHost request (oper only) |
| `WAITING` | List pending vHost requests |
| `ON` | Enable your vHost |
| `OFF` | Disable your vHost |
| `GROUP` | Apply vHost to all grouped nicks |

## OperServ Commands

Requires operator privileges on the network.

| Command | Description |
|---------|-------------|
| `GLOBAL <message>` | Send global notice |
| `STATS` | Show network statistics |
| `MODE <target> <modes>` | Change modes on channels/users |
| `KICK <channel> <nick> [reason]` | Force kick |
| `AKILL ADD <mask> [duration] [reason]` | Add network ban |
| `AKILL DEL <mask>` | Remove network ban |
| `AKILL LIST` | List active AKILLs |

## CTCP Commands

Client-To-Client Protocol commands:

### Sending CTCP

Use these commands in any query or channel:

- `/ctcp <nick> PING` - Check latency
- `/ctcp <nick> VERSION` - Get client version
- `/ctcp <nick> TIME` - Get user's local time
- `/ctcp <nick> FINGER` - Get user info

### DCC Commands

- `/dcc chat <nick>` - Start DCC chat session
- `/dcc send <nick>` - Send file via DCC

## User Modes

Set your own user modes with `/mode <yournick> <+/-mode>` (there is no `/umode` command):

| Mode | Description |
|------|-------------|
| `+i` | Invisible (not shown in /who) |
| `+w` | Receive wallops |
| `+o` | Operator status |
| `+B` | Bot flag |
| `+d` | Deaf (don't see channel messages) |
| `+z` | Secure connection only messages |

## Channel Modes

Set with `/mode #channel <+/-mode> [parameter]`:

| Mode | Description |
|------|-------------|
| `+n` | No external messages |
| `+t` | Only ops can change topic |
| `+i` | Invite-only |
| `+m` | Moderated (ops/voice only) |
| `+k <key>` | Password protected |
| `+l <limit>` | User limit |
| `+b <mask>` | Ban mask |
| `+e <mask>` | Ban exception |
| `+I <mask>` | Invite exception |
| `+s` | Secret (not in /list) |
| `+p` | Private |

## Quick Access

The app provides quick access to service commands:
1. Long-press any nick to see NickServ commands
2. Long-press in a channel to see ChanServ commands
3. Tap the info button for service panels
