# Troubleshooting

## I cannot connect

- Check hostname and port.
- Verify SSL settings and server support.
- Disable "Reject unauthorized certificates" if the server uses self-signed certs.
- If SASL is enabled, confirm your credentials or certificate setup.

## I connected but channels did not join

- Confirm Auto-join channels are set in the network profile.
- Join manually with `/join #channel`.

## Messages are not showing

- Make sure you are on the correct tab.
- Check if you are connected to the expected network.

## SASL EXTERNAL fails

- Recheck that the fingerprint is registered with NickServ.
- Regenerate the certificate if it expired.
- Verify the network supports SASL EXTERNAL.

## Where are logs

- Use in-app debug/log options if enabled.
- Check `DEBUG_NOTES.md` in the repo for advanced diagnostics.
