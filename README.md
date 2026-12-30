<p align="center">
  <img src="studio-icon.png" width="64" height="64" alt="Sharpie Studio quill">
</p>
<h1 align="center">Sharpie Studio</h1>
<p align="center"><strong>Draw on your character in FFXIV, or paint with friends who give permission.</strong></p>
<p align="center">
  <a href="#install-in-dalamud">Install</a> ·
  <a href="release/README.md">Studio guide</a> ·
  <a href="#sharing--privacy">Privacy</a> ·
  <a href="testing/README.md">Testing</a> ·
  <a href="#official-releases">Downloads</a>
</p>

| Channel | Build | Which one should I use? |
| --- | --- | --- |
| **Official** | [0.2.9.0](release/README.md) | Includes the new export previews, folder browser and Save As dialog. |
| **Testing** | [0.2.9.17](testing/README.md) | Try [Create stampable actor](testing/GPose-testing.md) in Sharpie’s Draw tab during GPose. Penumbra is required. Glamourer can copy your outfit, hairstyle and visibility settings. Opt in with **Receive plugin testing versions** or use the separate Testing feed. |

Sharpie uses a custom Dalamud repository. **Official** is Sharpie’s regular release channel.

## Install in Dalamud

1. Open `/xlsettings` → **Experimental → Custom Plugin Repositories**. Add the address below once, then save.

   ```text
   https://raw.githubusercontent.com/mendeko/Sharpie-Test/main/pluginmaster.json
   ```

2. **Save your drawing before updating.** In `/xlplugins`, install or update **Sharpie Studio** by **Mendeko**. Leave **Receive plugin testing versions** off for Official. Keep only one copy enabled.
3. Open `/sharpie`. On first use, choose **Stay offline** or review the privacy notice before enabling sync. In **Draw**, select yourself, draw a shape and choose **Stamp**. Press **Esc** to stop placing it.

Your privacy and Face Sync choices carry over from Official 0.2.8.0 and Testing 0.2.8.1 on the same character and PC. Reloading Sharpie ends the current session and clears temporary marks.

## What’s new in 0.2.9.0

In **Convert & Export**, choose what you want to save. Each option lets you browse folders, paste a path or create a folder, then name your export. [Open saved folder](release/README.md#choose-where-to-save) takes you to the result.

| Choose | What you get |
| --- | --- |
| [Save stamps as PNG](release/README.md#save-stamps-as-png) | Transparent artwork from your own stamps. Save a single drawing or a set of images aligned to your skin textures. |
| [Export stamped skin](release/README.md#personal-skin-copies) | A new Penumbra mod with your skin and the stamps you have permission to keep. Preview each texture before saving. |
| [Face & body conversion](release/README.md#when-stamps-show-on-both-sides) | A separate mod to fix mirrored stamps on a supported face or body. Your original files stay untouched. |

**Using the converter?** Keep the original mods enabled. Save the new package, import it into your personal Penumbra collection at a higher priority, enable it and redraw. Check for **Sharpie layout** in Diagnostics. Each face or body conversion is a private copy. Only copy resources you have permission to use. Other sync plugins may share installed files.

## In the studio

**Draw** places stamps. **Import** adds images for your own character. **Library** saves designs and favorites. **Marks** removes stamps or withdraws work you placed on others. **Access** controls permissions. **Convert & Export** makes layouts, transparent artwork or eligible skin copies.

## Sharing & Privacy

- **Start offline if you prefer.** Closing the studio window leaves sync running. Use **Access → Privacy Mode** to disconnect and stop new official stamp downloads.
- **Choose who paints and who sees it.** New characters start with **Ask first** for painting and **All eligible pairs** for visibility. **Private** limits a shared mark to the wearer and artist. Your own self-stamps stay local with that audience.
- **Face Sync is on by default.** Both players need compatible versions and Face Sync enabled to paint a friend’s face. A saved choice carries over. Turn it off to keep new stamps touching your own face local. Use **Marks** to remove earlier stamps.
- **Approved stamps last up to two hours.** The wearer can resend them to eligible viewers. New viewers while the artist is away require the artist’s permission. Ending the wearer’s sync session clears received stamps. Saved copies remain.
- **Online artwork is unscreened** and may be explicit or offensive. Use **Access** to hide artwork or block players. Imported images and drawings containing them stay local in Sharpie.

<details>
<summary><strong>What leaves my PC when I connect?</strong></summary>

Sharpie sends a character matching code, a connection key, temporary pairing codes, permissions and shared artwork over an encrypted connection. Pairing can include codes for nearby PlayerSync or Lightless pairs who do not use Sharpie. Shared face marks include a layout code so viewers can check compatibility. Skin textures, models, sampled tones and conversion files stay on your PC in Sharpie.

The service forwards artwork without saving stamp images in its database. It tracks permissions, viewers, artwork fingerprints and expiry. Artist and stamp codes stay for 24 hours to prevent repeats. Character codes and device key fingerprints have no scheduled expiry.

Cloudflare sees the public IP address during sync and official stamp downloads. The artwork download request omits your character code and connection key.

[Full privacy details and time limits](release/README.md#privacy--data-handling) · [Viewer settings](release/README.md#who-can-see-stamps-on-me) · [Face layout checks](release/README.md#who-can-see-a-face-stamp)

</details>

## Official releases

**0.2.9.0** · [Plugin ZIP](release/SharpieStudio-0.2.9.0-dist.zip) · [Matching source](release/SharpieStudio-0.2.9.0-source.zip) · [Checksums](release/SHA256SUMS) · [Build instructions](release/README.md#build-and-verify)

## Report a problem

[Open an issue](https://github.com/mendeko/Sharpie-Test/issues/new). Include the version, what you tried, what you expected and what happened. For sync issues, mention what each person saw. Review any Diagnostics excerpt before posting. Leave out names, local paths, artwork, mod files, full logs, settings and connection keys.

Independent builds and forks are welcome and remain unofficial. A change becomes official when Mendeko approves it and publishes it through the Sharpie Studio feed.

---

**Sharpie Studio © 2026 Mendeko** · Dalamud API 15 · [GNU AGPLv3](LICENSE) · [Release notice](NOTICE.md)
