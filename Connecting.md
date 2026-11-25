# Connecting

This page covers how to connect and manage multiple networks.

## Connect to a network

When disconnected:

1. Tap the network name in the header, or
2. Open the dropdown menu and choose "Connect to Default".

From the networks list:

1. Open the dropdown menu.
2. Choose "Choose Network".
3. Tap the network name to connect.

## Connect to multiple networks

When already connected:

1. Open the dropdown menu.
2. Choose "Connect Another Network".
3. Select a second network or server.

## Connection flow

AndroidIRCX uses standard IRCv3 negotiation:

- CAP LS 302
- CAP REQ for supported capabilities
- SASL if enabled
- CAP END
- NICK/USER registration

## Authentication

Most networks let you log in to your registered account so you keep your nick and channel access. AndroidIRCX supports SASL, NickServ, client certificates, and a couple of network-specific logins, and tries them in a sensible order automatically. Identity, SASL, and the client certificate are set in a network's **Network Settings**; the NickServ password lives on the **Identity Profile**.

### SASL (recommended)
In **Network Settings > SASL Authentication**:

- **SASL Mechanism** - `PLAIN` (account + password) or `SCRAM-SHA-256` (challenge-response; your password is never sent over the network).
- **SASL Account** - your account name on the network.
- **SASL Password** - your account password.

SASL runs during the connection handshake, and only if the server advertises SASL.

### NickServ auto-identify (fallback)
If you do not use SASL (or the server does not support it), set a **NickServ Password** on the identity the network uses (**Settings > Identity Profiles**, or "Manage Identity Profiles" from Network Settings). After connecting, the app automatically sends `IDENTIFY` to NickServ for you.

### Client certificate (SASL EXTERNAL)
In **Network Settings > SASL EXTERNAL (Client Certificate)** you can **Generate New**, **Select Existing**, or paste a PEM certificate. When one is set, the app logs in with SASL EXTERNAL and needs no password. Use **View Fingerprint** and add it to your account with `/msg NickServ CERT ADD <fingerprint>`. See [SASL EXTERNAL Certificates](SASL-EXTERNAL-Certificates).

### Server password
If the server itself requires a password to connect (different from your account login), set it in **Server Settings > Server Password**.

### Order the app tries
1. **SASL EXTERNAL** - if a client certificate is configured.
2. **SASL PLAIN / SCRAM-SHA-256** - if a SASL account and password are set.
3. **NickServ IDENTIFY** - fallback, if a NickServ password is set.
4. **Network-specific** - QuakeNet `Q` or Undernet `X` login when detected.

SASL steps run only if the server advertises SASL. The NickServ and network-specific steps run after you connect and are skipped if SASL already logged you in.

## Identity profiles

An **Identity Profile** bundles a nick, alternative nick, real name, ident, and login secrets (SASL account/password, NickServ password) so you can reuse one identity across networks. Manage them in **Settings > Identity Profiles**, then attach one to a network in its Network Settings. The Setup Wizard creates a profile for you from the identity you enter.

## IRCv3 and transports

AndroidIRCX speaks IRCv3 and requests 27+ capabilities automatically. You can see exactly what a server negotiated in **IRCv3 Info** (from the options menu, marked with a "v3" badge). Advanced, optional extras live in Settings and are off by default - most users never need them:

- **Experimental capabilities** - toggle individual draft/experimental IRCv3 features.
- **WebIRC** - send a `WEBIRC` block before connecting (for gateways/bouncers that expect it).
- **WebSocket transport** - connect over an IRCv3 WebSocket endpoint instead of raw TCP.

### Replies, reactions, typing and long messages

These follow the IRCv3 specifications, so they work with other IRCv3 clients
(since 1.10.11). They need the server to support them:

- **Replies and reactions** need the `message-tags` capability and message IDs
  from the server (`msgid`). Without them, Reply and React are not offered for a
  message: nobody else could see them. With `echo-message`, your own messages
  get their ID from the server too, so people can reply and react to them.
- A **reply** is sent with the `+reply` tag; replies from older clients that use
  `+draft/reply` are understood as well.
- A **reaction** is sent as `+reply=<message id>` plus `+draft/react=<emoji>`;
  tapping your reaction again sends `+draft/unreact` and takes it back.
- **Typing indicators** are a client tag that rides on `message-tags`; there is no
  separate capability for them.
- **Long messages** are never cut off. On servers with `draft/multiline` a long
  message, or one with line breaks, goes as one multiline batch that other
  multiline clients show as one message; elsewhere it is split into several
  lines, between words, each short enough for the server to relay whole
  (512 bytes including your `nick!user@host`, or the server's `LINELEN`). Long
  pastes are sent a few lines at a time so the server does not disconnect you
  for flooding. If the server refuses a multiline batch, the message is sent
  again as plain lines.

## Common connection issues

- Wrong server hostname or port.
- SSL enabled against a non-SSL server.
- SASL enabled without valid credentials.
- Self-signed certificates with "Reject unauthorized" enabled.
