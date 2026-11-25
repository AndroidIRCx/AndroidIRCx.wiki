# Advanced Settings

Advanced configuration in AndroidIRCX. Most of these options live under
**Settings > Connection & Network**, with related toggles in **Background & Battery**,
**Display & UI**, and **Security**.

> Note: There is no single "Advanced" menu. The dedicated *Advanced* section is
> currently empty — DCC, proxy, and connection-quality settings were moved into
> **Connection & Network**.

## Network & Identity

### Server Ports

Most networks use standard ports; you can enter a custom one when adding a server
(`irc.example.com:6697`).

| Port | Description |
|------|-------------|
| 6667 | Standard IRC (plaintext) |
| 6668-6669 | Alternate IRC ports |
| 6697 | Standard IRC SSL/TLS |
| 9999 | Alternate SSL port |

### Server Password

Some servers require a connection password (separate from NickServ/SASL):

1. Networks list > edit a server
2. Enter **Server Password (Optional)**

### Identity Fields

Networks list > edit network:

- **Nickname** (required)
- **Alternative Nickname** — single fallback nick if your primary is taken
- **Real Name** (required) — shown in WHOIS
- **Ident / Username** — username shown in the hostmask
- **SASL Password** / **WEBIRC Password** (where applicable)

Multiple servers can be added per network; the app tries the next if one fails.

### Default Text Encoding

Settings > Connection & Network:

- **Default Text Encoding** — charset for networks without an explicit override
- **Prefer UTF-8 (fallback to encoding)** — read as UTF-8, use the selected
  encoding only for text that is not valid UTF-8

## Connection Behavior

Settings > Connection & Network:

- **Quick Connect Network** — network the header tap connects to
- **Auto-Connect to Favorite Server** — prefer the server marked favorite

### Auto-Reconnect

Per-network submenu:

- **Enable Auto-Reconnect**
- **Rejoin Channels After Reconnect** — after a dropped connection, rejoin the
  channels you were in (also the ones joined by hand, with their keys), plus
  favorites and auto-join. It waits until the server has accepted you. Behind a
  ZNC with playback, the bouncer keeps you in your channels and only the missed
  messages are played back.
- **Smart Reconnection** — space out attempts to avoid flooding
- **Max Reconnection Attempts** (0 = unlimited)
- **Initial Delay (ms)** (default 1000)
- **Max Delay (ms)** (default 60000)

### Connection Quality

Submenu with live statistics:

- **Rate Limiting** — Messages Per Second, Burst Limit
- **Flood Protection** — Max Messages Per Window, Window Size (ms)
- **Lag Monitoring** — Lag Check Method (CTCP Ping / Server Ping),
  Ping Interval (ms), Warning Threshold (ms)
- **Connection Statistics** — uptime, messages/bytes sent & received,
  current/avg/min/max ping, lag status

### IRCv3 Diagnostics

**IRCv3 Diagnostics** — inspect CAP, ISUPPORT, transport (WebSocket/WEBIRC),
and unavailable feature details for the current network.

### Identity Profiles

**Identity Profiles** — save and reuse nick/identity sets across networks.

## Proxy

Settings > Connection & Network > **Global Proxy** (routes all connections):

1. **Enable Global Proxy**
2. **Proxy Type** — SOCKS5, SOCKS4, HTTP, or TOR
3. **Proxy Host** and **Proxy Port**
4. **Proxy Username (optional)** / **Proxy Password (optional)**

### Tor

- Set **Proxy Type: TOR**, or use **SOCKS5** with host `127.0.0.1`, port `9050`
  (Orbot default)
- Use SSL even over Tor (defense in depth)
- Some networks block Tor exit nodes; SASL EXTERNAL with a client certificate helps
- Tor and `.onion` servers get more time to connect (45 s per proxy step, 60 s in
  total) than a direct connection (10 s)

## Channels

Settings > Connection & Network:

- **Channel Favorites** — manage favorite channels across networks
- **Auto-Join Favorites on Connect**
- **Auto-Rejoin on Kick**
- **Auto-Voice on Join** — for all users, operators/halfops, or IRC ops

## DCC

Settings > Connection & Network > **DCC Settings**:

- **Min Port** / **Max Port** (default 5000-6000) and **DCC Host/IP Override**
- **Getting files (auto)** — Accept / Reject / Don't send
- **File type filters** — Accept / Reject / Don't send lists
- **Auto accept CHAT from** / **Auto accept gets from** — trust levels 1-4
- **Passive DCC**, **Block private/local IPs** (SSRF protection, on by default),
  **Allow DCC by IP**
- **Max. speed on sends (KB/s)** / **Cancel if send speed is above (KB/s)**
- **Download folder**

## WHOIS Idle Format

Settings > Connection & Network:

- **Auto-detect WHOIS idle format** — automatically use `/WHOIS nick nick` on
  Undernet-like networks
- **Use /WHOIS nick nick format** — manual override for better idle results

## Password Security

Settings > Connection & Network (can be combined):

- **Biometric Lock for Passwords** — fingerprint/biometric before showing or
  editing stored passwords
- **PIN Lock for Passwords** — PIN before showing/editing passwords, and as a
  biometric fallback

(App-level lock — App Lock, Lock on Launch/Background, Allow Screenshots, and
encryption-key management — lives under **Settings > Security**.)

## Background & Battery

Settings > Background & Battery:

- **Keep Connection Alive** — maintain the IRC connection in the background
- **Battery Optimization** — shows current status
- **Open Battery Settings** — exclude the app from battery optimization

## Raw Commands & Logging

Settings > Display & UI:

- **Show Raw Commands** — display raw IRC protocol messages
- **Raw Categories** — choose which raw messages appear: Connection,
  Incoming traffic, Outgoing traffic, Server notices, Channel notices,
  User notices, Auth & identity, Debug

## Add-ons & Safe Mode

**Settings > Scripting** is where add-ons live, and each one has its own page:
the permissions it was granted (revocable at any time, effective on the next
call), its feature groups, and its diagnostics — events per minute, slowest
execution, errors, timeouts, IRC sends, network calls and storage used.

**Safe Mode** starts the app with every third-party addon off. Use it when the
app misbehaves and you want to know whether an addon is why. There is also
**Reconnect without raw add-ons** for the narrower case where a raw-modifying
addon is breaking the connection — though the app disables the last registered
one by itself if it notices a connect/drop cycle.

**Export recovery log** produces counters and error messages only — never a
channel name, nick, hostmask, URL or message text — so it is safe to attach to a
bug report.

See [Addon Platform](Addon-Platform) for what each permission allows.

**AI settings now sit directly under Scripting** rather than at the bottom of
the list, where they were easy to miss.

## Backup & Restore

Settings > Backup & Restore:

- Export/import a backup with selectable categories: Networks & Servers,
  App Settings, Encryption Keys, Identity & Connection Profiles,
  Channel Favorites, Channel Notes & Bookmarks, Highlights & Notifications,
  Open Tabs, Message History, Activity Logs
- Backups may contain sensitive data; optional **encryption** is offered
- **Server preset import** pulls network/server presets from the online IRC
  database (`irc.dbase.in.rs`)
