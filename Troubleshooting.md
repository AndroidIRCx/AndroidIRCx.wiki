# Troubleshooting

## Connection Issues

### Can't Connect to Server

Symptoms: Connection timeout, "Unable to connect"

The error shown names the actual cause (refused port, unknown host,
certificate problem) as soon as it happens.

Solutions:
- Check your internet connection
- Verify server address is correct
- Try different port (6667 for non-SSL, 6697 for SSL)
- Disable VPN/proxy temporarily
- Check if firewall is blocking IRC ports
- Try connecting via mobile data instead of WiFi

### Disconnects Frequently

Symptoms: Random disconnections, "Connection lost"

Solutions:
- Enable auto-reconnect: Settings > Connection & Network > Auto-Reconnect
- Adjust auto-reconnect delays: Settings > Connection & Network > Auto-Reconnect
- Check network stability
- Try different server in same network
- Review lag settings: Settings > Connection & Network > Connection Quality

### SSL/TLS Errors

Symptoms: "SSL handshake failed", "Certificate error"

Solutions:
- Verify server supports SSL on that port (usually 6697)
- Try disabling "Verify SSL Certificate" in network settings
- Update to latest app version
- Check server certificate validity

## Authentication Problems

### Nickname Already in Use

Symptoms: "Nickname is already in use"

Solutions:
- Try alternate nickname
- Wait a few minutes (old session timeout)
- Use /msg NickServ GHOST YourNick password
- Change nickname: dropdown (menu) > Choose Network > Edit > Nickname

### NickServ Won't Identify

Symptoms: "Password incorrect", Not identified

Solutions:
- Verify password is correct
- Wait for NickServ notice before identifying
- Manually identify: /msg NickServ IDENTIFY password
- Check if account is suspended

### SASL Authentication Failed

Symptoms: "SASL authentication failed"

Solutions:
- Verify SASL username and password
- Check if SASL is enabled on server
- Try plain authentication method
- Ensure nickname matches SASL account

## Message Issues

### Messages Not Sending

Symptoms: Message appears locally but others don't see it

Solutions:
- Check if you're still connected
- Verify you're not banned/quieted
- Check channel modes (+m moderated)
- Ensure you have voice (+v) if channel is moderated

### Message Cut Off for Others

Symptoms: you see your whole message, others only its beginning

Since 1.10.11 long messages are split (or sent as one multiline message), so
this should not happen with text you type. A raw line (`/raw`, `/quote`, a
script) that is too long is still shortened by the server; the app says so in
the server tab.

### No Reply or React Button

Symptoms: selecting a message shows only Copy and Cancel

Reply and React need IRCv3 `message-tags` and message IDs from the server.
Check **IRCv3 Info** for `message-tags` and `echo-message`. On servers without
them nobody else could see a reply or a reaction, so the buttons are hidden.

### Keyboard Covers Input

Symptoms: Keyboard overlaps the message input

Solutions:
- Go to Settings > Display & UI > Keyboard Avoiding
- Android: try Behavior = Height (default) or Padding
- iOS: try Behavior = Padding or Position
- Adjust Keyboard Vertical Offset (for example 16-48)
- Android: toggle "Android Bottom Safe Area" for fullscreen vs. inset

### Can't See Messages

Symptoms: Channel appears empty, no messages visible

Solutions:
- Check Settings > Display & UI > Show Raw Commands
- Verify filters in Settings > Messages & History
- Restart app to reload message history
- Check if user is ignored

### Encrypted Messages Show as Gibberish

Symptoms: Messages display as random characters

Solutions:
- Exchange encryption keys with sender
- Request key: /requestkey TheirNick
- Verify E2EE is enabled
- Check Key Management in Settings

### Text Looks Garbled (wrong accents/Cyrillic/Asian)

Symptoms: Accented letters, Cyrillic, or Asian characters show as boxes or wrong symbols (this is an encoding problem, not encryption)

