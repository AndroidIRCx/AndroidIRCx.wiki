# Security and Encryption

AndroidIRCX includes secure connections plus end-to-end encryption (E2EE) for DMs, channels, and media.

## Secure connections

- Use SSL/TLS for server connections.
- Disable "Reject unauthorized certificates" only when you must use self-signed certs.

## Device and app security

Beyond message encryption, AndroidIRCX protects the app itself. These are in **Settings > Security**:

- **App Lock** - require a PIN or your device biometric (fingerprint/face) to open the app. It can auto-lock when the app goes to the background or on launch.
- **Kill Switch** - instantly disconnect from every network in an emergency, with an option to also wipe stored data. It can be shown on the header and/or the lock screen for one-tap access.
- **Screenshot protection** - optionally block screenshots and screen recording while the app is open.

Some protections need no setting:

- **`irc://` links ask first.** Any web page or app can open one. A link to a saved network now asks before connecting — it would connect with your saved password — and connects with your own nick and identity, never ones the link names. A link can name at most one channel.
- **Link previews stay off your own network.** A preview fetches on its own for everyone who sees the message, so links to private addresses (your router, a printer, `localhost`) are shown as plain links and never fetched.
- **Passwords you send to services stay yours.** What you type to NickServ and the other services — `IDENTIFY`, `REGISTER`, `GHOST`, `SET PASSWORD` — and `OPER` lines are hidden from addons, even ones allowed to read your conversations or rewrite outgoing lines.

## E2EE overview

- DMs and channels can be encrypted end-to-end.
- Media encryption uses the same E2EE keys as messages.
- Users without AndroidIRCX E2EE support will see encrypted payloads.
- The first accepted key is pinned. Changes trigger a warning.
- Long encrypted messages are split before encryption, so every line fits on the
  server; each piece is encrypted on its own. AndroidIRCX 1.10.11 and newer show
  the pieces as one message again; older versions show them one by one.
- Your identity keys are generated automatically the first time you open the app. You do not create them by hand; you only need to exchange keys with the people you chat with.

## Sharing and verifying keys

To send encrypted DMs, you and the other person each need a copy of the other's key. You can exchange keys over the network with `/sharekey` / `/requestkey`, or in person from the encryption menu for that user. The in-person methods never send your key through the server.

Open the encryption options for a user, then pick a method:

### QR code
Show your key as a QR code for the other person to scan, or scan theirs. There is also a fingerprint-only QR for verification: scanning a matching fingerprint offers a "Mark Verified" action.

### NFC (phone to phone)
Bring two Android phones together to exchange a key over NFC, with no server and no internet. One phone shares, the other receives:

1. On the sending phone, open the user's encryption menu and tap **Share via NFC**. Leave it on that screen. If NFC is off, the app opens NFC settings so you can turn it on, then try again.
2. On the receiving phone, open the same user's encryption menu and tap **Receive via NFC**.
3. Hold the two phones back to back, NFC antennas near each other (usually the upper-middle of the back), until they connect.
4. The receiving phone shows an **Import DM Key** prompt with the fingerprint. Tap **Accept** to store it. It then offers to send your key back, so encryption works in both directions.

NFC exchange uses Host Card Emulation and needs a phone with NFC. Enable it under **Settings > Security > Allow NFC Key Exchange**.

### Key file
Export your key to a file and send it over any channel you trust, then import it on the other device. Enable under **Settings > Security**.

### Verify a fingerprint
However you exchanged the key, confirm the fingerprint out of band (voice call, in person, or a trusted channel) and mark the key verified in **Settings > Security > Manage Encryption Keys**. Treat an unexpected fingerprint change as suspicious.

## Cryptography (implementation details)

- Identity keys: Ed25519 signing key pair
- E2EE key agreement: X25519 shared secret, hashed with BLAKE2b (crypto_generichash) to a 32-byte message key
- DM message encryption: XChaCha20-Poly1305 (AEAD) with per-message nonce and AAD
- Channel encryption: 256-bit symmetric channel key with XChaCha20-Poly1305 (AEAD) and AAD
- Fingerprints: BLAKE2b-128 of idPub + encPub, shown in groups of 4 hex
- Key backups: Argon2id (pwhash) to derive a key, XSalsa20-Poly1305 (crypto_secretbox) for encryption

## DM encryption commands

Use these in a query tab:

```
/sharekey <nick>          Offer your DM key
/requestkey <nick>        Request their DM key
/encmsg <nick> <message>  Send encrypted DM
/enc                     Show DM encryption help
```

Notes:
- Keys must be exchanged first.
- Verify fingerprints in Settings > Security > Manage Encryption Keys.

## Channel encryption commands

Use these from a channel tab:

```
/chankey generate         Create key for current channel
/chankey share <nick>     Send key to a user
/chankey request <nick>   Ask a user for the channel key
/chankey send <message>   Send encrypted message to channel
/chankey remove           Delete stored key for channel
/chankey help             Show channel encryption help
```

## Media encryption

- Automatic when the tab has E2EE enabled (DM key exchange or channel key stored).
- Uses XChaCha20-Poly1305 with a unique nonce per file.
- Files are stored as: nonce + encrypted bytes.
- AAD includes tab type, network, identifier, and optional media id.

For how to actually send and receive encrypted photos, videos, voice, and files, see [Media Sharing](Media-Sharing).

## Verification and best practices

- Verify key fingerprints out-of-band (call, voice, or trusted channel).
- Treat unexpected key changes as suspicious.
- Keep the app updated for security fixes.
- Protect the device with PIN/biometric lock.
- Ensure "Show Encryption Indicators" is enabled if you want lock icons (Settings > Display & UI).
