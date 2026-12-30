# Sharpie Studio 0.2.10.1

**Sharpie Studio © 2026 Mendeko** · [GNU AGPLv3](../LICENSE) · [Release notice](../NOTICE.md)

[Install](../README.md#install-in-dalamud) · [Quick start](#quick-start) · [GPose](#stamp-yourself-in-gpose) · [Placement](#placement-controls) · [Permissions](#requests-and-marks) · [Diagnostics](#diagnostics) · [Build and verify](#build-and-verify) · [Testing](../testing/README.md)

## What’s new in 0.2.10.1

Select **Join Discord** in the upper right of any Studio tab to open the community invite in your browser. You can accept the invite in Discord.

**Save your drawing and leave GPose before updating.** Check that `/sharpie` shows **0.2.10.1** after the update. Keep one copy enabled.

## What’s new in 0.2.10.0

In GPose, select yourself in **Draw** and choose **Create stampable actor**. Penumbra provides a temporary collection for the extra actor. Glamourer can copy your current look. New photo stamps stay in your local GPose scene and disappear when you leave. You can also try **Fill** and **Write** on Lilac paper, check appearance and model loading in **Diagnostics**, and use the updated face conversion checks.

### What to inspect

- Cancel during actor setup. Wait for cleanup to finish, then create the actor again. A short redraw can pause the actor for up to two seconds. If its identity or Penumbra collection changes, Sharpie stops using it.
- Check existing marks on the extra actor before placing new ones. Compare the on-screen result against the setup checks in **Diagnostics**. Keep the camera still for 15 seconds, then move it and change the zoom. A settings match alone cannot confirm how a mod draws.
- After removal, check **Diagnostics** for pending or incomplete cleanup. Sharpie waits for the actor to hide and leaves a slot alone if it changed owners. If the actor stays visible, leave GPose.
- For a slow first stamp, check **Model loads**. It counts uncached model loads, records peak read and parse times, and counts loads over 16 ms. The measurements reset with the picker cache and exclude filenames.

### Recovery on this PC

Sharpie stores a local receipt for completed temporary actor copies. After an interruption, the next startup can remove files that still match both the recorded name and content fingerprints. Active sessions, modified or unfamiliar files, and older folders without receipts are skipped. A crash during a copy can leave a partial file behind. Recovery does not remove a Penumbra collection from a previous session.

An unreadable permission profile starts with incoming painting blocked, private visibility and Face Sync off. Check **Access** before sharing again. On the first successful save, Sharpie keeps the damaged file beside the new profile for recovery. Keep both private. A blocked sync folder should leave Studio usable offline.

If the server fails to finish the initial handshake within 30 seconds, Sharpie retries with a delay. Stamps made offline stay local. No new permission or network service is required.

## Stamp yourself in GPose

**In GPose, select yourself in Sharpie → Draw and press Create stampable actor.** Sharpie creates a second character beside you. Keep Penumbra enabled. Sharpie handles the actor itself, so you can try this with no posing tools installed and no character file to import.

**Optional Glamourer support** · Sharpie asks Glamourer to copy your current equipment and customization together. This includes hairstyle and color, facial settings, gear, dyes and visibility settings for weapons, hats, visors, ears and crests. A weapon hidden in Glamourer should stay hidden on the new actor.

Set your look before creating the actor. Sharpie takes one snapshot. To pick up later changes, remove the actor and create another. Glamourer is optional. If it is unavailable or locked, Sharpie uses the appearance copied from the game. Scaling and effects from other plugins may differ.

This is an experimental native actor. The built-in GPose character stays in place. The new actor may differ in pose, scaling or appearance. Save your drawing before updating. If the client becomes unstable or a mark lands on the wrong character, leave GPose and disable Sharpie until the problem is resolved.

1. If you use Glamourer, choose a distinctive hairstyle and color, then turn off **Weapon Visible**. Note the hat, visor, ears and crest settings. In normal play, put a dot on an exposed shoulder and another on your cheek. Check both.
2. Enter GPose, open `/sharpie` and use **Create stampable actor**. Wait for the message next to the button. Compare the hair, face, outfit, dyes and visibility settings. Check that the weapon stays hidden. Check the two dots on the **new actor** before stamping. Note which dots appeared.
3. Stamp a star beside each dot on an available surface. Hide the UI, move the camera and check both characters. Watch each stamp for 15 seconds with a still camera, then zoom in and out. Only the new actor should have stars.
4. Leave GPose. The extra actor and its stars should disappear. Your regular dots should keep their original timers. Wait a few seconds, then use **Diagnostics → Copy full report**. Mention any appearance differences, flicker or missing marks.

**Remove stampable actor** returns you to the built-in GPose character. Switching clears GPose-only stamps on yourself. You can also cancel during setup. Sharpie uses a temporary Penumbra collection and temporary local copies of the skin materials and color textures. It attempts to remove these when you remove the actor or leave GPose. A crash or a locked file can leave local copies behind. Original files stay unchanged.

See the [GPose test guide](GPose-testing.md).

### Renderer notes for developers

The optional [Glamourer state API](https://github.com/Ottermandias/Glamourer.Api/blob/7882fb189af1320e09bff62418975c32f304dcd2/IpcSubscribers/State.cs#L63-L139) supplies the player's appearance. Sharpie requests [Once, Equipment and Customization](https://github.com/Ottermandias/Glamourer.Api/blob/7882fb189af1320e09bff62418975c32f304dcd2/Enums/ApplyFlag.cs) for the verified actor after Penumbra assignment and the first draw. The snapshot stays in memory during setup. Before replay, Sharpie waits for consecutive stable checks of the skin and drawn appearance. Requesting [both categories](https://github.com/Ottermandias/Glamourer/blob/2a0fb8f1fa66efe0fde307a08a4b3d485437f745/Glamourer/Designs/ApplicationCollection.cs#L47-L60) preserves visibility settings that the equipment-only filter discarded. The actor can keep its existing painted images when every binding passes ownership, slot, layout and source checks.

The optional actor uses FFXIVClientStructs to create one client character. The [Slappy actor lifecycle](https://github.com/CandyAppleUwU/SlappyGrabby/blob/38d1214e82043a4cb69339d6e4b3413a0ddcfb70/source/Actors.cs#L237-L288) informed the independent appearance setup. Sharpie verifies the original GPose link and a separate actor identity before requesting a temporary Penumbra collection. The original wearer continues to own the mark list. Only a verified base map on the new actor can receive the regular swap. Removal hides the actor before releasing its slot and collection.

The built-in GPose copy retains the earlier experimental rendering path. It pairs FFXIVClientStructs’ OnRenderMaterial with a second model lookup. The call contract follows the [Penumbra renderer integration](https://github.com/xivdev/Penumbra/blob/422fafdefe80777f737b14c226ca281c20147dfd/Penumbra/Interop/Hooks/PostProcessing/ShaderReplacementFixer.cs), its [payload definition](https://github.com/xivdev/Penumbra/blob/422fafdefe80777f737b14c226ca281c20147dfd/Penumbra/Interop/Structs/ModelRendererStructs.cs) and [Penumbra.GameData](https://github.com/Ottermandias/Penumbra.GameData/blob/35b21cfaee7a3036c0475861f7ee4178ea28a278/Signatures.cs). The second call is experimental. Its exact role in skin rendering needs in-game confirmation.

Sharpie checks for one matching call site and a distinct target in the game code. It uses only the two leading payload pointers. A missing or ambiguous match stops private rendering. Each call checks the current photo model, mesh resource and captured material inputs. A private view lasts for one call. No shared material array or texture handle is edited. The tests exercise a second lookup after the first returns, changed pose and material data, shared body pieces, separate character models and exhausted temporary storage.

## GPose stamps stay in the photo

Only you see stamps you place in GPose. You can paint a verified photo copy of yourself or a friend who allows it. Your friend can stay in normal play or open a separate GPose session. Each photographer has their own temporary stamps.

- **Before you start**, check that everyone taking photos has Official 0.2.10.0 or newer, or Testing 0.2.9.5 or newer. Earlier builds can still send stamps from GPose. Marks sent before this update follow the usual removal and expiry rules.
- **During GPose**, regular marks still follow normal sharing, visibility and expiry. New photo stamps stay off the relay and out of stamp PNG and skin PMP exports. Imported artwork stays on your own character.
- **Ask First** still sends a permission request. One approval covers one placement. The existing permission can take up to two minutes to close. Watch the **Ask again** countdown. An approval can expire or be revoked while you take photos.
- **When you exit**, Sharpie removes the temporary stamps. Your screenshots and drawing canvas are separate. Losing a connection, changing actors or losing access can clear photo stamps earlier.

## GPose actor matching

If you saw **Actor unverified**, try ordinary GPose again with Penumbra enabled. Sharpie can now verify a direct photo copy even when some character details are missing. Conflicting details and ambiguous copies still block painting. The original player keeps control of painting permissions.

Check an existing mark before placing a new stamp. Try a redraw and confirm the mark returns once. If you still see **GPOSE-001**, open **Diagnostics** and look for **GPose matches**, **Photo details** and **GPose skipped**. See the [GPose test guide](GPose-testing.md) for details.

## Black ink on Lilac paper

**Draw** opens with black ink on soft Lilac paper. Choose **Paper → Midnight** for the original dark canvas. Paper only changes your view. Your stamps, saved drawings and PNGs keep their transparent areas.

Thanks to [Chomuqo](https://github.com/Chomuqo) for [Fill, Write and black ink](https://github.com/mendeko/Sharpie-Test/pull/9).

- **Fill**. Draw a closed shape on one layer. Select a color, choose **Fill** and click inside. Outlines on other layers let ink through.
- **Write**. Type one line, hover over the canvas to preview it and scroll to resize. Click to place the lettering as ink. Sharpie uses Segoe Print on Windows and shrinks long lines to fit.

Both tools use your current color and opacity. **Undo** removes one fill or line at a time. To change a line, undo it, edit the text and click again.

## Try Group Pose

See the [GPose test guide and diagnostic codes](GPose-testing.md).

For this experimental build, use Penumbra and a regular Group Pose first. Sharpie checks Penumbra’s read-only parent information against the original player and the character in the photo. If a link is missing or ambiguous, the actor stays unavailable. A shared skin texture also prevents placement. Extra actors created with pose tools may have no verified player.

1. Before you enter, place a small cheek stamp and a separate shoulder stamp on yourself. Check their positions and the mark count.
2. Enter GPose. If Sharpie is hidden, open it with `/sharpie`. Check the two existing marks before adding another. Move the camera, change expression and take a screenshot with Sharpie closed.
3. Open **Draw**, select your character and use **Stamp** on exposed skin. Repeat with a paired, consenting friend. Check Always Allow and Ask First separately. Try revoking permission while aiming. Imported artwork stays on your character.
4. Confirm only the photographer sees the new stamp. Leave GPose. Wait a few seconds, refresh **Diagnostics** and compare **Before**, **During** and **After**. Check that the original timer is still running and each approved stamp appears once.
5. If you use pose tools, repeat with each tool separately. Check camera movement, a duplicate actor, a redraw, a disconnect and a hand covering a cheek. Stop if a mark moves to another person.

The GPose report counts local texture attachments. A paired player needs to check their own screen to confirm what they see. Camera and bone changes are sampled while aiming. Diagnostics retain the latest session in memory until another session or logout. No pose data is sent to the relay.

## Face scans and pairing

If Sharpie could paint your face but stopped at a texture edge during conversion, try a new face scan. The converter checks the edges of the base color, normal and mask separately. When a layout is already active, a green message tells you where you can draw. You can keep using your existing layout.

Try a small arrow on one cheek. Turn your head, blink, smile and zoom out. Check that the arrow stays on one side and that the skin and shading still look right. If the scan stops, copy **Last face scan** from **Diagnostics**. If someone disappears from the target list, refresh Diagnostics while it is happening and look for **Pairing**.

## Choose where to save

Save your drawing before updating. Reloading Sharpie clears temporary stamps. Your privacy and Face Sync choices from Official 0.2.9.0 or Testing 0.2.9.3 carry over on the same character and PC.

In **Convert & Export**, choose **Save stamps as PNG**, **Export stamped skin** or **Face & body conversion**. Each opens **Save As** when you’re ready to save. Conversions help when a stamp appears on both sides. They create separate Penumbra mods and leave your source files untouched.

1. Browse with the shortcuts, drives, **Back** and **Up**, or paste a full folder path into **Save in**. Choose **Go** to see its subfolders.
2. To make a folder, select **New folder**, enter its name and choose **Create & open**. This creates the folder immediately. Cancelling the export leaves that folder in place.
3. Enter a file name. Sharpie adds the extension. If you export more than one PNG, name the new folder for the set. If a name is taken, choose another. **Cancel** closes the dialog without exporting.
4. Click **Save**, then **Open saved folder**. The last location is kept in memory for the current session. Choose a private location for personal mods. Your folder path stays out of the package and Diagnostics.

## When stamps show on both sides

Select your own character in **Draw** and aim at a cheek, shoulder, hand, leg or foot. Some models use the same texture pixels on both sides. Sharpie checks the area under the cursor in the background and remembers the result for that model and material.

| Below the placement controls | What you can do |
| --- | --- |
| **This face may mirror stamps** | Choose **Convert face** to open the face converter. |
| **Torso**, **Hands**, **Legs** or **Feet** may mirror stamps | Choose **Convert body** to open the body converter with that piece selected. |
| **Sharpie layout active** in green | Stamp normally. To keep selected marks, use **Convert & Export → Export stamped skin** and keep the conversion enabled underneath it. |
| **Naturally asymmetric** | The check found no shared samples between sides. Try a small letter on one side. |
| **One-sided stamps** | Open **Face converter** or **Body converter** to check manually. The general body shortcut selects **All equipped skin**. |

The tip follows the surface you aim at. Move back to Draw to click the shortcut. A shortcut stops placement and opens the converter. Your drawing stays on the canvas. You choose when to scan, save and install. If you like mirrored stamps, choose **Dismiss** to hide the tip for that piece until your target or drawn appearance changes.

The quick check estimates overlap on the visible model. Some custom materials or hidden areas may give no hint. Use a manual scan if you still see a duplicate. The converter checks all detail levels and maps before offering a package.

## Make one-sided stamps with Convert & Export → Face & body conversion

New **Face** and **Body** converter PMPs keep `meta.json` at the top and place the model, material and texture files in `chara/` subfolders. This lets Penumbra’s advanced editor index them. The model and material follow their active game paths. The converted textures use private names under the skin’s texture folder. Pieces sharing a converted skin can share one set of maps.

Existing conversions still work. To browse an older conversion in the editor, disable it, let the original mods redraw, then scan and import a fresh PMP. Keep only one conversion active for the same area. Moving files by hand can break the redirects.

If a previous scan stopped at **bone range exceeds the bone map** or **empty mesh still declares submeshes**, scan the same face or outfit again with your usual mods enabled. Sharpie can preserve unused bone data on verified empty parts. Leave the sculpt as it is. Sharpie handles the UV and texture work and saves a separate mod for you to enable in Penumbra.

| In Convert & Export | What it saves |
| --- | --- |
| **Save stamps as PNG** | Your own ink on a transparent PNG |
| **Export stamped skin** | Your skin with selected, permitted stamps baked into a PMP |
| **Face & body conversion** | A private PMP with a remapped model, material and textures, without any Sharpie marks |

1. **Scan.** Choose **My character**. Keep your usual mods enabled. Choose **Convert & Export → Face & body conversion → Face** or **Body**. For a body, wear the pieces you want to convert. Choose all equipped skin or one piece such as the torso. Click **Scan my face** or **Scan my body**.
2. **Save.** Check which parts are ready. Choose a location and save within three minutes. Renaming the PMP file does not change layout detection. A changed outfit, redraw or collection change may require a fresh scan. Closing the window or leaving the converter cancels pending work.
3. **Enable.** Click **Open saved folder**. In Penumbra, import the PMP and enable it only for your personal collection. Keep the original mods enabled and give the conversion higher priority. Redraw once and wait for it to finish.
4. **Stamp.** Use **Draw** normally. Try different colors on opposite cheeks or shoulders. The new layout remains enabled when you remove your stamps. To go back, disable the conversion and redraw.

To convert both areas, make one PMP per area. Each body package is specific to the equipment models included in the scan. Changing outfits can bring back a mirrored layout. Disable an earlier conversion before regenerating it for a different sculpt, skin or model. If a piece is unsupported, select another piece and retry. Open **Diagnostics** at the bottom of the window to review both scan reports.

**Personal use only.** The package includes copies of game or mod resources. Use only assets you have permission to copy. Keep it private. Sharpie saves the copy in the folder you select. Sharpie does not install the package, change a collection, force a redraw or upload the converted assets. Other sync plugins may share installed files. A viewer using a different body layout may see different stamp placement.

## Stamping and sharing

In **Draw**, pick your target, choose **Stamp** and aim. Sharpie automatically checks both the face and the body. The primary face material can include the lips. A stroke across the jaw and neck uses one of the 13 spots, even when it touches two textures. **Undo last stamp** removes both parts together.

**Access → Face Sync** starts on. Sharpie saves changes for the current character on this PC. A saved Face Sync choice from Testing 0.2.7.14 carries over. Your choice to connect, your audience and your painting permissions still apply.

| Where you aim | What happens |
| --- | --- |
| Your character | You can stamp your face and body offline. With sync enabled, body stamps follow your audience settings. A new stamp touching your face stays entirely local when Face Sync is off or unavailable. |
| A linked friend | With compatible clients and Face Sync on at both ends, you can paint their face and body. **Ask first** still requires permission to aim, followed by review of the stamp. |
| A friend without face support | Studio limits placement to the body and explains why. Body stamps still follow the usual rules. |
| An imported or mixed drawing | It stays on your character and on this PC in Sharpie. |

If access changes while you aim, start placement again. Turning Face Sync on does not send earlier private stamps. Turning it off stops new face sharing. Use **Marks** to remove previously shared stamps. **Show artwork on other players** separately controls what you see.

### Who can see a face stamp?

Your audience settings determine who may see stamps on you. Sharpie sends the projected ink and a short layout code. Models, skin, makeup and conversion packages stay on your PC in Sharpie. A viewer can see a converted face stamp when their loaded layout matches, even if local file names differ.

If one person sees the original face and another sees a conversion, Sharpie hides the affected stamp, including any connected body piece, until the layout matches. A different layout on the wearer can cancel a pending placement. Unrelated body stamps can still show. For a mirrored face, use **Convert & Export → Face & body conversion** to make a reusable layout for one-sided stamps. Import and enable the PMP in Penumbra and redraw once. Stamping and viewing artwork do not trigger a Penumbra redraw.

### Taking stamps into a venue

When you teleport or enter housing, Sharpie releases the old textures and holds your own artwork and approved incoming stamps in memory. Once the same character returns, it checks the new skin and restores compatible stamps. The original countdown keeps running during loading. A received stamp with 35 minutes left before a one-minute load has about 34 minutes left afterward. Locks stay in place. Unfinished placements, pending requests and unused one-time permissions end when links drop.

Sharpie checks nearby links again. A newly eligible viewer can receive the approved artwork from the wearer. **New viewers while I’m away** still requires the artist’s permission. Removed, withdrawn and expired marks stay gone.

The wearer must stay connected to retain received stamps. Logging out, switching character, unloading Sharpie or losing sync ends that session. If Sharpie cannot verify the returning character within two minutes, it clears the suspended session. Nothing is written to disk for travel.

### Face converter limits

Sharpie recognizes face textures with identifiers after the map role, such as `_fac_base_12ab34.tex`, `_fac_norm_97cd.tex` and `_fac_mask_v2.tex`. Leave the original files and names in place. Sharpie verifies the primary skin material and matches the declared color map to the live texture. Conflicting sampler assignments still stop the operation. The converter needs one base, one normal and one mask.

Sharpie checks the loaded face at every detail level. It needs a readable face model, one verified primary skin material, three standard maps up to 4096×4096 and access to the active resources. Secondary face-paint coordinates stay intact. Separate eyes, hair, teeth and accessories are excluded.

A face or body mod can leave an empty mesh with named parts after removing geometry. Sharpie keeps those records in place. It skips a mesh only if it has no vertices, indices or matching expression references and its buffer offsets are valid. Each listed part must belong only to that mesh, have zero indices and pass the offset checks. If an empty part points past the bone map, Sharpie leaves the reference untouched. Each converted detail level still needs a usable skin mesh.

In **Diagnostics**, `emptySkipped` counts the empty meshes left intact and `emptySubmeshes` counts their verified parts. `unusedBoneRanges` counts references beyond the bone map on those empty parts. If the scan says **Ready**, you can save the PMP. If a part still lists geometry, the report gives its mesh and part number, the record in the model’s submesh table and the index count. A stopped scan leaves the original files untouched.

- UVs can have rounding errors up to 1/1024. On distant face models only, the converter can snap overshoot of up to 0.28% to the original edge when repeat sampling is unconfirmed. Check for a visible change when zooming out if the report includes `lodEdge=snapped`. Moving a whole texture tile still requires verified repeat sampling on all three maps. Body conversion keeps the same repeat requirement for crossings.
- On a face, a crossing of up to 5% past the original tile can use a separate border for each map. Repeat copies the opposite edge. Mirror reflects nearby pixels. Clamp extends the last pixel. Sharpie needs a verified mode on both axes of each map. Different modes across the two axes, unknown settings and conflicting bindings cannot authorize the new border. All detail levels, including expression vertices, share one layout.
- For a compressed map needing a reflected or clamped border, Sharpie decodes the retained levels into BGRA8 pixels in the new PMP. The package can be larger. Maps with repeat borders keep their original compression. Sharpie leaves the source files alone.
- Borders take extra space. Each affected axis grows by 12.5% on top of the usual two copies. Preparation stops if the output would exceed 8192 pixels on either axis, split a pixel or compressed block at full resolution, or exceed the memory budget. For example, a 4096-pixel-wide map has no room for a horizontal border.
- **Recovered at full resolution** means the face or body copy kept the full-size image. Some smaller versions of the base color, normal or mask texture were missing, incomplete or had invalid offsets. Sharpie keeps the consecutive usable levels before the first problem on each map. It copies only whole pixels and compression blocks. If the scan says **Ready**, you can save the PMP. Check the shading when you zoom out. An unreadable full-size image, invalid header or ambiguous material still stops preparation. Original files stay untouched.

**Try it in game.** With placement shortcuts enabled, hold **Shift** by default to check the mesh. Place a small asymmetric mark on one cheek, then turn your head. Try a line across the jaw and neck. Check **Marks**, **Convert & Export → Save stamps as PNG** and **Undo last stamp**. Change your face in Glamourer and back. A mark on an incompatible face should stay hidden. Wait for redraw before stamping again.

### Diagnostics

Open **Diagnostics** at the bottom of **Draw** or **Convert & Export**. The window stays centered while you scroll through the report. **Refresh** takes a new snapshot. **Copy full report** puts the whole snapshot on the clipboard, including lines outside the visible area.

After enabling a conversion in Penumbra and redrawing, refresh the report. Under **Your character**, look for **Sharpie layout** beside the face number or body piece you converted. Saving a PMP alone leaves the original layout active.

The report includes the target type, any placement restrictions, the last aimed surface, Face Sync, counts retained after travel, current mark counts, recent placements and the latest converter scans. It includes race, sex and face number when available. Sharpie excludes names, paths, keys, layout identifiers and artwork and does not upload the report.

- **Compatibility summary** shows whether Sharpie found one usable face material and any body skin on your current character. A verified material still needs a usable mesh. A converter scan checks the model and all three maps.
- **Current face materials** lists each loaded section, the shader category, texture count, binding and any rejection. The usual primary material ends in `_fac_a.mtrl`. Custom names need additional evidence from the active skin, base texture and model. Eye, teeth and accessory labels are hints.
- **Tagged face maps** indicates that Sharpie recognized an identifier after a face map’s role. Check the primary section for **base verified**. A missing resource or binding (`FACE-BIND-003`) can recover after loading. Conflicting assignments (`FACE-BIND-004`) and unrecognized declarations (`FACE-BIND-008`) need a closer look at the material. Use **Copy full report** to share the result without file names.
- **Map edges** lists each face texture’s edge mode and the source of the check. **UV edge** shows the affected detail level, mesh, coordinate limits and counts for vertices and expression references. Look for `edgeHandling=per-map` when a new border is prepared.
- **Pairing** shows which providers responded, how many entries matched players, how many pairs Sharpie linked, how many it found in range and how many other targets appeared. Paint permission is a separate count. If you use only one provider, the other can show **no response**. These counts stay local unless you share the report.
- **Recent failures** keeps the latest six unsuccessful actions in memory, newest first. A later successful stamp leaves these codes available. Compare the code under **Last face scan** with the current materials after a redraw.
- **Target at click** shows the selected surface, whether the cursor crossed any projected face triangles, how many face samples got ink and whether a face texture was applied. Sharpie can detect some texture replacements and reattachments while a mark is active. It cannot confirm the pixels you see in game.
- **Draw changes** are sampled twice a second while Studio is open and checked during conversion. Model, material or texture changes can occur together. Face scans and saves retry missing model or texture data up to five times over about two seconds. A changed scan still requires a rescan. Competing face materials and conflicting samplers block conversion.

- **Own layout check** describes the last surface you checked on yourself. Mirrored means that both sides share texture space. Converted means a Sharpie layout is active. Naturally asymmetric means the check found no shared samples. Unknown includes incomplete checks and ambiguous overlap.
- **Last incoming layout check** describes the last comparison for a synced face mark. Matching means the face layouts agree. Both can still be mirrored. The active texture counts use the plugin’s recorded state. A retained mark may be waiting for a texture, a link, a free slot or a redraw.
- **Last face scan** and **Last body scan** keep separate snapshots. A warning appears alongside its technical reason. A redraw can make the snapshot stale even if you kept the same mods. Rescan the original if you need a fresh check.
- **Scan details** include the source category, material section, first 16 matching mesh indices, geometry, expression and stream counts, UV overlap samples and skipped empty sections. **Mesh materials** maps the first 24 mesh indices to material slots. **Mesh coverage** counts empty meshes, declared UV channels and bone tables across the model. A stopped scan shows the failing check and the stages reached. Texture sizes, formats and usable levels appear only for maps the converter read. Pieces sharing maps refer to the first converted copy.
- **Timing** shows the longest measured stamp or conversion stage. The stamp calculation separates texture reads and projection from the remaining worker time. A large frame gap can include unrelated game activity.

With automatic targeting, `faceUV` and `bodyUV` show separate dimensions and coordinate ranges. They can include nearby triangles hidden behind the selected area. `face=1` means ink reached a face sheet. For a miss, `faceStage` is the last check reached. In converter reports, `border=U`, `V` or `UV` identifies the padded axes. A result of `normalMips=1/11 invalidMip=1` means the full-size normal was retained and its first smaller level was invalid.

In a converter report, `baseMips`, `normalMips` and `maskMips` count the levels kept out of the number declared by the source texture. The index in `invalidMip` starts at zero for the full-size image. For example, `baseMips=7/10 invalidMip=8` can appear on a 256×512 BC7 map. The first seven levels fit both halves of the new layout. Level 7 is already too narrow to copy as whole compression blocks, and level 8 (1×2) failed validation. Each texture is checked independently.

For a slow first stamp, compare `pending` (time before placement starts), `rebuildWait` (whether an existing rebuild was in progress), `queue` (time waiting for the worker to start), `worker` (includes loading and projection), `handoff` (time before the game picks up the result) and `apply` (commit). If an operation is still queued after 250 ms, Sharpie can start it on a backup thread. `backup=1` means that thread claimed the work. An operation already running continues without a second attempt.

## Skin and stamp behavior

**Female Hrothgar skin.** To prevent the area around stamps from turning black on Rue+ and similar setups, Sharpie keeps color in pixels whose alpha channel is used for material data. It reads BC7 skins directly, including when the original texture has to come from the game’s graphics memory.

**Skin Copy.** Preview follows the active character’s texture redirects and checks installed mod files before reading them. Display-only textures stay out of the export. A missing or unverified file can still prevent a preview.

**Changing bodies.** Your header follows the drawn character when that information is available. If Sharpie detects a change in the body or skin mapping, affected marks stay listed in **Marks** as **Hidden on this body** or **Partly hidden**. Return to the original appearance to see eligible ink again. You can remove hidden marks and any timer keeps running. A redraw does not send another stamp.

**Limits.** These checks use the drawn model, declared skin texture, material variant and sampler settings. A compatible replacement can sometimes hide a mark. Two different layouts can also look identical to these checks. A received mark is associated with the first body on which this client successfully displays it. Different Penumbra collections can still show different results. Sharpie does not convert stamps between body layouts. Some vanilla bodies, including Lalafell, use the same texture coordinates on both sides. A stamp can appear mirrored there. For one-sided stamps, use **Convert & Export → Face & body conversion → Body** on supported equipment.

**Large textures.** Sharpie prepares the stamp in the background and limits temporary ink storage to the affected area where possible. It still needs to read and upload the skin. Wait for confirmation between clicks.

**Troubleshooting.** After a placement attempt, use **Draw → Diagnostics → Copy full report** at the bottom of the window. The stamp section includes the version, placement stage, texture dimensions, coordinate ranges, how the sampler was identified, the pixel source, skipped hair sections, sample counts, input mode and timings. Copying puts it on your clipboard. Sharpie does not send it. No character names, file paths, keys or artwork are included.

**Version check.** Version 0.2.10.1 keeps the same face and body sync formats as Official 0.2.10.0 and Testing 0.2.9.19. Face Sync needs a compatible service and clients. Older versions can still exchange ordinary body stamps. Reloading the plugin ends the current session.

**Try it with a friend.** Place a stamp with permission, wait for acceptance and have the artist leave the area. Have the connected wearer enter a venue, then meet up again. When the artist comes back, let the character finish loading. Check that the stamp stays visible, appears once under **Marks** and has its original time left. Remove it and check that it stays gone after another redraw.

**Come back to your stamp.** Once you and the wearer link again, Sharpie automatically restores your approved stamp with its original time remaining. You can remove it under **Marks**. Coming back 40 minutes after approval leaves 1 hour and 20 minutes. Seeing your old stamp gives you no new painting or sampling permission.

**New viewers while I’m away** starts off. Artists can turn it on under **Access → Sharing** before stamping. This lets the wearer’s eligible pairs see that stamp after the artist leaves, even without a link to the artist. **Private**, **Selected players**, blocks and the viewer’s display preferences still apply. Artists can end that extra access by switching the option off while connected. Turning it on applies only to future stamps.

**How resync works.** Sharpie keeps the original shared artwork in memory on the wearer’s PC. When a returning artist or eligible viewer needs it, the wearer’s plugin resends it through the sync service. The service checks the original artwork fingerprint, permissions and deadline before forwarding. It saves verification records without saving stamp images. New viewers can increase the wearer’s upload traffic. Closing Studio keeps sync running.

**Drive-by stamps.** An approved stamp can stay on you for up to two hours from approval, even when the artist leaves, teleports or logs out. A friend with **Always allow** can leave a stamp while you’re AFK. **Ask first** still requires you to review their work while you’re linked. The artist should wait for acceptance before leaving.

**Marks** shows the artist and time left for received stamps. Use **Remove** or **Block artist** to clear a stamp while the artist is away. As the artist, you can use **Withdraw my stamps on others** while connected, even after returning from a different area. This clears all your pending and approved stamps on other players in the sync service. It leaves self-stamps and exported copies alone.

**Privacy Mode** is the large shield switch at the top right of **Access**. Open `/sharpie` to review privacy the first time you use this version of the notice on a character. Your existing rules, designs and connection key carry over. Check your settings before enabling sync. New characters start with **All eligible pairs** for visibility and **Ask first** for painting.

## Artwork and stamps

**Official stamp previews.** Sharpie reads the verified PNG directly, retries a temporary load failure once and checks for visible ink before enabling **Add layer**. Use **Library → Official stamps → Reload** to rebuild a preview, or **Retry** after an error. Remove any old blank layer and add the stamp again. Reloading the preview leaves your drawing alone.

**Private imports.** Open **Import** and read the local-use notice. Select **I agree** to continue or **Cancel** to return to Draw. You can review the notice in Import. Sharpie remembers this choice on this PC separately from online consent.

Imported PNG, JPEG and supported WebP files stay on your character in this build. You can edit, save and export eligible artwork. You cannot stamp an import on another player or share it through Sharpie, even with permission. The same applies to tiny images, hidden layers, mixed drawings, flattened copies and older saves whose origin is unknown. Look for **Local only**. If a friend is selected, press **Select my character**.

**Start sharing again.** Delete each private layer in Draw. Hiding, erasing or clearing a layer keeps its private status because undo could restore the image. Deleting the last remaining private layer leaves a fresh sketch. A flattened private save cannot be separated into its original layers. Save your work before deleting layers.

**Library.** Choose **My artwork**, **Official stamps** or **Favorites**. Use **Recent** for the last eight personal designs saved or opened during this session. Personal drawings can be renamed, favorited, moved into folders and searched. INK2 files require 0.2.5.0 or later. Old INK1 files still open as local only. Back up your Designs folder before switching clients.

**Sharpie Originals.** Connect once, open **Library → Official stamps**, then choose **Add layer** beside **RAWR! Hands Off My Man!** by Mendeko in Expressions (SO-0001). The credit appears in the Library. Only the artwork goes on the character. Normal consent applies. Adding any imported image makes the whole design private. Saved copies and edits are personal artwork.

While connected, Sharpie fetches catalog images automatically from a dedicated Cloudflare host. The host sees ordinary network metadata including your IP address. No character identifier or key accompanies the request. Sharpie checks the file size and SHA-256 before opening each image. Verified cached artwork works offline. If the download fails, reconnect and use **Retry** in the Library.

The sync service delivers eligible projected artwork. Sharpie applies import restrictions on this PC. Separate exports, other plugins, modified clients and older releases are outside these controls.

## Install or update

1. Save your drawing in **Library** and back up your Designs folder. In `/xlsettings`, go to **Experimental → Custom Plugin Repositories**. Add the following address if it is not already listed and save.

   ```text
   https://raw.githubusercontent.com/mendeko/Sharpie-Test/main/pluginmaster.json
   ```

2. In `/xlplugins`, install or update **Sharpie Studio** by **Mendeko**. Use the regular repository above and leave **Receive plugin testing versions** off for Official. Keep one copy enabled.
3. Once your character is in the world, type `/sharpie` and check the title for **0.2.10.1**. Use the arrow beside **X** to collapse the window. You can continue placing a stamp while collapsed. Press **Esc** while aiming in the game world to stop.

Studio starts closed. Type `/sharpie` to return to your last tab with your last layout, collapsed or expanded. Type it again or click **X** to close. Studio hides during area changes. Logging out or reloading the plugin closes it until you open it again.

## First time in Studio

Open `/sharpie` to choose **Stay offline** or **Enable sync**. You can draw, import images and stamp yourself offline immediately. **Privacy & sharing details** explains how pairing works and what sync sends.

The first time you go online with this notice, **Enable sync** unlocks after 30 seconds of visible review. You must click it to connect. If you start offline, turning off **Access → Privacy Mode** brings up the same countdown.

You only see this prompt if you have no saved choice for this character and privacy revision. Closing the notice without choosing keeps you offline and brings it back next time you open Studio. After you choose, Sharpie remembers your decision for this character and privacy revision on this PC. Use **Access → Review privacy choices** to see it again. Switching to a version with another privacy revision can prompt you again.

### Player-created artwork

Online, you may see explicit, offensive, hateful or disturbing images. Sharpie Studio does not review artwork before it appears. Please respect other players. You can block a player in **Access**.

**Access → What I see → Show artwork on other players** starts on. Turn it off to hide other players’ shared artwork, including their self-stamps. Sharpie clears these marks from your view and asks the service to stop sending them. Turning it back on requires fresh eligibility to see shared stamps again.

### Who can see stamps on me?

In **Access**, the wearer chooses the audience for approved stamps on their character. The wearer keeps approved stamps while their session lasts, up to the time limit. The artist’s local preview can disappear when they leave.

- **All eligible pairs** lets nearby linked players see self-stamps. While the artist is present, new viewers must be linked to both of you while you’re linked to each other. Blocks and the viewer’s own display preference still apply.
- **Selected players** opens **Choose viewers** below the buttons. Check the players you want to include. The same pairing rules apply. You can uncheck a saved player while they’re away.
- **Private** limits a shared stamp to you and its artist. Your own self-stamps stay on this PC. This differs from **Privacy Mode**, which disconnects sync entirely.

When the artist leaves, existing viewers can keep seeing the stamp. They must stay connected, linked to the wearer and allowed by the wearer’s settings. New viewers need the artist’s **New viewers while I’m away** permission. If the artist returns, anyone added through this option needs an ordinary link to the artist to continue viewing.

With the option on, Sharpie sends temporary codes for your blocked players to the sync service. The service uses these codes to exclude blocked viewers while you’re away. The option pauses if you have over 128 blocked players. Eligible viewers receive the artist’s matching code and stamp reference so their plugin can check local blocks before requesting artwork. The service never needs your character name or an image from your personal Library for that check.

Changes can affect existing shared marks immediately. Previously private self-stamps are never replayed. Imports always stay private. Choosing a viewer grants no permission to paint.

Official and Testing share the same sync service. If a friend is missing, compare version numbers and check that both players enabled sync.

## Save stamps as PNG

1. Place a stamp on yourself. Under **Marks → You → By You**, click **Export PNG** beside it. You can also open **Convert & Export → Save stamps as PNG** and select your stamps.
2. Choose **As placed** for the transparent layer at its original position and texture dimensions. The placement can look split where it wraps around the body. Lay the PNG over a matching UV layout without cropping, scaling or flipping it.
3. Select more stamps to combine them in the order you painted them. Each affected texture sheet gets its own file, such as `Face.png`, `Body.png` or `Legs.png`. Use **Next sheet** to check the previews. The checkerboard shows transparency.
4. For a single stamp, **Original drawing** gives you the visible 384 × 384 artwork as stamped, including Shade boost and before wrapping. This is the Studio canvas. To keep a larger imported source, keep the original image file.
5. Choose a name and location. One sheet saves as one file. For multiple sheets, choose a new folder name. Click **Open saved folder** to find the result.

PNG export works offline. It uses your current self-stamps and never adds the paper, underlying skin or other artists’ marks. Save while the mark is still present. A saved PNG stays on disk when you remove the stamp. The existing **Export stamped skin** option has separate permissions.

## Photo and shading tools

- **Import** shows the file limits, original dimensions and file size. The file picker has a wider scrollbar and larger rows. Choose a PNG, JPEG or supported WebP up to 24 MiB, 25 megapixels and 8192 pixels per side.
- For shareable drawings only, **Draw** shows an estimated maximum stamp size when you aim at skin. Until Studio knows the texture dimensions, it uses a labeled 4K estimate. The final result depends on detail, zoom, seams and placement. **Fit to share** changes the size of the next stamp. It leaves the canvas alone.
- An eligible stamp that exceeds the sharing limit triggers a warning under **Stamp** and a chat notice unless muted. Self stamps stay local. On another player, Sharpie removes the preview. Try the suggested size and place a new stamp. Ask again if the last placement used a one-time permission.
- **Allow softer copy** starts off and is available only for shareable artwork. Turn it on to keep a large placement if you accept less detail on the receiving screen. Sharpie tries lossless compression first and only fits the shared copy when needed. The local stamp and drawing keep their resolution. Very large placements can still exceed the safety limits.
- **Shade boost** starts at zero. Raise it to strengthen midtone contrast in the preview and new stamps. The Library saves your original ink. Layers now blend with more precision before rounding. Lighting and materials still affect color in game.
- **Marks** gives each stamp its own border. Hover over one of your new marks for the full design. Received marks show the projected ink. The extra preview stays local.

## Quick start

1. Open `/sharpie` and select **Draw**.
2. **Painting target** lets you choose yourself or a nearby player linked through PlayerSync or Lightless. A game target must meet the same rules. With **Ask first**, use **Ask to paint** before aiming or sampling Skin tone. A mint dot means both clients reported the pairing in Sharpie. It does not guarantee permission or successful delivery.
3. Hover over **Brush size** or drag the slider to preview the brush in the middle of the canvas. The turquoise ring shows the brush edge. The pink ring shows the eraser. Move back to the drawing to preview the size at your pointer. Scroll over the canvas to adjust it there. Draw with the left mouse button and erase with the right. Choose a swatch from **Basic colors** below the canvas. Click **Advanced colors** halfway down the right edge to slide out the full palette. Click the same tab to tuck everything away and keep your ink. Click or drag on the wheel to pick a color. You can also type a six-digit hex color, edit RGB and adjust saturation, brightness and opacity. Click the live swatch to copy its hex code. Use **+** to save a favorite and right-click a saved color to remove it. Favorites keep opacity on this PC. Recent shows up to six inks used this session.
4. Use **Paper** to change the background. Skin tone estimates the active diffuse texture before lighting. The background and hints stay out of the stamp. **Import** adds PNG, JPEG or supported WebP images as private layers. Use **Library** to save the visible artwork as a flattened design before unloading. Up to eight drawing layers fit on a 384 × 384 canvas.
5. Use **Stamp placement** to line up new stamps with the body. **Auto** clears manual adjustments. Dragging the alignment slider switches to **Manual**. Choosing another character restores **Auto**. Set the stamp size and rotation separately, then press **Stamp**. The mint line marks the top of your design. Click visible skin to place it. Shift inspects the projected mesh. Right-click off the UI or press Escape while aiming to finish. The header shows whose body you are viewing. Your stamps fill turquoise drops and other players’ stamps fill pink ones. Both count toward the same 13 spots.

New stamps include the seam padding and edge smoothing from 0.2.2.8 and performance changes from 0.2.2.7. Remove and place a picture again to apply the edge changes to an existing mark.

## Placement controls

In **Draw → Controls**, click the binding beside an action. Press a key, click the middle or a side mouse button, or scroll the wheel. You can hold Alt, Ctrl or Shift while doing this. Press **Esc** to cancel or right-click a binding to clear it.

| Action | Default |
| --- | --- |
| Shrink or enlarge | `[` or `]` |
| Rotate | `,` or `.` |
| Resize with the wheel | Alt + wheel |
| Rotate with the wheel | Ctrl + wheel |
| Rotate by 1° | Ctrl + Shift + wheel |
| Inspect the mesh | Hold Shift |

The **Shortcuts** switch at the top and the smaller one in **Draw → Controls** share one saved setting. It starts on. Switch it off to use the size and rotation sliders while keeping your bindings. Left-click still stamps and right-click or Esc still finishes.

While you aim in the game world, Studio tries to reserve your placement clicks and exact shortcuts. Unassigned inputs, including ordinary scrolling with the default bindings, pass through. Text entry, UI interaction and focus loss pause the override. FFXIV and plugins that read inputs independently may still react. Studio leaves other plugins’ settings alone.

## Requests and marks

Choose your painting rule under **Access → Who can paint me?**. Ask first requires permission to aim and sample skin tone, followed by approval of the resulting stamp. Everyone allows both automatically, subject to individual rules. Approved only shows marks from allowed artists and still prompts for individual Ask rules. Nobody removes incoming shared stamps and pauses individual paint permissions without deleting the rules.

Choose someone at the top to give them a rule. **Individual permissions** lists saved rules even when the player leaves, with a separate label for temporary decisions. Choose **Always block** to end the link, stop viewing their marks and stop sending yours to them. **Use default** clears their individual rules and applies the current default, which may allow them. **End session rule** restores any saved setting. Temporary choices end when you log out, change characters, turn on Privacy Mode or reload the plugin.

Saved rule names and home worlds stay on your PC. An older rule may show a short ID until you see the player again in Access.

An initial request contains no art. Allow one placement to permit aiming and local sampling for up to two minutes. Use **Revoke access** to cancel an unused grant. Session or permanent grants enable aiming, local sampling and automatic acceptance for that player. A request can be declined or reviewed later in Access while still linked.

If a stamp stays in **Marks** but disappears from the skin, let the redraw finish. Sharpie waits for the matching body part and avoids skin textures shared with another character. If the stamp disappears from **Marks** too, check the time left, connection and **Access** settings. A cache warning means the receiving plugin ran out of space for artwork. Remove an old mark or wait for space, then try the same picture again. A session block lasts until you end the rule or leave the session. Each placement is a new request. Changing pixels is unnecessary.

**Request alerts** has eight sounds with a louder maximum and finer control at low volume. Your saved volume stays the same. Start with the volume low and use **Listen** to compare Water drop, Glass bell, Double tap, Soft ping, Quill sweep, Ink bubbles, Star glint and Page turn. The selected sound and volume are saved per character. Mute all alerts silences sounds and suppresses automatic windows.

**Marks → Clear all** removes stamps on your body from every artist. Review the count and confirm. **Include locked marks** starts unchecked. Pending requests, new arrivals while you confirm, and marks on other players stay in place. Other viewers lose the shared marks you remove.

**Marks** puts you first, followed by the selected player and other nearby marked characters. Expand a row to see artists and stamps. You can lock and remove marks on yourself and your own marks on others. Locks help prevent accidental removal during the current scene. A lock cannot prevent expiry, blocking or withdrawal by the artist. Declined or removed incoming marks remain hidden by artist and stamp fingerprint on this PC, up to 2,048 entries. A new placement can have a different identity.

## Personal skin copies

For someone else's stamp, the artist must enable **Let others keep new marks** before placing it. Select yourself and choose marks under **Convert & Export → Export stamped skin**. Review the flat texture preview, then choose **Save stamped skin as .pmp…**. Enter a file name you’re comfortable seeing as the mod name in Penumbra. Click **Open saved folder** to find the new copy. Studio leaves the original and prior copies untouched. Only supported game textures and verified installed Penumbra skins for your own character are eligible. Sync caches and other players’ skins are excluded.

Each PMP contains a full personal diffuse texture. Use art and skins you have permission to use. Keep the package private. Import it as a new mod into your personal Penumbra collection. Leave your base skin enabled and give the copy higher priority. Clear live stamps to avoid double application. Check what your other plugins sync before enabling it. Disable the copy to return to the base skin.

## Privacy & data handling

Sharpie uses your character’s name and home world to create a matching code on your PC. Your permissions are saved on this PC.

When you connect, Sharpie sends your matching code, a connection key, pairing and permission details, and stamp artwork over an encrypted connection. Pairing uses temporary codes for nearby PlayerSync or Lightless pairs, including those who may not use Sharpie. Only mutual matches see each other online through Sharpie. Face artwork includes a short code identifying the UV layout, which can match across characters who use the same layout. Models, skin textures, conversion packages and sampled tones stay on your PC in Sharpie. Imported and mixed drawings remain local in this release.

**Your connection.** Cloudflare sees the public IP address of your connection when you sync or download official stamps. Sharpie uses this address to limit repeated attempts to connect. It does not share your IP address with other players. Official stamp downloads omit your character code and connection key.

| Action | Time available |
| --- | --- |
| Place one stamp after one-time permission | Up to 2 minutes |
| Review a pending stamp | Up to 15 minutes from placement |
| Share an approved stamp | Up to 2 hours from approval |

**Before approval**, losing the pair link cancels pending access and stamp requests.

**After approval**, the timer keeps running when the artist walks away, teleports, switches to Privacy Mode or logs out. The artist leaving never restarts the timer. Sharpie keeps received artwork in memory and sends the original approved copy again only when needed for an authorized view. Nothing is automatically added to your Library.

**To clear it early**, use **Remove** or **Block artist** in Marks. Changing paint permissions can also remove stamps. When the wearer’s sync session ends, received stamps clear. This includes going offline, logging out, reloading the plugin or losing the connection. A normal area change keeps the session while the same character stays connected. PlayerSync and Lightless report nearby pairs, so Sharpie cannot distinguish walking away from unpairing there. Use Sharpie’s own removal or block controls. Previously exported copies stay on disk.

With **Ask first**, you approve aiming and local skin tone sampling before anyone can paint you. You then review the finished stamp. Choose who can see approved stamps separately under **Access → Who can see stamps on me?** New characters start with **All eligible pairs**.

**You're in control**

- Closing Sharpie Studio leaves sync running if you enabled it.
- Turn on **Access → Privacy Mode** to stop sync and official stamp downloads. You can still draw offline. If you want your stamps off other players, withdraw them in Marks before disconnecting.
- To shut down Sharpie completely, disable **Sharpie Studio** in Dalamud with `/xlplugins`.

Choose **Access → Review privacy choices** to read the notice again. **Back** keeps your current choice.

<details>
<summary>Technical details</summary>

- **Matching.** Sharpie creates a repeatable code from your character’s name and home world. These codes are pseudonymous. Someone who knows both can recognize a matching code. Pairings come from the clients, and Sharpie cannot verify game account ownership.
- **Reconnecting.** Sharpie generates a random connection key for each character on your PC. Windows protects the saved key. The service keeps the matching code and a fingerprint of the key to recognize returning players. Neither has a scheduled expiry. Changing PCs or resetting plugin data can interrupt access.
- **Artwork.** Sharpie uses an encrypted WebSocket to send your viewing preference, cropped stamp artwork, placement and texture dimensions, approval decisions and permission to keep a mark. The sync service processes stamp images in transit for review and sharing. It stores a fingerprint of the approved packet, artist and wearer codes, viewer and permission details and the deadline to enforce changes and expiry. It never writes the shared stamp image to its database. For 24 hours after placement, it keeps the stamp code and the artist’s matching code to prevent duplicate submissions.
- **Nearby pairs.** Sharpie sends temporary codes for up to 64 nearby PlayerSync or Lightless pairs per update, including pairs who may not use Sharpie. The service keeps these codes with the active connection. Only reciprocal matches exchange permission settings. Blocking someone in Sharpie while online sends a connection-specific code so the service can revoke earlier deliveries.
- **Paint access.** An initial request under **Ask first** contains no artwork. The request and any one-time grant each expire within two minutes. One placement uses up the grant. The wearer then reviews the artwork. Session and permanent approvals allow aiming, local skin tone sampling and automatic acceptance.
- **Local rendering.** Sharpie reads locally available skin textures to display permitted marks. It can reuse decoded originals in memory on your computer for up to 20 seconds. The cache holds up to eight entries within 128 MiB and clears on a session reset. The **Skin tone** paper option samples a permitted target’s color for the drawing background. Skin texture pixels, the paper sample and local file paths stay out of the stamp. Other plugins handle their own data.
- **Saved copies.** Sharpie’s PMP exporter works on your own eligible skin. Keeping another artist’s stamp requires their permission. Only share pictures you have permission to use.

</details>

Each body holds up to 13 marks, including pending artwork. The sync service supports 128 connected characters and up to 64 nearby pair candidates per player. A stamp too large to share stays local on your own body. On another player’s body, Sharpie removes its preview.

## Build and verify

Use Bash with .NET SDK 10, NuGet package access or a populated cache, curl, sha256sum, zip and unzip. Set DALAMUD_HOME to an absolute directory containing matching Dalamud API 15 files, or the script will download and verify the pinned distribution. Run `bash build.sh` from the extracted folder. The out folder receives the compiled plugin, its manifest, license notices, a distribution ZIP and checksums. The packaged plugin uses a fixed revision of the quill icon. The installed plugin shows the /sharpie command in Dalamud’s command list.

The offline checks cover local photo placement, one-time grants, revocation, export restrictions, cleanup and ordinary sync. They use generated test data and simulated events. They check paper contrast, fill boundaries, lettering masks, undo, GPose actor matching, access changes and diagnostic reporting. Actual font rendering tests run on Windows. They cover browsing folders, custom filenames, invalid paths, cancelled conversions and simultaneous saves. They build and reread face and body PMP archives, verify private material references and shared texture sheets, project stamps on both sides, and check cancellation and changed equipment. They cover doubled face textures, repeated, mirrored and clamped borders, recovery of lower base, normal and mask levels, duplicated seam vertices, expression replacements across detail levels, original and converted projections, layout matching, mixed face and body packets and privacy checks. They exercise face material selection, joint transforms, cross-sheet painting, local privacy, export and redraw handling. Live facial animations and mod compatibility still need in-game verification. No live sync calls are made. They check automatic targeting, saved Face Sync choices, approvals and withdrawals during travel, original deadlines, startup, installer buttons, command handling, loading screens, logout, placement, scaling, rotation, controls, texture sharing, redraw detection, body slot selection after a skin change, UV seams, resampling, image transforms, saved ink, permissions, request behavior, mark management, message encoding and TEX/PMP output. Live testing still needs FFXIV, Windows audio, actual pairing, the service and Penumbra. Try a rotated asymmetric mark on yourself first. Then test an incoming request with the main window closed, review a deferred request and try a new skin copy.

Back up your INK2 files before using versions older than 0.2.5.0. Those versions skip INK2 files and may have different import restrictions. See [LICENSE](../LICENSE) and [the release notice](../NOTICE.md) for redistribution information.
