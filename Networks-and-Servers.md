# Networks and Servers

This page explains how to add and manage networks and servers. For a full end-to-end walkthrough of connecting to your own network, see [Connect to Your Own Server](Connect-to-Your-Own-Server); for authentication (SASL, NickServ, certificates), see [Connecting](Connecting#authentication).

## Add a network

1. Open the dropdown menu in the header.
2. Choose "Choose Network" or "Connect Another Network".
3. Tap the **+** button to create a new network.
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
2. Tap **+ Add Server**.
3. Configure server settings:
   - Hostname
   - Port (6697 for SSL, 6667 for plain)
   - Use SSL/TLS (recommended)
   - Password (if required)
   - Reject unauthorized certificates (off for self-signed)
4. Save the server.

## Load networks from the IRC Database

Instead of typing server details, you can import a curated list of public networks:

1. Open **Choose Network** from the header menu.
2. Tap **Reload from IRC Database**.
3. Tap **Update from IRC Database**.

Existing networks are kept; only missing networks and servers are added, so it is safe to run more than once.

## Text encoding

If messages show garbled characters (wrong accents, Cyrillic, or Asian text), the network is probably using a legacy character set rather than UTF-8.

- **Per network:** open the network's **Network Settings** and set **Text Encoding**. Leave it on "Use global default" unless this network needs a specific charset. When you pick a non-UTF-8 encoding, **Prefer UTF-8 (fallback to encoding)** reads modern UTF-8 first and falls back to the legacy encoding only for older text.
- **Global default:** Settings > Connection & Network > **Default Text Encoding** (with a matching UTF-8 fallback switch) sets what every network uses unless it overrides it.

## Networks, servers, and profiles

These sound similar but do different things:

- A **network** is one IRC network - its name, your identity, and options.
- A **server** is one address (host + port) inside a network; a network can hold several for failover.
- An **Identity Profile** is a reusable set of identity and login details (nick, SASL, NickServ) you can attach to any network. See [Connecting](Connecting#identity-profiles).

## Tips

- You can keep multiple servers per network for failover.
- Mark a server as Favorite to use it for quick connect.
- Use one network per IRC identity for clean separation.
