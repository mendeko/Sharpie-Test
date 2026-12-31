<p align="center">
  <img src="../studio-icon.png" width="64" height="64" alt="Sharpie Studio quill">
</p>
<h1 align="center">Sharpie Studio · Testing 0.2.10.10</h1>
<p align="center">
  <a href="#get-the-update">Install</a> ·
  <a href="../release/README.md">Official guide</a> ·
  <a href="../README.md#sharing--privacy">Privacy</a> ·
  <a href="#what-to-report">Test checklist</a> ·
  <a href="#downloads">Downloads</a>
</p>

**Testing 0.2.10.10** adds an experimental fix for narrow lines down the back and shoulders on new stamps. Official remains on 0.2.10.1.

## Try the seam test

1. Save your drawing and leave GPose before updating. Check that `/sharpie` shows **0.2.10.10**.
2. In normal play, remove your old test mark. Place **one fresh solid pink stamp** across your own spine and shoulders. Look for a line down the back or stray pink on your hands.
3. If a line remains, copy **Diagnostics → Last stamp** and the **Torso edge** line if present. A close-up helps identify where the line is.
4. Undo the mark and check that your skin returns to its previous appearance.

### How it works

Some models use the same texture space for the hands and the edge of the torso. Where a visible join has ink on both sides, Sharpie can now copy up to two pixels of color and opacity beyond the torso edge on a separate texture. Only the verified torso draw on your own character can use that copy. Face stamps, existing marks, exports, GPose and the version other players receive keep their previous behavior. After a model change, the additional margin can disappear. If Sharpie cannot verify the model or material, the regular stamp still uses the previous seam handling.

### Reading Diagnostics

- `thinAfter` measures the regular stamp. `torsoPixels` counts the extra pixels prepared for the torso. `torsoThin` counts remaining weak samples on opaque joins in that copy. A value of −1 means no separate margin was computed.
- `torsoDraw=private` means the renderer received a separate torso texture. The **Torso edge** line reports how many material and model calls returned. Only the in-game view can confirm the result.
- `no-edge` means no eligible margin was added. `binding`, `mesh` or `changed` means the draw could not be verified. `unavailable`, `upload` or `size` indicates a renderer or resource limit. `torsoLimited=1` indicates that a work or size limit affected the pass.

## Check the preview and body seams

1. Draw a thin pink line on the checkerboard and enlarge **Canvas**. Check for a dark outline around the stroke. The preview uses a separate display copy. Your artwork and PNG export keep their original pixels.
2. Place a **fresh** solid pink stamp across your upper back and look along the spine and shoulders. Undo the test stamp, shift your aim sideways and try again. Older marks retain their original placement data.
3. If a line remains, copy **Diagnostics** immediately after placement. **Last stamp** includes how many body samples Sharpie rechecked, how many were visible and how much padding it added beside the skin texture edges.

## Try the Layers drawer

1. Open **Canvas**. Look for a small pink arrow halfway down the right edge. It points left to open Layers and right to close it. The **Layers** button on the left also toggles the drawer.
2. Select a layer, close the drawer and reopen it. Check that the selection, opacity and rotation stay the same. Resize the window and check that the tab stays centered.
3. Close the drawer. Add a stamp or place text. The drawer should stay closed. Save your work before reloading the plugin to check that Sharpie remembers your choice.

## Try the new Canvas

- Drag a pink slider handle or Ctrl-click the track to type a number. Watch the mint value. Select the last solid swatch before the checkerboard to preview your design on dark plum paper.
- Select a layer card, then click its eye to hide or show it. Use the arrows below the list to reorder, the overlapping squares to duplicate, the pencil to rename, the corners to toggle handles and the bin to delete with confirmation.
- Check **Active layer** and **Whole stamp** separately. Rotate one layer first, then rotate the combined design for placement. **Alignment** is beside the converters.
- Choose the square for black ink or right-click it for a custom color. **Advanced colors** opens the full palette.

