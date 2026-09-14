# Voice and Video Calls

AndroidIRCX can place encrypted 1-to-1 voice and video calls to another user over WebRTC. A call connects your two devices directly whenever possible, so audio and video stay between you and the other person.

## Starting a call

Open the nick's context menu (tap a name in the user list or a private message), then choose:

- **Audio Call** - voice only.
- **Video Call** - voice and camera.

The call window slides up and shows the other person's nick and a status line (for example "Connecting"). A small badge reads **Direct WebRTC** for a direct connection, or **Relay ready** when a relay server is in use.

> Tip: These two actions can be turned off. See **Show Audio/Video Call In Nick Menu** in Settings > Media if you don't see them.

## During a call

The call window gives you these controls:

- **Microphone** - tap to mute or unmute yourself.
- **Video** (video calls only) - tap to turn your camera on or off.
- **Hang up** (red button) - end the call.
- **Minimize** - shrink the call into a small floating chip (audio) or preview window (video) that you can drag around and resize, then tap to expand again.

When someone calls you, the same window appears with **Answer** and **Decline** buttons.

## Requirements

- Both people must be using AndroidIRCX.
- Both devices need a working internet connection.
- Grant microphone (and camera, for video) permission when asked.

## Settings

Everything below lives in **Settings > Media**.

- **Live Call Video Quality** - sets the resolution used for your outgoing video (for example 480p or 720p). Higher quality uses more data.
- **Free Call STUN Servers** - an ordered list of STUN servers that help the two devices find each other and connect directly. You can add your own (each URL must start with `stun:`).
- **External TURN Server** - lets you plug in your own TURN server, that is, a relay server that carries the call when a direct connection can't be made, for example behind strict routers. Enable it, add one or more URLs (starting with `turn:` or `turns:`), and enter the **TURN Username** and **TURN Credential** it requires.
- **Force TURN Relay Only** - when on, calls only go through a relay (Privacy Relay or your external TURN) instead of connecting directly. Useful for hiding your IP address, at the cost of routing everything through the relay.
- **Show Ongoing Call Notification** - keeps an Android notification visible during a call so you can jump back to it quickly.

See also: [Media Sharing](Media-Sharing).
