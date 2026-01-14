# Security and Encryption

AndroidIRCX includes secure connections and end-to-end encryption for DMs and channels.

## Secure connections

- Use SSL/TLS for server connections.
- Disable "Reject unauthorized certificates" only when you must use self-signed certs.

## E2E encryption

- DMs and channels can be encrypted.
- Key verification uses fingerprint checks.
- The first accepted key is pinned. Changes trigger a warning.

## Key verification flow

1. Open the user list.
2. Open the E2E section.
3. Verify the DM key fingerprint out-of-band.

## Best practices

- Verify keys with a trusted channel outside IRC.
- Treat unexpected key changes as suspicious.
- Keep the app updated to get protocol and security fixes.
