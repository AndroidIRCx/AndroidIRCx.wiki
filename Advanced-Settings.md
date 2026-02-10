# Advanced Settings

This guide covers advanced configuration options in AndroidIRCX.

## Network Configuration

### Custom Server Ports

Most networks use standard ports, but you can customize:

| Port | Description |
|------|-------------|
| 6667 | Standard IRC (plaintext) |
| 6668-6669 | Alternate IRC ports |
| 6697 | Standard IRC SSL/TLS |
| 9999 | Alternate SSL port |
| 194 | Standard IRC (privileged) |

Enter custom port when adding a server: `irc.example.com:6667`

### Server Password

Some servers require a connection password:
1. Add/Edit network
2. Enter password in "Server Password"
3. This is different from NickServ password

### Custom User Info

Configure your IRC identity:
1. Settings > Network Settings > User Information
2. Set:
   - **Real Name** - Displayed in WHOIS
   - **Ident** - Username shown in hostmask
   - **Quit Message** - Shown when you quit

### Alternative Nicks

If your preferred nick is taken:
1. Network Settings > Alternative Nicks
2. Enter comma-separated list: `John_, John__, Guest123`
3. App tries each in order

## Connection Options

### Reconnection Settings

Settings > Network Settings > Reconnection:

- **Auto-reconnect** - Reconnect on disconnect
- **Retry attempts** - Number of tries (0 = infinite)
- **Retry delay** - Seconds between attempts
- **Exponential backoff** - Increase delay each try

### Connection Timeout

- **Ping timeout** - How long to wait for server ping
- **Connect timeout** - How long to wait for connection
- **Keep-alive** - Send pings to prevent timeout

### Multiple Servers

Configure backup servers:
1. Network Settings > Server List
2. Add multiple servers
3. App tries next if first fails

## Proxy Settings

### Using a Proxy

Route IRC through SOCKS/HTTP proxy:

1. Settings > Advanced > Proxy Settings
2. Select type:
   - **SOCKS4** / **SOCKS5** - Most common
   - **HTTP Proxy** - For corporate networks
   - **HTTPS Proxy** - Encrypted proxy
3. Enter:
   - Proxy hostname/IP
   - Port
   - Username/Password (if required)

### Tor Support

Connect via Tor for anonymity:

1. Install Orbot (Tor for Android)
2. Settings > Advanced > Proxy > Tor
3. Or:
   - Proxy Type: SOCKS5
   - Host: `127.0.0.1`
   - Port: `9050` (Orbot default)

**Tor Tips:**
- Use SSL even with Tor (defense in depth)
- Some networks block Tor exit nodes
- Consider using SASL EXTERNAL with certificates
- May need to enable "DNS through proxy"

### DNS Through Proxy

Resolve hostnames via proxy:
- Enable: Settings > Advanced > DNS Through Proxy
- Prevents DNS leaks
- Required for Tor
- May be slower

## Performance Settings

### Buffer Management

Control memory usage:

Settings > Advanced > Buffers:

- **Max buffer size** - Lines to keep per channel (default: 1000)
- **Scrollback** - Lines to load when opening (default: 100)
- **Auto-trim** - Automatically remove old lines
- **Trim threshold** - When to start trimming

### Connection Pooling

For multiple networks:
- **Shared connection pool** - Reuse sockets
- **Max connections** - Limit simultaneous connections
- **Connection timeout** - Close idle connections

### Graphics Performance

Settings > Advanced > Graphics:

- **Hardware acceleration** - Use GPU for rendering
- **60 FPS mode** - Smoother scrolling (uses more battery)
- **Reduced animations** - For older devices
- **Web link previews** - Disable to save data

## Logging and Debug

### Debug Logging

Enable for troubleshooting:

1. Settings > Advanced > Debug
2. Enable:
   - **IRC protocol logging** - Log raw IRC traffic
   - **App debug logging** - Log internal events
   - **Crash reporting** - Auto-send crash reports

### Log Locations

- IRC logs: Settings > Logs & Storage > Open Folder
- Debug logs: `/Android/data/.../files/logs/debug/`

### Export Debug Info

Share diagnostic info:
1. Settings > Advanced > Debug > Export Debug Info
2. Includes:
   - App version
   - Device info
   - Recent logs
   - Network config (with passwords hidden)

## Experimental Features

Access via: Settings > Advanced > Experimental

⚠️ May be unstable or change in future versions

### Available Experiments

| Feature | Description |
|---------|-------------|
| IRCv3 Tag Support | Display message tags |
| Extended-Join | Show account info on joins |
| Account-Tag | Show account in messages |
| Batch Support | Group related messages |
| Message Splitting | Auto-split long messages |
| Multiline Editing | Type multiple lines at once |
| Background Image | Custom chat background |

### Enabling Experiments

1. Go to Experimental section
2. Toggle features on/off
3. Restart app to apply some changes

## Data Usage

### Mobile Data Settings

Settings > Advanced > Data Usage:

- **Wi-Fi only** - Don't use mobile data
- **Low data mode** - Reduce traffic
- **Image auto-load** - Disable on mobile
- **DCC on Wi-Fi only** - Prevent large transfers on data
- **Compress traffic** - Enable compression

### Data Saver Mode

One-ticket data reduction:
1. Settings > Advanced > Data Saver
2. Enables:
   - No auto-image load
   - No link previews
   - Reduced logging
   - Compressed traffic
   - Limited history loading

## Security Settings

### Certificate Pinning

Verify specific server certificates:
1. Settings > Security > Certificate Pinning
2. Add certificate fingerprints
3. App rejects connections with different certs

### Password Storage

Choose how passwords are stored:
- **Android Keystore** (recommended) - Encrypted, hardware-backed
- **Encrypted preferences** - Encrypted, software-backed
- **Plain text** (not recommended)

### Clipboard Settings

Control clipboard access:
- **Clear on minimize** - Clear sensitive data
- **Disable copy password** - Prevent copying passwords
- **URL masking** - Hide URLs when copied

## Import/Export

### Import from Other Clients

Import settings from:
- AndroIRC
- AndChat
- HoloIRC
- IRCCloud (export)

Settings > Backup & Restore > Import

### Export Configuration

Backup everything:
Settings > Backup & Restore > Export > Full Config

Creates file with:
- All network settings
- User preferences
- Aliases and scripts
- Blacklists and ignores

## Command-Line Parameters

For automation/debugging, you can launch with:

```
# Auto-connect to network
am start -n com.androidircx/.MainActivity --es connect "NetworkName"

# Open specific channel
am start -n com.androidircx/.MainActivity --es channel "#channel"

# Import config
am start -n com.androidircx/.MainActivity --es import "/path/to/config.json"
```

(Requires ADB shell access)
