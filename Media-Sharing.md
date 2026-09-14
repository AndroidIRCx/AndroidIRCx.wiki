# Media Sharing

AndroidIRCX can send end-to-end encrypted photos, videos, voice messages, and files. Media is encrypted on your device, uploaded to the media server, and shared in chat as an `!enc-media` marker that other AndroidIRCX users download and decrypt automatically.

## Requirements

- **Encryption must be enabled** for the channel or DM (look for the lock icon).
- You and the recipient must have **exchanged encryption keys** (see [Security and Encryption](Security-and-Encryption)). Media reuses your existing E2EE keys - there is no separate media key.
- An internet connection for upload and download.

If a chat is not encrypted, the attachment button does not appear - this is by design ("no E2EE, no media").

## Send media

1. Enable it once: **Settings > Media > Enable Encrypted Media Sharing**.
2. Open an encrypted channel or DM (lock icon).
3. Tap the **attachment** button (paperclip).
4. Choose **Photo**, **Camera**, **Video**, **Record Video**, **Voice Message**, or **File**.
5. Pick or capture the item, add an optional caption, and tap **Send**.

The message appears to other users as a media attachment; other clients see the `!enc-media` marker and fetch it automatically.

## Receive media

- **Automatic:** by default, media downloads automatically on Wi-Fi.
- **Manual:** if auto-download is off, tap the media message, then **Download**, and wait for decryption.
- Tap an image or video to open it full screen (pinch to zoom, play/pause), and save to your gallery if enabled.

## Settings (Settings > Media)

- **Media Quality** - Original / High / Medium / Low.
- **Auto-Download Media** - Wi-Fi only (recommended) / Wi-Fi + mobile data / Never.
- **Storage** - view cache size, set a maximum cache size, or clear the media cache.

## Privacy and security

- All media is encrypted with **XChaCha20-Poly1305** before it leaves your device; the server cannot decrypt it.
- The original filename is encrypted.
- **EXIF metadata and GPS location are stripped** from photos.
- Keys are only shared with authorized recipients.

## Limits and troubleshooting

- Maximum file size for encrypted media upload is **50 MB**. For larger files, use [DCC](DCC-and-File-Transfers).
- **No attachment button:** the chat is not encrypted, media is disabled in Settings, or you have not exchanged keys yet.
- **Upload failed:** check your connection and file size (max 50 MB), or lower the quality. The app now shows the server's status in the error (for example `Upload failed (pending)`).
- **Download failed:** check your connection and free storage, or clear the media cache.
- **Media shows as "Encrypted data":** you do not have the decryption key - request it from the sender.

See also: [Security and Encryption](Security-and-Encryption).
