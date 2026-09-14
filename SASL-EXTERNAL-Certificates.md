# SASL EXTERNAL Certificates

AndroidIRCX supports client certificate authentication using SASL EXTERNAL.

## What it does

- Uses an X.509 certificate to authenticate instead of a password.
- Improves security and avoids password entry on each connect.

## Generate a certificate

1. Open Settings.
2. Go to Network Settings and select your network.
3. Find the SASL EXTERNAL section.
4. Tap "Generate New".
5. Fill in:
   - Certificate Name
   - Common Name (usually your nick)
   - Validity Period
6. Wait for generation and copy the fingerprint.

## Register the fingerprint with NickServ

After connecting:

- Send: `/msg NickServ CERT ADD <fingerprint>`

You can also use:

- `/certadd` (sends to NickServ by default)

## Enable SASL EXTERNAL

There is no selectable "EXTERNAL" mechanism — the mechanism selector only offers PLAIN, SCRAM-SHA-256, and SCRAM-SHA-256-PLUS. EXTERNAL is used automatically once you configure a client certificate in the SASL EXTERNAL section.

1. Configure a client certificate in the SASL EXTERNAL section (see above).
2. Save and reconnect — the app authenticates with EXTERNAL automatically.

## Troubleshooting

- If authentication fails, confirm the fingerprint is registered.
- If the certificate expired, generate a new one and update NickServ.
- If the server does not support SASL EXTERNAL, use SASL PLAIN instead.
