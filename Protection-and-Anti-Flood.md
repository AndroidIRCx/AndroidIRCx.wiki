# Protection and Anti-Flood

AndroidIRCX includes automated defenses that ignore, block, or punish spammers, flooders, and people attacking your channels, so you don't have to react by hand. Find them under **Settings > Protection**, split into two tabs: **Anti-Spam** and **Flood / DOS**.

## Spam and private messages (Anti-Spam tab)

- **Anti-spam on private messages** - Filters unwanted private messages. Choose *When open* (only filter PMs from windows you didn't open) or *Always*.
- **Spam keywords list** - Your list of words or wildcard patterns that mark a message as spam. You can add, edit, remove, and even attach mIRC colors to entries.
- **Anti-spam on channels** - Extends spam filtering to channel messages, not just private ones.
- **No spam on quits** - Suppresses spammy quit messages so mass-quit floods don't clutter your view.
- **Logging in SPAM.log** - Records caught spam to a log file. Use **Check SPAM.log** to view it and **Delete SPAM.log** to clear it.

## Flood protection (Flood / DOS tab)

- **CTCP Flood & various** - Blocks rapid bursts of CTCP requests (like repeated VERSION/PING pokes) used to lag or annoy you.
- **Text Flood** - Blocks a single user firing many text lines at you in a few seconds.
- **DCC flood** - Blocks floods of DCC (file/chat) offers.
- **Query flood** - Blocks someone spamming you with repeated private-message windows.
- **Exclude protections on** - A space-separated list of tokens (e.g. `CTCP SLOTS MP3 SOUND`) that should be let through even when protections are on.

## Channel attack defenses

- **Anti deop/ban/kick** - Watches for attackers trying to remove your ops, ban, or kick you, and reacts to defend the channel.
- **Using Chanserv** - When anti-deop is on, uses the network's ChanServ service to restore modes instead of doing it directly.
- **Block Tsunamis** - Stops "tsunami" attacks: messages of repeated or garbage characters meant to flood the channel.
- **Text Flood Net** - Network-wide text-flood detection, catching floods spread across multiple targets rather than a single window.
- **D.O.S. attacks** - Detects denial-of-service style attack patterns aimed at disrupting your client or channel.

## Enforcement

- **Enforce with /silence** - Applies the server-side `/silence` command so blocked users can't reach you at all.
- **IRCop auto action** - If you're an IRC operator, automatically punish detected spam/flood. Pick *None*, *BAN*, *KILL*, *KLINE*, or *GLINE*.
- **IRCop reason** - The reason text attached to that automatic action (default: *Auto protection: spam/flood*).
- **IRCop duration** - How long a KLINE/GLINE lasts, if the server supports it (e.g. `1h`).
- **Information about protections** - A short in-app note explaining that protections ignore spam/flood users and can trigger IRCop actions.

## Ban masks and kick reasons

- **Default Ban Type** - The mask style used when you ban someone, from `0` (`*!user@host`) through `11` (`*!ident@*`). Lower numbers ban a specific person; higher/wildcard numbers ban a whole host or domain.
- **Predefined Kick/Ban Reasons** - Your reusable list of reasons to pick from when kicking or banning. Editable, with a *Reset to Defaults* option.
- **Show Ban Mask Preview** - Displays the exact ban mask before it's applied, so you can confirm you're banning the right people.
- **Always Confirm Kick/Ban** - Shows a reason dialog for every kick/ban action instead of acting instantly.

See also: [Netiquette and Safety](Netiquette-and-Safety), [User Management](User-Management).
