# First-Time Setup (Setup Wizard)

The first time you open AndroidIRCX, a short wizard walks you through five steps. You can tap **Skip** on the first step and set everything up later from Settings.

The key step is **Choose Your Network**: this is where you decide whether to connect to the app's demo network, to **your own server**, or to nothing for now. **Nothing is selected by default**, so you must pick an option on purpose. Just tapping Next will not connect you to any server.

## Step 1/5 - Welcome
An intro screen. Tap **Next**, or **Skip** to leave the wizard and configure the app later.

## Step 2/5 - Privacy & Ads
Choose your ad / consent preferences.

## Step 3/5 - Set Up Your Identity
- **Nickname** (required) - your name on IRC.
- **Alternative Nickname** - used if your nick is taken (defaults to your nick + `_`).
- **Real Name** (required) - shown in WHOIS; it does not have to be your legal name.
- **Username / Ident** - the ident part of your hostmask (defaults to `androidircx`).

These are saved as an **Identity Profile** you can reuse for other networks.

## Step 4/5 - Choose Your Network
Pick ONE:

- **DBase (Optional Default)** - `irc.dbase.in.rs` (port 6697, SSL). The app's built-in demo network. Choose this only if you actually want to join DBase; you can change or remove it later.
- **Custom Server** - connect to **your own IRC network**. Fill in:
  - **Network Name** (required) - a label, e.g. `Libera`.
  - **Server Hostname** (required) - e.g. `irc.libera.chat`.
  - **Port** - 6697 for SSL, 6667 for plain (defaults to 6697).
  - **Use SSL/TLS** (recommended).
- **Choose Another Server Later** - finish setup without connecting, then add your network from **Choose Network** in the header menu.

> **To use your own server, pick "Custom Server" here** (or "Choose Another Server Later" and add it afterwards). Do not pick DBase unless you want the demo network.

The wizard's Custom Server form sets only the basics (host, port, SSL, identity). Passwords, SASL, and NickServ auto-identify are configured afterwards in **Network Settings** - see [Connecting](Connecting#authentication).

## Step 5/5 - Choose Your Channels
Enter channels to auto-join, separated by commas. The field starts with the app's channels (`#DBase, #AndroidIRCX`) - clear it and enter your own, e.g. `#linux, #android`. Channels must start with `#` or `&`.

## Done
Tap **Complete Setup**. Your identity, network, and channels are saved, and the app connects if you chose a network to connect to.

## Changing anything later
Everything from the wizard can be changed later:
- Add or edit networks: header menu > **Choose Network**.
- Identity, SASL, NickServ, encoding: open a network's **Network Settings**.

See [Networks and Servers](Networks-and-Servers) and [Connecting](Connecting).
