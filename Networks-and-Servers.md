# Networks and Servers

This page explains how to add and manage networks and servers.

## Add a network

1. Open the dropdown menu in the header.
2. Choose "Choose Network" or "Connect Another Network".
3. Tap the add button to create a new network.
4. Fill in the network details:
   - Network Name
   - Nickname (required)
   - Alternative Nickname (optional)
   - Real Name (required)
   - Username/Ident (optional)
   - Auto-join channels (optional)
   - SASL settings (optional)
5. Save the network.

## Add a server

1. Open the network you just created.
2. Tap "Add Server".
3. Configure server settings:
   - Hostname
   - Port (6697 for SSL, 6667 for plain)
   - Use SSL/TLS (recommended)
   - Password (if required)
   - Reject unauthorized certificates (off for self-signed)
4. Save the server.

## Tips

- You can keep multiple servers per network for failover.
- Mark a server as Favorite to use it for quick connect.
- Use one network per IRC identity for clean separation.
