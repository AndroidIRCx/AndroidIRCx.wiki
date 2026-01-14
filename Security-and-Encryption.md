# Security and Encryption

AndroidIRCX includes secure connections plus end-to-end encryption (E2EE) for DMs, channels, and media.

## Secure connections

- Use SSL/TLS for server connections.
- Disable "Reject unauthorized certificates" only when you must use self-signed certs.

## E2EE overview

- DMs and channels can be encrypted end-to-end.
- Media encryption uses the same E2EE keys as messages.
- Users without AndroidIRCX E2EE support will see encrypted payloads.
- The first accepted key is pinned. Changes trigger a warning.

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

## Verification and best practices

- Verify key fingerprints out-of-band (call, voice, or trusted channel).
- Treat unexpected key changes as suspicious.
- Keep the app updated for security fixes.
- Protect the device with PIN/biometric lock.
- Ensure "Show Encryption Indicators" is enabled if you want lock icons (Settings > Display & UI).
