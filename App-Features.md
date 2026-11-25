# App Features

AndroidIRCX includes many convenience features to enhance your IRC experience.

## App Lock

Protect the app with a PIN and/or biometric authentication.

### Setting Up App Lock

1. Settings > Security
2. Turn on a method first:
   - **App Lock with PIN** - set a numeric PIN (at least 4 digits)
   - **App Lock with Biometrics** - fingerprint/biometric (only if enrolled on the device)
3. Enable **App Lock**

PIN and biometric can be enabled together; PIN acts as the fallback if biometric fails.

### Behavior

- **Lock on Launch** - lock when the app is opened
- **Lock on Background** - lock after the app is sent to the background
- **Auto-show Biometric Prompt** - show the fingerprint prompt automatically when the lock screen opens
- **Lock Now** - immediately lock the app

## Sound Notifications

Configure different sounds for IRC events in Settings > Notifications > Sound Settings.

### Global Controls

- **Enable Sounds** - master switch
- **Master Volume**
- **Play in Foreground** / **Play in Background**
- **Sound Scheme** - Classic IRC, Modern, or Silent

### Event Sounds

Each event has its own enable toggle, preview, and optional custom sound. Events are grouped:

| Category | Events |
|----------|--------|
| Messages | Mention, Private Message, Notice, Message Sent |
| Channel Events | User Join, Kick, Got Op, Lost Op |
| Connection | Connected, Disconnected, Error |
| Other | CTCP Request, DCC/Ring, Flood Protection |
| Notify | Notify Online |

Built-in sounds are bundled `.wav` files. By default Mention, Private Message, Disconnected, Connected, DCC/Ring and Notify Online are enabled.

### Custom Sounds

1. Open Sound Settings and tap the folder icon next to an event
2. Pick any audio file from your device
3. Preview it, then confirm to use it for that event

Tap the undo icon to reset an event back to its default sound, or **Reset All to Defaults**.

## Themes

Customize the app's visual appearance.

### Built-in Themes

- **Dark** (default)
- **Light**

### Changing Themes

1. Settings > Appearance > Theme
2. Select a theme (changes apply immediately)

Some themes offer recommended layout/display settings; you can apply the theme only or the theme plus its recommended settings.

### Custom Themes (Theme Editor)

- **+ Create New Theme** / **Edit** / **Delete** custom themes
- Edit every color category: Background, Text, Primary, Secondary, Accent, Status, Borders, Messages, Input, Buttons, Tabs, Modal, User List, Highlights
- Pick colors by hex value or from the built-in swatch grid
- Customize the per-message-type **Message format**
- **Export Current Theme** / **Import Theme** as JSON for sharing

## Layout Options

### Appearance

Settings > Appearance:

- **Tab Position** - Top / Bottom / Left / Right
- **Message Font** - System default, Sans-serif, Sans-serif Medium, Condensed, Serif, Monospace
- **View Mode** - Compact / Comfortable / Spacious
- **Font Size** - Small / Medium / Large / Specified, each with an editable px value
- **Message Spacing** / **Message Padding** (px)
- **Navigation Bar Offset (Android)** - adjust for 3-button navigation
- **Show Header Search** / **Show Message Search Button** / **Show Assistant Button** (off by default; also in Settings > AI) - hold a floating button and drag it to move it; it stays where you leave it

### User List

Settings > Appearance:

- **User List Position** - Left / Right / Top / Bottom
- **User List Size** (px)
- **User List Nick Font Size** (px)
- **Nicklist Tongue Button** - small center handle to open/close the user list (with adjustable size)
- **Reset User List Defaults**

User-status colors (owner/admin/op/halfop/voice) are set in the Theme Editor.

### Message Display

Settings > Display & UI:

- **Show Timestamps** and **Timestamp Display** - Always / Only first in a group / Never
- **Timestamp Format** - 12-hour (AM/PM) / 24-hour
- **Group Messages** - group consecutive messages from the same user
- **Message Text Alignment** - Left / Center / Right / Justify
- **Message Text Direction** - Auto / LTR / RTL
- **Show Encryption Indicators** / **Show Typing Indicators**
- **Notice Routing** and **WHOIS Display** targets
- **Show Raw Commands** (with per-category filtering)

### Input Area

Settings > Display & UI:

- **Show Send Button**
- **Show Color Picker Button** - mIRC color picker next to the input
- **Enter Key Behavior** - Send message / New line
- **Keyboard Avoiding** and keyboard behavior/offset options

## Message Formatting

