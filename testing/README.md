# Sharpie Studio · Testing 0.2.4.1

Open `/sharpie` after updating. Each character starts offline until you select **Enable sync**. You can also choose **Stay offline** to draw, import pictures and stamp yourself. Closing the notice without choosing leaves sync off and brings it back next time you open Studio.

Sharpie saves your choice on this PC for each character and privacy revision. Regular updates and switching between these two builds keep that choice. A new privacy revision pauses sync until you choose again.

## Get the update

Save your current design in **Library**. Use the [usual repository](../README.md#install-in-dalamud). Enable plugin testing in Dalamud. Right-click **Sharpie Studio** in `/xlplugins`, check **Receive plugin testing versions**, reopen the installer and update to **0.2.4.1**. Keep other copies disabled.

Both players must update. Official 0.2.4.0 and testing 0.2.4.1 share the new sync service. Older releases still work offline. Your existing connection key and permission settings carry over. Opening `/sharpie` asks you to review sharing once per character.

If you still have the old standalone **Sharpie Studio Testing** plugin, save your work, disable that copy and install **Sharpie Studio**. Use one repository entry. The original testing-only URL now offers the current testing package under its shared plugin name.

## Try it with a friend

1. Pair through PlayerSync or Lightless and choose a nearby linked player. A mint dot means you’re connected.
2. With **Ask first**, click **Ask to paint**. This sends a request without any art. The other player can decline, allow one placement or choose a longer permission.
3. Paint access includes aiming and local skin tone sampling. One placement expires within two minutes. After placement the wearer reviews the stamp. Session and permanent approvals also accept new artwork automatically.
4. Under **Access**, choose who else can see marks on your body. By default, only you and each mark’s artist see it. Self stamps stay local in this mode. Additional viewers must be linked to both people. **Selected players** lets you choose individual viewers. Seeing someone’s marks never grants permission to paint them.
5. Try **Revoke access**, **Block**, removing an accepted mark, and switching to **Privacy Mode**. Check both screens. Close Studio before changing zones and verify no old approval follows you to a new player.

## Privacy & data handling

Sharpie uses your character’s name and home world to create a matching code on your PC. This helps Sharpie recognize you and remember your permissions.

When you connect, Sharpie sends your matching code, a connection key, pairing and permission details, and stamp artwork over an encrypted connection. Pairing uses temporary codes for nearby PlayerSync or Lightless pairs, including those who may not use Sharpie. Only mutual matches see each other online through Sharpie. Skin textures and sampled tones stay on your PC. Images you import become artwork when you stamp them.

Pending artwork expires after 15 minutes. Approved shared marks last up to two hours and clear sooner if the artist or wearer disconnects or their pairing ends. Removing a mark leaves any separately saved copies intact.

With **Ask first**, you approve aiming and local skin tone sampling before anyone can paint you. You then review the finished stamp. Only you and the artist see each mark by default. Choose additional viewers separately under **Access → Who else sees my marks?**

**You're in control**

- Closing Sharpie Studio leaves sync running if you enabled it.
- Turn on **Access → Privacy Mode** to disconnect and keep drawing offline.
- To shut down Sharpie completely, disable **Sharpie Studio** in Dalamud with `/xlplugins`.

Choose **Access → Review privacy choices** to read the notice again. **Back** keeps your current choice.

<details>
<summary>Technical details</summary>

- **Matching.** Sharpie creates a repeatable code from your character’s name and home world. These codes are pseudonymous. Someone who knows both can recognize a matching code. Pairings come from the clients, and Sharpie cannot verify game account ownership.
- **Reconnecting.** Sharpie generates a random connection key for each character on your PC. Windows protects the saved key. The service keeps the matching code and a fingerprint of the key so it can recognize returning players. Changing PCs or resetting plugin data can interrupt access.
- **Artwork.** Sharpie uses an encrypted WebSocket to send cropped stamp artwork, placement and texture dimensions, approval decisions and permission to keep a mark. The service processes that data to deliver stamps. For 24 hours after placement, it keeps the stamp code and the artist’s matching code to prevent duplicate submissions.
- **Nearby pairs.** Sharpie sends temporary codes for up to 64 nearby PlayerSync or Lightless pairs per connection, including pairs who may not use Sharpie. The service keeps these codes with the active connection. Only reciprocal matches exchange permission settings and receive each other’s matching codes. Players no longer receive a directory of everyone online.
- **Paint access.** An initial request under **Ask first** contains no artwork. The request and any one-time grant each expire within two minutes. One placement uses up the grant. The wearer then reviews the artwork. Session and permanent approvals allow aiming, local skin tone sampling and automatic acceptance.
- **Local rendering.** Sharpie reads locally available skin textures to display permitted marks. The **Skin tone** paper option samples a permitted target’s color for the drawing background. Skin texture pixels, the paper sample and local file paths stay out of the stamp. Other plugins handle their own data.
- **Saved copies.** Sharpie’s PMP exporter works on your own eligible skin. Keeping another artist’s stamp requires their permission. Only share pictures you have permission to use.

</details>

## Reporting a problem

Include the plugin version, the steps you took, the expected result and what each person saw. For performance issues, compare FPS from the same camera angle before, during and after stamping. Hide player names, skin previews and file paths. Never share your settings folder or connection key.

## Testing builds

[Checksums](SHA256SUMS)


- **Current 0.2.4.1** · [Plugin ZIP](SharpieStudio-0.2.4.1-dist.zip) · [Matching source](SharpieStudio-0.2.4.1-source.zip)
- **Previous 0.2.3.3** · [Plugin ZIP](SharpieStudio-0.2.3.3-dist.zip) · [Matching source](SharpieStudio-0.2.3.3-source.zip)
- **Earlier 0.2.3.1** · [Plugin ZIP](SharpieStudio-0.2.3.1-dist.zip) · [Matching source](SharpieStudio-0.2.3.1-source.zip)

Older releases remain in [Git history](https://github.com/mendeko/Sharpie-Test/tree/4b5f9402d1086fe44bbb21559262af2822d1f1b5/testing).

**Sharpie Studio © 2026 Mendeko** · [GNU AGPLv3](../LICENSE)
