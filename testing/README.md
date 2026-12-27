# Sharpie Studio · Testing 0.2.3.3

Open `/sharpie` after updating. Each character starts offline until you select **Enable sync**. You can also choose **Stay offline** to draw, import pictures and stamp yourself. Closing the notice without choosing leaves sync off and brings it back next time you open Studio.

Sharpie saves your choice on this PC for each character and privacy revision. Regular updates and switching between these two builds keep that choice. A new privacy revision pauses sync until you choose again.

## Get the update

Save your current design in **Library**. Use the [usual repository](../README.md#install-in-dalamud). Enable plugin testing in Dalamud. Right-click **Sharpie Studio** in `/xlplugins`, check **Receive plugin testing versions**, reopen the installer and update to **0.2.3.3**. Keep other copies disabled.

Official 0.2.3.2 and testing 0.2.3.3 can share stamps. Players on official 0.2.2.0 need to update to join them. Keep your plugin settings. The first move from the old service carries over blocks and asks again for previous automatic approvals. If you already used the new system in testing, review your saved rules under **Access**.

If you still have the old standalone **Sharpie Studio Testing** plugin, save your work, disable that copy and install **Sharpie Studio**. Use one repository entry. The original testing-only URL now offers the current testing package under its shared plugin name.

## Try it with a friend

1. Pair through PlayerSync or Lightless and choose a nearby linked player. A mint dot means you’re connected.
2. With **Ask first**, click **Ask to paint**. This sends a request without any art. The other player can decline, allow one placement or choose a longer permission.
3. Paint access includes aiming and local skin tone sampling. One placement expires within two minutes. After placement the wearer reviews the stamp. Session and permanent approvals also accept new artwork automatically.
4. Under **Access**, choose who else can see marks on your body. By default, only you and each mark’s artist see it. Self stamps stay local in this mode. Additional viewers must be linked to both people. **Selected players** lets you choose individual viewers. Seeing someone’s marks never grants permission to paint them.
5. Try **Revoke access**, **Block**, removing an accepted mark, and switching to **Privacy Mode**. Check both screens. Close Studio before changing zones and verify no old approval follows you to a new player.

## Privacy & data handling

Sharpie uses your character’s name and home world to create a matching code on your PC. This helps Sharpie recognize you and remember your permissions.

When you connect, Sharpie sends that code, a connection key, pairing and permission details, and stamp artwork over an encrypted connection. Sharpie processes skin textures and sampled skin tones on your PC. Pictures you import become part of the artwork when you stamp them.

Pending artwork expires after 15 minutes. Approved shared marks last up to two hours and clear sooner if the artist or wearer disconnects or their pairing ends. Removing a mark leaves any separately saved copies intact.

With **Ask first**, you approve aiming and local skin tone sampling before anyone can paint you. You then review the finished stamp. Only you and the artist see each mark by default. Choose additional viewers separately under **Access → Who else sees my marks?**

**You're in control**

- Closing Sharpie Studio leaves sync running if you enabled it.
- Turn on **Access → Privacy Mode** to disconnect and keep drawing offline.
- To shut down Sharpie completely, disable **Sharpie Studio** in Dalamud with `/xlplugins`.

Choose **Access → Review privacy choices** to read the notice again. **Back** keeps your current choice.

<details>
<summary>Technical details</summary>

- **Matching.** Sharpie uses SHA-256 to turn a character’s name and home world into a repeatable code. Someone who knows both can recognize the code and may be able to tell when you’re online. The service relies on player-reported characters and pairings. It cannot verify game account ownership.
- **Reconnecting.** Sharpie generates a random connection key for each character on your PC. Windows protects the saved key. The service keeps the matching code and a fingerprint of the key so it can recognize returning players. Changing PCs or resetting plugin data can interrupt access.
- **Artwork.** Sharpie uses an encrypted WebSocket to send cropped stamp artwork, placement and texture dimensions, approval decisions and permission to keep a mark. The service processes that data to deliver stamps. For 24 hours after placement, it keeps the stamp code and the artist’s matching code to prevent duplicate submissions.
- **Nearby pairs.** Your client compares temporary matching codes from the sync service with nearby PlayerSync or Lightless pairs on your PC. It sends back matches and their permissions for that session. Both players’ plugins must confirm the pairing. Linked players can receive each other’s matching codes.
- **Paint access.** An initial request under **Ask first** contains no artwork. The request and any one-time grant each expire within two minutes. One placement uses up the grant. The wearer then reviews the artwork. Session and permanent approvals allow aiming, local skin tone sampling and automatic acceptance.
- **Local rendering.** Sharpie reads locally available skin textures to display permitted marks. The **Skin tone** paper option samples a permitted target’s color for the drawing background. Skin texture pixels, the paper sample and local file paths stay out of the stamp. Other plugins handle their own data.
- **Saved copies.** Sharpie’s PMP exporter works on your own eligible skin. Keeping another artist’s stamp requires their permission. Only share pictures you have permission to use.

</details>

## Reporting a problem

Include the plugin version, the steps you took, the expected result and what each person saw. For performance issues, compare FPS from the same camera angle before, during and after stamping. Hide player names, skin previews and file paths. Never share your settings folder or connection key.

## Testing builds

[Checksums](SHA256SUMS)

- **Current 0.2.3.3** · [Plugin ZIP](SharpieStudio-0.2.3.3-dist.zip) · [Matching source](SharpieStudio-0.2.3.3-source.zip)
- **Previous 0.2.3.1** · [Plugin ZIP](SharpieStudio-0.2.3.1-dist.zip) · [Matching source](SharpieStudio-0.2.3.1-source.zip)
- **Earlier 0.2.3.0** · [Plugin ZIP](SharpieStudio-0.2.3.0-dist.zip) · [Matching source](SharpieStudio-0.2.3.0-source.zip)

Older releases remain in [Git history](https://github.com/mendeko/Sharpie-Test/tree/a7a31f617e3d7a1ae94591ea1d567803b80454bf/testing).

**Sharpie Studio © 2026 Mendeko** · [GNU AGPLv3](../LICENSE)