1. Open **Stamp Collection → Official stamps**. Check the box on Petal Frog to favorite it. Add the frog and a flower as separate layers. Choose **Move** and drag each layer by its box. Resize from a corner and rotate with the round handle. Hold Shift for 15° steps.
2. Try **Shade boost** on just the flower. Select **Apply to all** to give each layer the same value. Check opacity, flip, undo and redo.
3. Drag **Brush size** and **Eraser size** to check the live rings. Choose **Write** or press **T** with shortcuts enabled. Pick ink and a font. Left-click to place a separate text layer or right-click to cancel. Select a text layer to **Edit text**.
4. Choose **Save**. Pick or create your artwork folder. Look in **Stamp Collection → My artwork**, reopen with **Edit layers** and try **Save as new**. Check that choosing **Cancel** at the delete prompt keeps your file. Test deletion on a disposable duplicate.
5. Choose a skin tone and **Export PNG**. Check that transparent areas stay clear. Select **Use on self** on a saved design, then **Preview stamp** on Canvas. Left-click to place and right-click in the world to finish. Check the result under **Manage Marks**.

**Keep your artwork folder backed up.** Sharpie remembers your selected folder. Choose **Open folder** or **Change folder** under My artwork. Switching folders leaves your existing files in place. This build opens legacy .ink files as one layer. Official 0.2.10.1 cannot open the new .sharpie files. Imported art stays local, including hidden layers.

Sharpie creates a second actor beside your usual GPose character. The extra actor needs Penumbra. Glamourer can copy your current appearance. You can use this feature without Brio or an imported character file.