Solutions:
- Set the network's character set: Network Settings > Text Encoding (for example Windows-1251 for Cyrillic, Shift_JIS for Japanese)
- Turn on "Prefer UTF-8 (fallback to encoding)" so modern UTF-8 still reads correctly
- Or set a global default: Settings > Connection > Default Text Encoding
- Encoding changes apply on the next reconnect

## Channel Problems

### Can't Join Channel

Symptoms: "Cannot join channel", Error 473-475

Solutions:
- +i (Invite-only): Ask operator for invite
- +k (Key required): Join with password: /join #channel password
- +l (User limit): Wait for space
- +b (Banned): Ask operator to unban you

### Can't Send Messages in Channel

Symptoms: Message rejected, channel is quiet

Solutions:
- Check if channel is moderated (+m)
- Ask operator for voice (+v)
- Check if you're banned or quieted
- Verify you're still in the channel

### Channel Won't Stay Open

Symptoms: Channel tab closes automatically

Solutions:
- Add it to auto-join: dropdown (menu) > Choose Network > Edit > Auto-Join Channels
- Rejoin channel manually
- Check network connection

## App Performance

### App is Slow/Laggy

Solutions:
- Clear message history cache
- Reduce message batch size: Settings > Performance
- Disable animated emojis/GIFs
- Close unused tabs
- Restart app

### High Battery Usage

Solutions:
- Disable background service
- Reduce notification frequency
- Use WiFi instead of mobile data
- Enable battery optimization

### App Crashes

Solutions:
- Update to latest version
- Clear app cache and data
- Restart device
- Report crash with logs to developers

## Notification Issues

### Not Receiving Notifications

Solutions:
- Check notification permissions
- Verify Settings > Notifications > Enabled
- Disable battery optimization for app
- Check Do Not Disturb is off
- Re-enable background service

### Too Many Notifications

Solutions:
- Adjust notification filters
- Enable "Highlights only" mode
- Mute specific channels
- Set quiet hours

## Media/File Issues

### Can't Send Media

Symptoms: Attachment button missing/disabled

Solutions:
- Verify E2EE is enabled for channel/DM
- Enable media feature in Settings
- Exchange encryption keys first
- Check file size (max 50MB)

### Media Won't Download

Solutions:
- Check internet connection
- Enable auto-download: Settings > Media > Auto-Download Media
- Verify storage permission
- Clear media cache

### Media Appears Encrypted

Solutions:
- Request decryption key from sender
- Verify E2EE key exchange
- Check Settings > Security > Manage Encryption Keys

## Account & Settings

### Lost PIN/Password

Solutions:
- Use biometric unlock if enabled
- Settings > Security > Reset PIN
- Backup/restore may help
- Last resort: Clear app data (loses all data)

### Settings Not Saving

Solutions:
- Check storage permission
- Verify storage space available
- Restart app
- Clear app cache

### Backup/Restore Failed

Solutions:
- Verify file integrity
- Check storage permission
- Use latest backup file
- Try export/import individually

## AI and MCP Issues

### "Consent required" / nothing happens when I ask

Symptoms: every AI call fails immediately, nothing is sent

Solution:
- Settings > AI > Privacy > turn on **Allow sending messages to a provider**
- This is deliberate: until you agree, nothing leaves the device
- Local providers (Ollama, LM Studio) never need this

### "AI is not enabled for #channel"

Symptoms: `/summarize` or the assistant refuses one channel but works elsewhere

Solution:
- AI is off per channel until you enable it. Settings > AI > Privacy shows the
  channels AI may read, with a Revoke button for each
- `/ai` and script generation are unaffected — they carry only your own words

### My API key is rejected

Symptoms: "The API key was rejected by the provider"

Solutions:
- Check you created a **developer API key**, not a chat subscription login.
  A Claude Pro/Max or ChatGPT Plus subscription cannot be used here at all
- Check the account has credit or an active free tier
- Re-copy the key; a trailing space is enough to break it
- Use **Test** on the provider — it validates the key without spending tokens

### "Could not reach the provider"

Symptoms: network error on Test