AndroidIRCX renders standard mIRC / IRCv3 control codes: **bold**, *italic*, underline, strikethrough, reverse (swap fg/bg), color, and reset.

Insert color codes with the color picker button (**mIRC Colors**) next to the message input. It offers foreground and background selection from the standard 16-color palette plus the extended 16-98 palette.

### Colors (standard palette)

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

Codes 16-98 map to the extended IRC color palette.

## Customization

### Command Aliases

Create short aliases for commands in Settings > Commands > Command Aliases:

1. Enter an **Alias Name (without /)**, e.g. `j`
2. Enter the **Alias Command**, e.g. `/join {channel}`
3. Tap **Add Alias**

### Custom Commands

Settings > Commands > Custom Commands - save command templates with `{param1}`, `{channel}`, `{nick}` placeholders, e.g. `/msg {channel} Hello {param1}`.

### Command History

Settings > Commands > Command History - review, delete individual entries, or clear all recent commands.

### Auto-Join Channels

Automatically join channels on connect:

1. Network Settings > [Your Network]
2. **Auto-Join Channels**
3. Add channel names (comma-separated), e.g. `#channel1, #channel2`

## Backup and Restore

Open the **Backup & Restore** screen.

### Create a Backup

1. Choose a **Quick Preset** (All Data / Settings Only / Minimal / Clear All) or toggle individual options:
   - Networks & Servers
   - App Settings
   - Encryption Keys
   - Identity & Connection Profiles
   - Channel Favorites
   - Channel Notes & Bookmarks
   - Highlights & Notifications
   - Open Tabs
   - Message History
   - Activity Logs
2. Tap **Generate Backup**
3. If the backup contains sensitive data (passwords, tokens, keys) you can optionally protect it with a password (**Encrypt & Export**)
4. **Copy to Clipboard** or **Save to File**

### Restore

1. **Restore from Backup**
2. **Load from File** (or paste the backup JSON)
3. Enter the password if the backup is encrypted
4. Confirm - this overwrites existing data, then restart the app

A restore never brings back, whatever the file contains:

- **Purchases and subscriptions** — they are checked with Google Play again instead.
- **Permissions you gave addons**, and folders you let them use — grant them again on this phone.
- **AI consent and the channels AI may read** — decisions made on behalf of the people in those channels stay on the device where you made them.
- **AI provider keys and addon secrets** — they are never in a backup to begin with.

Scripts come back **switched off**; turn on the ones you want. A backup somebody else sends you can therefore set up networks and settings, but cannot switch on code, buy you features, or give anything permissions.

> Note: message history and activity logs are stored locally on the device and can be included in a backup. There is no cloud sync; backups are local files you manage yourself.

## Shortcuts and Gestures

### Gestures

Settings > Display & UI:

- **Swipe Behavior**:
  - *Off* (default)
  - *Switch tabs* - swipe left/right to move to the next/previous tab
  - *Show/hide panels* - swipe right for the tabs panel, swipe left for the nicklist
- **Switch tabs on channel list scroll** (with an **Invert scroll & swipe direction** option)
- **Nicklist tongue** handle to slide the user list open/closed

### Touch Actions

- **Long-press a message** - select it. With one message selected the bar
  offers **Reply** and **React** (on servers with IRCv3 message tags and message
  IDs, see [Connecting](Connecting)):
  - **Reply** shows "Replying to *nick*" above the input; your next message in
    that tab is sent as a reply. Tap **✕** to cancel. A reply in the chat shows
    the start of the message it answers.
  - **React** shows six quick reactions: the ones you used most recently, then
    👍 ❤️ 😂 😮 😢 🙏. **+** opens the Android emoji picker (every emoji, with
    categories, recently used and skin tones) for any other reaction. Reactions
    appear under the message; tap one to add yours or take it back. A reaction is
    one emoji or a short text of up to 32 bytes.
- **Long-press a nick** - open the user menu
- **Tap a link** - open it (optionally after a confirmation prompt, see **Confirm Before Opening Links**)

### Keyboard Shortcuts

With a hardware keyboard (Android):

- `Ctrl+Tab` - Next tab
- `Ctrl+Shift+Tab` - Previous tab
- `Ctrl+N` - Add channel / network
- `Ctrl+S` - Open settings
- `Ctrl+Shift+K` - Activate kill switch (panic)

## AI

Optional, and bring-your-own-key: the app ships no model and sells no AI
subscription. Add a provider key or point it at a model on your own network,
and you get AI in scripts, script generation from a description, an assistant
that knows your session, and MCP in both directions.

See [AI](AI) and [MCP](MCP).
