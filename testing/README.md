<p align="center">
  <img src="../studio-icon.png" width="64" height="64" alt="Sharpie Studio quill">
</p>
<h1 align="center">Sharpie Studio · Testing 0.2.9.17</h1>
<p align="center">
  <a href="#get-the-update">Install</a> ·
  <a href="../release/README.md">Official guide</a> ·
  <a href="../README.md#sharing--privacy">Privacy</a> ·
  <a href="#what-to-report">Test checklist</a> ·
  <a href="#downloads">Downloads</a>
</p>

## Get the update

**Save your drawing first.** Reloading Sharpie clears temporary stamps. In `/xlplugins`, enable **Receive plugin testing versions** for Sharpie Studio on the [regular repository](../README.md#install-in-dalamud) and update. If you already use the [separate Testing feed](pluginmaster.json), update there. Keep one copy enabled. Check that `/sharpie` shows **Testing 0.2.9.17**. Official stays on **0.2.9.0**.

## Testing GPose self-stamps

**In GPose, select yourself in Sharpie → Draw and press Create stampable actor.** Sharpie creates a second character beside you. Keep Penumbra enabled. Sharpie handles the actor itself, so you can try this with no posing tools installed and no character file to import.

**New in 0.2.9.17** · Sharpie asks Glamourer to copy your current equipment and customization together. This includes hairstyle and color, facial settings, gear, dyes and visibility settings for weapons, hats, visors, ears and crests. A weapon hidden in Glamourer should stay hidden on the new actor.

Set your look before creating the actor. Sharpie takes one snapshot. To pick up later changes, remove the actor and create another. Glamourer is optional. If it is unavailable or locked, Sharpie uses the appearance copied from the game. Scaling and effects from other plugins may differ.

This is an experimental native actor. The built-in GPose character stays in place. The new actor may differ in pose, scaling or appearance. Save your drawing before updating. If the client becomes unstable or a mark lands on the wrong character, stop testing and return to Official.

1. If you use Glamourer, choose a distinctive hairstyle and color, then turn off **Weapon Visible**. Note the hat, visor, ears and crest settings. In normal play, put a dot on an exposed shoulder and another on your cheek. Check both.
2. Enter GPose, open `/sharpie` and use **Create stampable actor**. Wait for the message next to the button. Compare the hair, face, outfit, dyes and visibility settings. Check that the weapon stays hidden. Check the two dots on the **new actor** before stamping. Note which dots appeared.
3. Stamp a star beside each dot on an available surface. Hide the UI, move the camera and check both characters. Watch each stamp for 15 seconds with a still camera, then zoom in and out. Only the new actor should have stars.
4. Leave GPose. The extra actor and its stars should disappear. Your regular dots should keep their original timers. Wait a few seconds, then use **Diagnostics → Copy full report**. Mention any appearance differences, flicker or missing marks.

**Remove stampable actor** returns you to the built-in GPose character. Switching clears GPose-only stamps on yourself. You can also cancel during setup. Sharpie uses a temporary Penumbra collection and temporary local copies of the skin materials and color textures. It cleans these up when you remove the actor or leave GPose. Original files stay unchanged.

See the [GPose test guide](GPose-testing.md).

## GPose stamps stay in the photo

Only you see stamps you place in GPose. You can paint a verified photo copy of yourself or a friend who allows it. Your friend can stay in normal play or open a separate GPose session. Each photographer has their own temporary stamps.

- **Before you start**, check that everyone taking photos has Testing 0.2.9.5 or newer. Earlier builds can still send stamps from GPose. Marks sent before this update follow the usual removal and expiry rules.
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

Keep Penumbra enabled. Place a small mark on your cheek and another on your shoulder before entering GPose. Check both marks in the photo first. Then open `/sharpie`, look for **GPose active** and try a fresh stamp. Move the camera and check the placement again.

Try a paired friend with their usual painting permissions. Sharpie checks the original player's access and uses the verified photo actor for painting. An ambiguous actor or a texture shared with another player can pause placement. Imported artwork stays on your own character.

When you leave GPose, check that the new photo stamps disappear and the earlier marks remain once each. In **Diagnostics**, compare GPose and GPose sync before, during and after the session. See the [test steps and diagnostic codes](GPose-testing.md).

## Face scans and pairing

If you could stamp a face but the conversion stopped at a texture edge, try **Convert & Export → Face & body conversion → Face → Scan my face**. Sharpie now checks how each texture handles its edges. A small crossing can work even if the three maps use different settings. When Sharpie cannot verify a required setting, it stops the conversion and leaves your originals alone.

If your Sharpie layout is already active, a green message tells you where you can draw. You can keep using your existing conversion.

If a friend disappears from **Painting target**, open **Diagnostics** and select **Refresh** while the issue is happening. The **Pairing** section shows the counts at each step from the provider response to the target list.

## Export options

| In Convert & Export | Choose this when you want to… |
| --- | --- |
| **Save stamps as PNG** | Keep your own stamps on a transparent background. Pick **As placed** for one PNG per skin texture, or select one stamp and choose **Original drawing** for the 384 × 384 artwork. |
| **Export stamped skin** | Preview your skin with selected marks and save a new Penumbra mod. A friend’s stamp needs their permission to keep it. The file name becomes the mod name. |
| **Face & body conversion** | Fix stamps appearing on both sides. Scan your usual setup and save a separate mod for the supported face or body. It contains no stamps. Your originals stay untouched. |

### Choose where to save

1. Browse with the shortcuts, drives, **Back** and **Up**, or paste a full folder path into **Save in**. Choose **Go** to see its subfolders.
2. To make a folder, select **New folder**, enter its name and choose **Create & open**. This creates the folder immediately. Cancelling the export leaves that folder in place.
3. Enter a file name. Sharpie adds the extension. If you export more than one PNG, name the new folder for the set. If a name is taken, choose another. **Cancel** closes the dialog without exporting.
4. Click **Save**, then **Open saved folder**. The last location is kept in memory for the current session. Choose a private location for personal mods. Your folder path stays out of the package and Diagnostics.

Renaming a conversion PMP leaves layout detection intact. **Saving a PMP does not install it.** Import it into your personal Penumbra collection, keep the usual mods enabled, give the copy higher priority, enable it and redraw. To go back, disable the copy and redraw.

[Face Sync](#face-sync) · [Changing areas](#taking-stamps-into-a-venue) · [Conversion](#face-and-body-converter) · [Diagnostics](#diagnostics)

## Face Sync

In **Draw**, pick your target, choose **Stamp** and aim. Sharpie automatically checks both the face and the body. The primary face material can include the lips. A stroke across the jaw and neck uses one of the 13 spots, even when it touches two textures. **Undo last stamp** removes both parts together.

**Access → Face Sync** starts on. Sharpie saves changes for the current character on this PC. Testing 0.2.7.7 only kept this switch for the current connection, so there is no old switch value to carry over. Your choice to connect, your audience and your painting permissions still apply.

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

## Taking stamps into a venue

When you teleport or enter housing, Sharpie releases the old textures and holds your own artwork and approved incoming stamps in memory. Once the same character returns, it checks the new skin and restores compatible stamps. The original countdown keeps running during loading. A received stamp with 35 minutes left before a one-minute load has about 34 minutes left afterward. Locks stay in place. Unfinished placements, pending requests and unused one-time permissions end when links drop.

Sharpie checks nearby links again. A newly eligible viewer can receive the approved artwork from the wearer. **New viewers while I’m away** still requires the artist’s permission. Removed, withdrawn and expired marks stay gone.

The wearer must stay connected to retain received stamps. Logging out, switching character, unloading Sharpie or losing sync ends that session. If Sharpie cannot verify the returning character within two minutes, it clears the suspended session. Nothing is written to disk for travel.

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

## Face and body converter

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

## Diagnostics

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

## What to report

For missing GPose stamps, include the **Stampable actor** line, the [GPose Render Inspector](GPose-testing.md) and a short note about what you saw.

1. On a face that previously stopped at **MODEL-UV**, check whether the scan reaches **Ready**. Try a small arrow on one cheek after enabling the new PMP. Blink, smile and zoom out. Check both cheeks for duplicated ink or changes in shading.
2. Try a previously working face or sculpt and a body stamp. If anything looks different, include **Last face scan** or **Last body scan** and your version.
3. If a target disappears, compare **Pairing** while the list is empty and after it recovers. Mention whether one or both people saw the problem.

Try a body mark, a letter on one cheek and a line across the jaw and neck. Check that one undo removes the whole line. With a friend, note the remaining time on an approved mark, enter a venue and check **Marks** again after the redraw. Look for duplicates, missing ink or a restarted timer. Try withdrawing a separate mark while the wearer loads.

If something disappears, compare the counts retained on return with the current counts in **Diagnostics**. Include both client versions and whether the wearer stayed connected. A retained stamp may be hidden until a compatible skin loads.

[Report a problem](https://github.com/mendeko/Sharpie-Test/issues/new) with the steps, the expected result and what each person saw. Review the diagnostics before posting. Keep personal files, PMPs, artwork, names and full logs private.

## Downloads

**Testing 0.2.9.17** · [Plugin ZIP](SharpieStudio-0.2.9.17-dist.zip) · [Matching source](SharpieStudio-0.2.9.17-source.zip) · [Checksums](SHA256SUMS)

The source ZIP includes the guide, tests and build instructions. To return to Official, use the regular repository, turn off **Receive plugin testing versions** and check the installed version in `/xlplugins`.

**Sharpie Studio © 2026 Mendeko** · [GNU AGPLv3](../LICENSE)
