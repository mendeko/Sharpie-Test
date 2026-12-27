# Sharpie Studio · Testing 0.2.4.4

## Before you go online

Open `/sharpie` after updating. The new notice pauses sync for each character. The **Enable sync** button counts down for 30 seconds, then unlocks. Click it to go online. Waiting alone leaves sync off.

Choose **Stay offline** immediately to draw, import pictures or stamp yourself. If you later turn off **Access → Privacy Mode**, the notice returns with a fresh 30-second timer. After you accept once, you can go offline and back online without another countdown for this character, PC and notice revision. Switching to a build with a different revision can bring the notice back.

### Player-created artwork

Online, you may see explicit, offensive, hateful or disturbing images. Sharpie Studio does not review artwork before it appears. Please respect other players. You can block a player in **Access**.

**Access → Show artwork on other players** starts on. Turn it off to hide other players’ shared artwork, including their self-stamps. Sharpie clears these marks from your view and asks the service to stop sending them. Turn it back on to see eligible marks that are still active.

Your own work, marks on your character and paint requests follow your existing permissions. **Who can paint me?** still defaults to **Ask first**. **Who else sees my marks?** still defaults to **No other viewers**.

## Get the update

Save your current design in **Library**. Use the [usual repository](../README.md#install-in-dalamud). Enable plugin testing in Dalamud. Right-click **Sharpie Studio** in `/xlplugins`, check **Receive plugin testing versions**, reopen the installer and update to **0.2.4.4**. Keep other copies disabled.

Testing 0.2.4.4 can sync with official 0.2.4.0 and testing 0.2.4.1 through 0.2.4.3. Your connection key and sharing settings carry over.

If you still have the old standalone **Sharpie Studio Testing** plugin, save your work, disable that copy and install **Sharpie Studio**. Use one repository entry. The original testing-only URL now offers the current testing package under its shared plugin name.

## UV Artwork Export

1. Place a stamp on yourself. Under **Marks → You → By You**, click **Export PNG** beside it. You can also open **Export → UV Artwork** and select your stamps.
2. Choose **Mapped PNG** for the transparent layer at its original position and texture dimensions. The placement can look split where it wraps around the body. Lay the PNG over a matching UV layout without cropping, scaling or flipping it.
3. Select more stamps to combine them in the order you painted them. Each affected texture sheet gets its own file, such as `Body.png` or `Legs.png`. Use **Next sheet** to check the previews. The checkerboard shows transparency.
4. For a single stamp, **Original PNG** gives you the visible 384 × 384 artwork as stamped, including Shade boost and before wrapping. This is the Studio canvas. To keep a larger imported source, keep the original image file.
5. Save and click **Open saved PNG folder**. Each save creates a new folder under `%LOCALAPPDATA%\Sharpie Studio\Exports\Artwork`.

PNG export works offline. It uses your current self-stamps and never adds the paper, underlying skin or other artists’ marks. Save while the mark is still present. A saved PNG stays on disk when you remove the stamp. The existing **Skin copy · PMP** option has separate permissions.

## Photo and shading tools

- **Import** shows the file limits, original dimensions and file size. The file picker has a wider scrollbar and larger rows. Choose a PNG, JPEG or supported WebP up to 24 MiB, 25 megapixels and 8192 pixels per side.
- **Draw** shows an estimated maximum stamp size when you aim at skin. Until Studio knows the texture dimensions, it uses a labeled 4K estimate. The final result depends on detail, zoom, seams and placement. **Fit to share** changes the size of the next stamp. It leaves the canvas alone.
- A stamp that exceeds the sharing limit triggers a warning under **Stamp** and a chat notice unless muted. Self stamps stay local. On another player, Sharpie removes the preview. Try the suggested size and place a new stamp. Ask again if the last placement used a one-time permission.
- **Allow softer copy** starts off. Turn it on to keep a large placement if you accept less detail on the receiving screen. Sharpie tries lossless compression first and only fits the shared copy when needed. The local stamp and drawing keep their resolution. Very large placements can still exceed the safety limits.
- **Shade boost** starts at zero. Raise it to strengthen midtone contrast in the preview and new stamps. The Library saves your original ink. Layers now blend with more precision before rounding. Lighting and materials still affect color in game.
- **Marks** gives each stamp its own border. Hover over one of your new marks for the full design. Received marks show the projected ink. The extra preview stays local.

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
- **Artwork.** Sharpie uses an encrypted WebSocket to send your viewing preference, cropped stamp artwork, placement and texture dimensions, approval decisions and permission to keep a mark. The service processes that data to deliver stamps. For 24 hours after placement, it keeps the stamp code and the artist’s matching code to prevent duplicate submissions.
- **Nearby pairs.** Sharpie sends temporary codes for up to 64 nearby PlayerSync or Lightless pairs per connection, including pairs who may not use Sharpie. The service keeps these codes with the active connection. Only reciprocal matches exchange permission settings and receive each other’s matching codes. Players no longer receive a directory of everyone online.
- **Paint access.** An initial request under **Ask first** contains no artwork. The request and any one-time grant each expire within two minutes. One placement uses up the grant. The wearer then reviews the artwork. Session and permanent approvals allow aiming, local skin tone sampling and automatic acceptance.
- **Local rendering.** Sharpie reads locally available skin textures to display permitted marks. The **Skin tone** paper option samples a permitted target’s color for the drawing background. Skin texture pixels, the paper sample and local file paths stay out of the stamp. Other plugins handle their own data.
- **Saved copies.** Sharpie’s PMP exporter works on your own eligible skin. Keeping another artist’s stamp requires their permission. Only share pictures you have permission to use.

</details>

## Reporting a problem

Include the plugin version, the steps you took, the expected result and what each person saw. For performance issues, compare FPS from the same camera angle before, during and after stamping. Hide player names, skin previews and file paths. Never share your settings folder or connection key.

## Testing builds

[Checksums](SHA256SUMS)


- **Current 0.2.4.4** · [Plugin ZIP](SharpieStudio-0.2.4.4-dist.zip) · [Matching source](SharpieStudio-0.2.4.4-source.zip)
- **Previous 0.2.4.3** · [Plugin ZIP](SharpieStudio-0.2.4.3-dist.zip) · [Matching source](SharpieStudio-0.2.4.3-source.zip)
- **Earlier 0.2.4.2** · [Plugin ZIP](SharpieStudio-0.2.4.2-dist.zip) · [Matching source](SharpieStudio-0.2.4.2-source.zip)

Older releases remain in [Git history](https://github.com/mendeko/Sharpie-Test/tree/354ad88f04a4dfdca9569d7e89db6d46587327a2/testing).

**Sharpie Studio © 2026 Mendeko** · [GNU AGPLv3](../LICENSE)
