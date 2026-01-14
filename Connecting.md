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

## Common connection issues

- Wrong server hostname or port.
- SSL enabled against a non-SSL server.
- SASL enabled without valid credentials.
- Self-signed certificates with "Reject unauthorized" enabled.
