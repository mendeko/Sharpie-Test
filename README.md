<img src="studio-icon.png" width="84" align="right" alt="">

# Sharpie Studio

Draw a design or import an image, then place it on your character or a nearby friend. Adjust the size and rotation as you aim. Open **Marks** to see what you’re wearing and **Access** to manage incoming stamps.

## Install in Dalamud

1. Open `/xlsettings` → **Experimental** → **Custom Plugin Repositories**. Add the URL below and save.

   ```text
   https://raw.githubusercontent.com/mendeko/Sharpie-Test/main/pluginmaster.json
   ```

2. In `/xlplugins`, disable any older **Sharpie** or **Sharpie Test** installation. Install or update **Sharpie Studio** by **Mendeko**.
3. Save your drawing in **Library** before updating. Once in game, open `/sharpie`, choose your privacy settings, select a **Painting target** and press **Stamp**. Press **Esc** to finish.

### What changed in 0.2.4.0

Open `/sharpie` after updating. Each character starts offline until you select **Enable sync**. You can also choose **Stay offline** to draw, import pictures and stamp yourself. Closing the notice without choosing leaves sync off and brings it back next time you open Studio.

Sharpie saves your choice on this PC for each character and privacy revision. Regular updates and switching between these two builds keep that choice. A new privacy revision pauses sync until you choose again.

Both players must update. Official 0.2.4.0 and [testing 0.2.4.1](testing/README.md) share the new sync service. Older releases still work offline. Your existing connection key and permission settings carry over. Opening `/sharpie` asks you to review sharing once per character.

### Sharing & Privacy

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

### Help improve Sharpie

Want to add something to Sharpie Studio? [Suggest an improvement](https://github.com/mendeko/Sharpie-Test/issues/new?title=Idea+for+Sharpie+Studio+%E2%80%94+&body=%23%23%23+What+would+you+like+to+add+or+improve%3F%0A%0A%0A%23%23%23+How+would+this+help+someone+using+Sharpie%3F%0A%0A%0A%23%23%23+Would+you+like+to+work+on+it+yourself%3F+%28optional%29%0A%0A) before you start a new feature so we can talk it through together.

Found a bug? [Report it here](https://github.com/mendeko/Sharpie-Test/issues/new). If you already have a fix, send a pull request or link to your code in the issue. A quick note about what you changed and how you tested it helps me review it.

### Official releases

Independent builds and forks are welcome and remain unofficial. A change becomes official when Mendeko reviews it, accepts it and publishes it through the [Sharpie Studio feed](https://raw.githubusercontent.com/mendeko/Sharpie-Test/main/pluginmaster.json).


**Studio 0.2.4.0**

[Plugin ZIP](https://raw.githubusercontent.com/mendeko/Sharpie-Test/main/SharpieStudio-0.2.4.0-dist.zip) · [Matching source and build instructions](https://raw.githubusercontent.com/mendeko/Sharpie-Test/main/SharpieStudio-0.2.4.0-source.zip) · [SHA-256 checksums](SHA256SUMS)

**Previous official release · 0.2.3.2**

[Plugin ZIP](https://raw.githubusercontent.com/mendeko/Sharpie-Test/main/SharpieStudio-0.2.3.2-dist.zip) · [Matching source and build instructions](https://raw.githubusercontent.com/mendeko/Sharpie-Test/main/SharpieStudio-0.2.3.2-source.zip) · [SHA-256 checksums](SHA256SUMS)

**Earlier official release · 0.2.2.0**

[Plugin ZIP](https://raw.githubusercontent.com/mendeko/Sharpie-Test/main/SharpieStudio-0.2.2.0-dist.zip) · [Matching source and build instructions](https://raw.githubusercontent.com/mendeko/Sharpie-Test/main/SharpieStudio-0.2.2.0-source.zip) · [SHA-256 checksums](SHA256SUMS)

**Earlier official release · 0.2.1.1**

[Plugin ZIP](https://raw.githubusercontent.com/mendeko/Sharpie-Test/main/SharpieStudio-0.2.1.1-dist.zip) · [Matching source and build instructions](https://raw.githubusercontent.com/mendeko/Sharpie-Test/main/SharpieStudio-0.2.1.1-source.zip) · [SHA-256 checksums](SHA256SUMS)

---

**Sharpie Studio © 2026 Mendeko** · [GNU AGPLv3](LICENSE)
