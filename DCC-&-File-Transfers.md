# DCC & File Transfers

AndroidIRCX supports DCC (Direct Client-to-Client) connections for file transfers and direct chat.

## What is DCC?

DCC creates a direct connection between two IRC clients, bypassing the IRC server for:
- **DCC SEND** - File transfers
- **DCC CHAT** - Direct private chat
- **DCC RESUME** - Resume interrupted transfers

## DCC Chat

Start a direct chat session with another user.

### Sending DCC Chat Request

```
/dcc chat nickname
```

Or via context menu:
1. Long-press user's nick
2. Select "DCC Chat"

### Accepting DCC Chat

When someone sends you a DCC chat:
1. Notification appears
2. Tap "Accept" to open direct chat window
3. Or "Decline" to reject

### DCC Chat Window

- Messages go directly between clients
- Bypasses IRC server
- Connection may fail behind NAT/firewall

## DCC File Transfers

### Sending Files

**Method 1 - Command:**
```
/dcc send nickname /path/to/file
```

**Method 2 - Context Menu:**
1. Long-press user's nick
2. Select "Send File"
3. Choose file from device

**Method 3 - Attachment Button:**
1. Tap paperclip in message input
2. Select "DCC File"
3. Choose file

### File Size Limits

- **No built-in limit** - depends on device storage
- Large files may be slow on mobile connections
- Consider using external services for files > 50MB

### Accepting File Transfers

When someone sends you a file:
1. Notification appears with file info (name, size, sender)
2. Options:
   - **Accept** - Download file
   - **Decline** - Reject transfer
   - **Save Location** - Choose where to save

### Transfer Progress

View active transfers:
- Swipe to "Transfers" tab in main interface
- Shows: filename, progress %, speed, time remaining
- Tap to cancel ongoing transfer

### Resume Transfers

If a transfer is interrupted:
1. Sender re-initiates DCC SEND
2. App detects partial file
3. Offers to resume from where it stopped

### Transfer History

View completed transfers:
- Settings > Logs & Storage > Transfer History
- Shows: date, filename, size, sender, status
- Tap to open file location

## DCC Settings

### Auto-Accept

Configure automatic acceptance:

1. Settings > DCC & File Transfers
2. **Auto-Accept From:**
   - Nobody (default)
   - Friends only
   - Registered users
   - Everyone

### Download Location

Set default save directory:
1. Settings > DCC & File Transfers > Download Location
2. Choose folder (default: `/sdcard/Android/data/.../files/DCC/`)

### Bandwidth Limits

Limit transfer speed:
1. Settings > DCC & File Transfers > Bandwidth Limit
2. Set max KB/s (0 = unlimited)

## DCC Technical Details

### How DCC Works

1. Initiator sends CTCP DCC message via IRC
2. Message contains: IP address, port, filename, size
3. Receiver connects directly to initiator's IP
4. Data transfers directly between clients

### NAT/Firewall Issues

DCC may fail if:
- You're behind NAT without port forwarding
- Firewall blocks incoming connections
- Mobile carrier uses CGNAT

**Solutions:**
- Use UPnP (if router supports)
- Manually forward ports (advanced)
- Use reverse DCC (receiver initiates connection)

### Reverse DCC

For when sender is behind firewall:

```
/dcc send -r nickname file  # Sender uses reverse
/dcc get nickname file       # Receiver initiates
```

## DCC Commands Summary

| Command | Description |
|---------|-------------|
| `/dcc chat <nick>` | Start DCC chat |
| `/dcc send <nick> <file>` | Send file |
| `/dcc send -r <nick> <file>` | Send (reverse) |
| `/dcc get <nick> <file>` | Accept/retrieve file |
| `/dcc close <nick>` | Close DCC connection |
| `/dcc list` | Show active transfers |

## Security Considerations

⚠️ **DCC transfers are direct connections - be cautious:**

- Only accept files from trusted users
- Scan downloaded files with antivirus
- Auto-accept can be dangerous - use carefully
- DCC reveals your IP address to the other party
- Consider using VPN for privacy

## Troubleshooting

| Issue | Solution |
|-------|----------|
| "Connection refused" | Check firewall, try reverse DCC |
| "Timeout" | Check if sender still online, check NAT |
| Transfer stalls | Check connection, try resume |
| Can't receive | Ensure storage permissions granted |
| Wrong IP shown | Check Settings > DCC > External IP |
