# Netiquette and Safety

A short set of general rules for using AndroidIRCX and IRC in a way that keeps you safe and welcome on the networks you join.

## IRC etiquette

- Read the channel topic and any rules before you post.
- Stay on topic for the channel. Take side conversations elsewhere.
- Do not flood or paste large blocks of text. Use a pastebin and share the link.
- Avoid ALL CAPS and heavy colors or formatting; they read as shouting.
- Do not private-message strangers unsolicited. Ask in-channel first.
- Respect channel operators and their decisions. Ask before running bots or scripts.
- Use `/away` when you step away so people know not to wait on you.

## Staying safe

Do:

- Connect with SSL/TLS and authenticate with SASL (PLAIN, SCRAM-SHA-256, or EXTERNAL client certificate).
- Turn on end-to-end encryption for sensitive DMs and channels, and verify key fingerprints out of band.
- Keep the app updated so you get security fixes.
- Protect the app with App Lock (PIN or biometric).
- Be careful with DCC: a direct transfer can reveal your IP address. Only accept files or chats from people you trust, and scan received files.

Do not:

- Never share passwords or private keys in a channel or over an unencrypted DM.
- Do not click links from people you do not know.
- Do not auto-accept DCC from everyone.
- Do not ignore a key-change warning. An unexpected fingerprint change can mean someone is impersonating your contact.

## Blocking, reporting, and emergencies

- Use **Ignore** and the **Blacklist** to silence abusive users (see [User Management](User-Management)).
- Report abuse to the channel operators or network staff (for example via ChanServ/OperServ or a `/msg` to staff).
- Use the **Kill Switch** to disconnect from everything immediately (and optionally wipe data) if you need to.
- Report app bugs or security issues on [GitHub Issues](https://github.com/AndroidIRCX/AndroidIRCX/issues) or in the `#AndroidIRCX` support channel. Report security vulnerabilities privately through GitHub Security Advisories rather than a public issue.

See also: [Security and Encryption](Security-and-Encryption), [Troubleshooting](Troubleshooting).
