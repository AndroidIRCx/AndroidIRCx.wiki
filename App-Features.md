# App Features

AndroidIRCX includes many convenience features to enhance your IRC experience.

## App Lock

Protect your IRC data with PIN or biometric authentication.

### Setting Up App Lock

1. Settings > Security > App Lock
2. Enable "Require Authentication"
3. Choose method:
   - **PIN** - 4-8 digit code
   - **Pattern** - Draw pattern
   - **Biometric** - Fingerprint/Face ID (if available)

### Behavior

- Lock appears when app resumes from background
- Set "Lock timeout" to delay after app switch (0-60 minutes)
- Emergency unlock available with backup code

## Sound Notifications

Configure different sounds for IRC events.

### Sound Types

Configure in Settings > Notifications > Sounds:

| Event | Default | Description |
|-------|---------|-------------|
| Private Message | "Pop" | New private message |
| Channel Message | "Click" | Channel messages (can be disabled) |
| Highlight | "Ding" | Your nick mentioned |
| Join/Part | None | User joins/parts |
| Notice | "Tap" | IRC notices received |
| Disconnected | "Alert" | Network disconnection |

### Custom Sounds

Use your own sounds:
1. Place MP3/OGG files in `AndroidIRCX/sounds/`
2. Settings > Notifications > Custom Sounds
3. Select file for each event type

## Themes

Customize the app's visual appearance.

### Built-in Themes

- **Dark** (default) - Black background, easy on eyes
- **Light** - White background, good for daylight
- **IRcap** - Classic IRcap mIRC colors

### Changing Themes

1. Settings > Appearance > Theme
2. Select theme
3. Changes apply immediately

### Custom Colors

Override specific colors:
1. Settings > Appearance > Custom Colors
2. Change:
   - Background color
   - Text color
   - Nick colors
   - Timestamp color
   - Link color

## Layout Options

### Message Display

Settings > Appearance > Messages:

- **Timestamps** - Show/hide message times
- **Date format** - 12h/24h, date style
- **Nick colors** - Assign colors to nicks
- **Show hostmasks** - Show full user@host
- **Font size** - Small/Medium/Large
- **Message grouping** - Group consecutive messages

### User List

Settings > Appearance > User List:

- **Position** - Left/Right side
- **Width** - Compact/Normal/Wide
- **Show icons** - Voice/op icons
- **Sort by** - Nick/Status/Join time
- **Color by** - Mode/Activity/None

### Input Area

Settings > Appearance > Input:

- **Style** - Classic/Modern/Compact
- **Show formatting buttons** - Bold/italic/color
- **Show send button** - Always/When typing/Hide
- **Autocorrect** - Enable/disable spell check
- **Suggestions** - Show nick suggestions

## Message Formatting

Use mIRC formatting codes:

- `Ctrl+B` - **Bold**
- `Ctrl+I` - *Italic*
- `Ctrl+U` - Underline
- `Ctrl+K` - Color (then 1-2 digit color code)
- `Ctrl+O` - Reset formatting

Or use the formatting toolbar above the input field.

### Colors

| Code | Color | Code | Color |
|------|-------|------|-------|
| 00 | White | 08 | Yellow |
| 01 | Black | 09 | Light Green |
| 02 | Navy | 10 | Cyan |
| 03 | Green | 11 | Light Cyan |
| 04 | Red | 12 | Light Blue |
| 05 | Maroon | 13 | Pink |
| 06 | Purple | 14 | Grey |
| 07 | Orange | 15 | Light Grey |

## Customization

### Command Aliases

Create shortcuts for long commands:

1. Settings > Customization > Aliases
2. Tap "+ Add"
3. Example:
   - Alias: `opme`
   - Command: `msg ChanServ OP #channel $me`

### Auto-Commands

Run commands automatically:

1. Settings > Customization > Auto-Commands
2. Tap "+ Add"
3. Set:
   - When: On Connect / On Join / On Nick Change
   - Target: Network or Channel
   - Command: Command to run

Example auto-commands:
```
On Connect: /msg NickServ identify password
On Join #help: /msg ChanServ OP #help
```

### Startup Channels

Automatically join channels on connect:
1. Network Settings > [Your Network]
2. "Startup Channels"
3. Add channel names (comma-separated)

## Backup and Restore

### Local Backup

Backup settings and logs:
1. Settings > Backup & Restore > Create Backup
2. Choose what to include:
   - Server settings
   - User settings
   - Logs
   - Aliases
   - Blacklists
3. Save to file

### Restore

1. Settings > Backup & Restore > Restore
2. Select backup file
3. Choose what to restore

### Cloud Backup

Link to cloud storage:
- Google Drive
- Dropbox
- Nextcloud

Settings > Backup & Restore > Cloud Sync

## Log Management

### Log Storage

Settings > Logs & Storage:

- **Enable logging** - Save conversations
- **Log location** - Where logs are stored
- **Log format** - Plain text/HTML
- **Retention** - Keep logs for X days (0 = forever)

### Viewing Logs

- Long-press channel/query → "View Logs"
- Or Settings > Logs & Storage > Browse Logs

### Export Logs

Export specific conversations:
1. Open channel/query
2. Menu → Export Logs
3. Choose format and date range

## Shortcuts and Gestures

### Navigation

- **Swipe left/right** - Switch channels
- **Long-press tab** - Close/leave
- **Double-tap message** - Quote/reply
- **Swipe down** - Refresh/disconnect menu

### Quick Actions

- **Tap nick** - Insert nick in input
- **Long-press nick** - User menu
- **Tap link** - Open in browser
- **Long-press link** - Copy/share

### Keyboard Shortcuts

With hardware keyboard:

- `Tab` - Nick completion
- `Ctrl+Tab` / `Ctrl+Shift+Tab` - Next/prev channel
- `Ctrl+L` - Clear screen
- `Ctrl+N` - New network
- `Ctrl+W` - Close current
- `Ctrl+K` - Insert color code
- `Ctrl+B/I/U` - Formatting
- `↑/↓` - Scroll through input history