Solutions:
- Check the base URL, including whether it needs `/v1` on the end
- For a local model, check the phone and the computer are on the same network
  and use the computer's LAN address, not `localhost`
- Check the model server is actually listening on that port

### No models in the list

Symptoms: "Load models from provider" returns nothing

Solutions:
- The key may be valid but have no model access yet — check the provider's console
- Type the model name by hand instead; the list is a convenience, not a requirement

### The assistant only talks, never acts

Symptoms: it answers questions but never offers to send or join

Solutions:
- The model may not support tool calling. Try another model from the same
  provider — reasoning-focused models often do not support it
- Scripting AI and script generation still work, since they need no tools

### The assistant keeps asking permission for everything

This is intended for anything that changes something — sending, joining,
leaving. Reading is never asked about.

For MCP tools specifically, every remote tool asks by default. If you trust a
server, turn on **Trust this server** on its entry and the app will honour the
server's own read-only marks.

### The assistant reports no tools from my MCP server

Symptoms: the server is listed and switched on, but the assistant says it has
no tools, and nothing on screen says why

Solution (1.10.1 and later): open the server's entry and tap **Test**. It
connects immediately and reports either the number of tools or the reason it
failed. A server that does
not answer is skipped rather than treated as an error, so until you test it,
"cannot connect" and "offers nothing" look the same.

What it usually turns out to be:
- **`https://` where the server is plain `http`.** A server on your phone or
  your network almost never has a TLS certificate. Remove the entry and add it
  again with `http://`; the address cannot be edited in place
- **The wrong path.** Keep the path the server actually serves, usually `/sse`
  or `/mcp`. Opening the address in the phone's browser tells you: a line
  starting `event: endpoint` means `/sse`
- **The server is not running**, or is listening on a different port
- **It wants a token** and the entry has none
- **"CLEARTEXT communication to ... not permitted by network security policy".**
  This one is not your configuration: published builds up to 1.10.0 refused
  plain `http` to every address, `127.0.0.1` included. Update to 1.10.1. The
  same block also stopped a *Local / LAN* AI provider over `http` from working
  in a published build, so if Ollama or LM Studio never answered there either,
  this was why

You do not need to know which transport your server speaks. Since 1.10.1 the
app tries both network transports and uses whichever answers. On 1.10.0 and
earlier only Streamable HTTP was tried, so a server serving `/sse` never
connected and looked exactly like a server with no tools.

### My MCP client cannot connect to the app

Symptoms: connection refused, or nothing listed

Solutions:
- The app's MCP server is off by default. Settings > AI > Let other agents use this app
- To reach it from another machine, set **Who can reach it** to *My network*
  (or *Every connection*) and use the phone's address, not `127.0.0.1`. The
  app shows the full address once the server is running
- Use the full path: `http://<address>:8765/mcp`
- Send the access token shown in the app as a bearer token
- Both phone and computer must be on the same network

### The remote assistant can read but not send

That is the default. Turn on **Allow actions** in the same section. Note that
the switch is locked while the server is running — stop it, flip it, start again.

### Can I run an MCP server on the phone itself?

Yes, over HTTP. Run it in Termux and add it with the address
`http://127.0.0.1:<port>`. The stdio transport, where the client launches the
server as a program, is not available — an Android phone has no `npx` or
`python` and cannot run programs from app storage.

### I don't want AI at all

Nothing runs unless you configure a provider. The script editor's
**Generate with AI** button only appears once one exists. The master
**Enable AI** switch at the top of Settings > AI stops everything immediately.

## Still Need Help?

### Get Support

- Join #AndroidIRCX on irc.dbase.in.rs
- Email: support@androidircx.com
- GitHub Issues: https://github.com/AndroidIRCx/AndroidIRCx/issues

### Gather Information

Before reporting, collect:
- App version
- Android version
- Device model
- Error message/screenshot
- Steps to reproduce

Enable Debug Logging:
Settings > Development > Enable Console Logging (debug builds only)
Send logs with your report.