**Earlier improvements** · A short redraw gives the actor time to recover. Sharpie rechecks the actor before removal, retries stalled sync connections and preserves unreadable permissions when you save new choices. See the [inspection checklist](GPose-testing.md#what-to-inspect) and [local recovery details](GPose-testing.md#recovery-on-this-pc).

## Get the update

Save your drawing and leave GPose before updating. Reloading clears temporary stamps. Keep one copy enabled.

- **For the latest Official build**, follow the [regular installation steps](../README.md#install-in-dalamud). In `/xlplugins`, update Sharpie Studio and check that `/sharpie` shows **0.2.10.1**.
- **If you installed from the regular repository**, keep it enabled. In `/xlplugins`, right-click Sharpie Studio, check **Receive plugin testing versions**, then check for updates. After updating, open `/sharpie` and look for **0.2.10.10** and the **Canvas** tab.
- **If you already use the dedicated Testing repository**, the address below also serves **0.2.10.10**. Enable just one Sharpie repository at a time.

```text
https://raw.githubusercontent.com/mendeko/Sharpie-Test/main/testing/pluginmaster.json
```

## Testing GPose self-stamps

Set your look first. This build asks Glamourer for a single snapshot of equipment and customization, including hairstyle, colors, dyes and visibility settings. If Glamourer is locked or unavailable, Sharpie uses the game appearance. Other appearance effects may differ. Recreate the actor to pick up later changes.

| Step | What to look for |
| --- | --- |
| 1. In normal play, put a dot on your cheek and one on an exposed shoulder. | Both dots should be visible before entering GPose. |
| 2. Enter GPose and check the built-in character. In **Canvas**, select yourself and click **Create stampable actor**. | Check the existing dots on the **new actor** before adding any ink. Compare hair, outfit, dyes, hat, visor and weapon visibility with the setup line in **Diagnostics**. |
| 3. Add a small star beside each dot. Hide the UI and move the camera. | The stars should stay on the new actor. Watch for flicker for 15 seconds at two zoom levels. |
| 4. Select **Remove stampable actor** or leave GPose. | The extra actor and its stars should disappear. Check the original dots and their timers. |

Sharpie uses a temporary Penumbra collection and local copies of skin materials and color textures. Your source files stay unchanged. Removing the actor clears your photo-only self-stamps. Stop testing if the client becomes unstable or a mark appears on the wrong character.

## GPose stamps stay in the photo

New GPose stamps stay in your local scene. Painting on another player still uses their existing permission. A permission request can reach them. Check with a friend in normal play that they see no new GPose ink.

[Full GPose checklist](GPose-testing.md) · [Actor verification](GPose-testing.md#if-you-saw-actor-unverified) · [Two-screen test](GPose-testing.md#two-screen-test) · [Render inspector](GPose-testing.md#reading-the-gpose-render-inspector)

## Other changes

- Draw with black ink on Lilac paper. Choose **Midnight** in the preview dropdown for the dark canvas. [Try Fill and Write](GPose-testing.md#black-ink-on-lilac-paper). Thanks to [Chomuqo](https://github.com/Chomuqo) for [the contribution](https://github.com/mendeko/Sharpie-Test/pull/9).
- If a face conversion stopped at a texture edge, try a fresh scan with your usual setup. Check **Map edges** and **Last face scan**. An active Sharpie layout is ready for drawing.
- For daily use, see [exports](../README.md#save-your-work), [Face Sync](../release/README.md#who-can-see-a-face-stamp), [changing areas](../release/README.md#taking-stamps-into-a-venue) and [privacy](../README.md#sharing--privacy).

## What to report

Open **Diagnostics** while the issue is happening. Use **Refresh**, then **Copy full report**. Review the text and share only the relevant lines in a [bug report](https://github.com/mendeko/Sharpie-Test/issues/new). Include the build, what you tried and what appeared. Leave out names, local paths, full logs, settings, artwork, mod files and keys.

| Symptom | Useful details |
| --- | --- |
| Missing ink or flicker | **Stampable actor**, **GPose Render Inspector**, face or body, which character you checked, and whether old dots or new stars disappeared |
| Slow first stamp | **Model loads** and **Last stamp**, including read and parse times |
| Missing friend | **Pairing** during the issue and after recovery, plus what each player saw |
| Mirroring or conversion issue | **Last face scan** or **Last body scan**, with the affected side and any shading changes |
| Marks missing after travel | Counts before and after the area change, remaining timers and whether the wearer stayed connected |

## Diagnostics

<details>
<summary>How to read the fields, texture checks and timings</summary>

Open **Diagnostics** at the bottom of **Canvas** or **Convert & Export**. The window stays centered while you scroll through the report. **Refresh** takes a new snapshot. **Copy full report** puts the whole snapshot on the clipboard, including lines outside the visible area.

After enabling a conversion in Penumbra and redrawing, refresh the report. Under **Your character**, look for **Sharpie layout** beside the face number or body piece you converted. Saving a PMP alone leaves the original layout active.

The report includes the target type, any placement restrictions, the last aimed surface, Face Sync, counts retained after travel, current mark counts, recent placements and the latest converter scans. It includes race, sex and face number when available. Sharpie excludes names, paths, keys, layout identifiers and artwork and does not upload the report.

- **Compatibility summary** shows whether Sharpie found one usable face material and any body skin on your current character. A verified material still needs a usable mesh. A converter scan checks the model and all three maps.
- **Current face materials** lists each loaded section, the shader category, texture count, binding and any rejection. The usual primary material ends in `_fac_a.mtrl`. Custom names need additional evidence from the active skin, base texture and model. Eye, teeth and accessory labels are hints.
- **Tagged face maps** indicates that Sharpie recognized an identifier after a face map’s role. Check the primary section for **base verified**. A missing resource or binding (`FACE-BIND-003`) can recover after loading. Conflicting assignments (`FACE-BIND-004`) and unrecognized declarations (`FACE-BIND-008`) need a closer look at the material. Review the copied text before sharing an excerpt.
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

In a converter report, `baseMips`, `normalMips` and `maskMips` count the levels kept out of the number declared by the source texture. The index in `invalidMip` starts at zero for the full-size image. For instance, `baseMips=7/10 invalidMip=8` can appear on a 256×512 BC7 map. The first seven levels fit both halves of the new layout. Level 7 is already too narrow to copy as whole compression blocks, and level 8 (1×2) failed validation. Each texture is checked independently.

For a slow first stamp, compare `pending` (time before placement starts), `rebuildWait` (whether an existing rebuild was in progress), `queue` (time waiting for the worker to start), `worker` (includes loading and projection), `handoff` (time before the game picks up the result) and `apply` (commit). If an operation is still queued after 250 ms, Sharpie can start it on a backup thread. `backup=1` means that thread claimed the work. An operation already running continues without a second attempt.

</details>

## Downloads

**Testing 0.2.10.10** · [Plugin ZIP](SharpieStudio-0.2.10.10-dist.zip) · [Matching source](SharpieStudio-0.2.10.10-source.zip) · [Checksums](SHA256SUMS) · [Previous versions](../ARCHIVE.md)

The source ZIP includes the guide, tests and build instructions. To return to Official, use the regular repository, turn off **Receive plugin testing versions** and check the installed version in `/xlplugins`.

**Sharpie Studio © 2026 Mendeko** · [GNU AGPLv3](../LICENSE)
