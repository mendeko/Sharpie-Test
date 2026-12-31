<p align="center">
  <img src="studio-icon.png" width="64" height="64" alt="Sharpie Studio quill">
</p>
<h1 align="center">Sharpie Studio</h1>
<p align="center"><strong>Draw on your character in FFXIV, or paint with friends who give permission.</strong></p>
<p align="center">
  <a href="#install-in-dalamud">Install</a> ·
  <a href="release/README.md">Studio guide</a> ·
  <a href="#sharing--privacy">Privacy</a> ·
  <a href="release/GPose-testing.md">GPose</a> ·
  <a href="testing/README.md">Testing</a> ·
  <a href="#downloads">Downloads</a>
</p>

| Channel | Build | Which one should I use? |
| --- | --- | --- |
| **Official** | [0.2.10.1](release/README.md) | Recommended for everyday use. Includes [GPose](release/README.md#stamp-yourself-in-gpose), Fill, Write and the latest fixes. |
| **Testing** | [0.2.10.3](testing/README.md) | Try the redesigned 18-layer Canvas, round sliders, layer cards and 72 stamps. |

## What’s new in 0.2.10.1

Choose **Join Discord** in the upper right of any Studio tab to open the community invite in your browser. Discord handles the invitation.

## What’s new in 0.2.10.0

- **Stamp in Group Pose.** In **Draw**, select yourself and choose **Create stampable actor**. Penumbra is required for this optional actor. Glamourer can copy your look. [Read the GPose guide](release/GPose-testing.md).
- **Keep photo stamps in the scene.** New GPose artwork stays local and clears when you leave. Painting on another player still requires permission.
- **Draw with Fill and Write.** Black ink starts on Lilac paper. Choose **Paper → Midnight** to return to the dark canvas.
- **Check your setup.** This release improves face conversion checks, actor redraws, sync reconnection and settings recovery. [Diagnostics](release/README.md#diagnostics) helps identify missing ink or slow model loads.

## Install in Dalamud

1. Open `/xlsettings` → **Experimental → Custom Plugin Repositories**. Add the address below once, then save.

   ```text
   https://raw.githubusercontent.com/mendeko/Sharpie-Test/main/pluginmaster.json
   ```

2. **Save your drawing and leave GPose before updating.** In `/xlplugins`, install or update **Sharpie Studio** by **Mendeko**. Leave **Receive plugin testing versions** off for Official. If you use the separate Testing feed, switch to the regular address above for Official. Keep one copy enabled.
3. Open `/sharpie`. On first use, choose **Stay offline** or review the privacy notice before enabling sync. In **Draw**, select yourself, draw a shape and choose **Stamp**. Press **Esc** to stop placing it.

Reloading Sharpie ends the current session and clears temporary marks. Saved privacy and Face Sync choices carry over on the same character and PC.

<a id="whats-new-in-0290"></a>

## Save your work

In **Convert & Export**, choose what you want to save. Each option lets you browse folders, paste a path or create a folder, then name your export. [Open saved folder](release/README.md#choose-where-to-save) takes you to the result.

| Choose | What you get |
| --- | --- |
| [Save stamps as PNG](release/README.md#save-stamps-as-png) | Transparent artwork from your own stamps. Save a single drawing or a set of images aligned to your skin textures. |
| [Export stamped skin](release/README.md#personal-skin-copies) | A new Penumbra mod with your skin and the stamps you have permission to keep. Preview each texture before saving. |
| [Face & body conversion](release/README.md#when-stamps-show-on-both-sides) | A separate mod to fix mirrored stamps on a supported face or body. Your original files stay untouched. |

**Using the converter?** Keep the original mods enabled. Save the new package, import it into your personal Penumbra collection at a higher priority, enable it and redraw. Check for **Sharpie layout** in Diagnostics. Each face or body conversion is a private copy. Only copy resources you have permission to use. Other sync plugins may share installed files.

## In the studio

| I want to… | Where to go |
| --- | --- |
| Draw and place my first stamp | [Draw and placement controls](release/README.md#placement-controls) |
| Reuse a drawing or import an image for myself | [Library and Import](release/README.md#artwork-and-stamps) |
| Change who can see or paint on me | [Access and viewer settings](release/README.md#who-can-see-stamps-on-me) |
| Remove a stamp or withdraw one I placed | [Requests and marks](release/README.md#requests-and-marks) |
| Fix a stamp appearing on both cheeks or arms | [Face and body conversion](release/README.md#when-stamps-show-on-both-sides) |
| Stamp in GPose | [Create a stampable actor](release/README.md#stamp-yourself-in-gpose) |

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

<a id="official-releases"></a>

## Downloads

Use Dalamud for in-game updates. Each build below has its own matching source and checksums.

| Channel | Package | Source | Verify |
| --- | --- | --- | --- |
| Official | [0.2.10.1 ZIP](release/SharpieStudio-0.2.10.1-dist.zip) | [Source](release/SharpieStudio-0.2.10.1-source.zip) | [SHA-256](release/SHA256SUMS) |
| Testing | [0.2.10.3 ZIP](testing/SharpieStudio-0.2.10.3-dist.zip) | [Source](testing/SharpieStudio-0.2.10.3-source.zip) | [SHA-256](testing/SHA256SUMS) |

[Build instructions](release/README.md#build-and-verify) · [Previous versions and matching source](ARCHIVE.md)

## Report a problem

[Open an issue](https://github.com/mendeko/Sharpie-Test/issues/new). Include the version, what you tried, what you expected and what happened. For sync issues, mention what each person saw. Review any Diagnostics excerpt before posting. Leave out names, local paths, artwork, mod files, full logs, settings and connection keys.

Independent builds and forks are welcome and remain unofficial. A change becomes official when Mendeko approves it and publishes it through the Sharpie Studio feed.

---

**Sharpie Studio © 2026 Mendeko** · Dalamud API 15 · [GNU AGPLv3](LICENSE) · [Release notice](NOTICE.md)
