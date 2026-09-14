# Connect to Your Own Server

This guide points AndroidIRCX at your own IRC network, whether you skipped it during the [Setup Wizard](Setup-Wizard) or want to add another network later.

You can also do the basics in the wizard (choose **Custom Server**), but this page covers doing it from Settings, where you also get SASL, NickServ, certificates, and encoding.

## 1. Open Choose Network
Open the header menu and choose **Choose Network** (also reachable from Settings > Connection > Choose Network).

## 2. Add the network
Tap **+** to create a new network. In **Network Settings > Basic Information**:

- **Network Name** (required) - a label, e.g. `Libera`.
- **Nickname** (required) - your nick.
- **Alternative Nickname** - used if your nick is taken.
- **Real Name** (required) - shown in WHOIS.
- **Ident / Username** - optional.

Optionally set **Auto-join channels** and **Text Encoding** (leave on "Use global default" unless the network needs a legacy charset).

## 3. Add the server
Save the network, then on its row tap **+ Add Server**. In **Server Settings**:

- **Hostname** (required) - e.g. `irc.example.com`.
- **Port** - `6697` for SSL, `6667` for plain.
- **Use SSL/TLS** - recommended.
- **Reject Unauthorized Certificates** - turn OFF only for self-signed certs.
- **Server Password** - only if the server itself requires one.

A network can hold several servers for failover; mark one as **Favorite** for quick connect.

## 4. Set up your login
Add authentication so you keep your registered nick. See [Connecting > Authentication](Connecting#authentication):

- **SASL** (recommended): Network Settings > SASL Authentication.
- **NickServ auto-identify** (fallback): NickServ Password on the Identity Profile.
- **Client certificate** (SASL EXTERNAL): Network Settings > SASL EXTERNAL.

## 5. Connect
Tap the network to connect, or tap the network name in the header. Watch the server tab for the connection, the SASL/NickServ result, and your channels auto-joining.

If it fails, see [Troubleshooting](Troubleshooting) and [Connecting](Connecting#common-connection-issues).
