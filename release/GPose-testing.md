# Sharpie Studio 0.2.10.0 · GPose guide

**Official build · Dalamud API 15**

Save your drawing first. Reloading Sharpie clears temporary stamps. Run one copy of Sharpie and check the version in the title bar. This build uses Penumbra’s read-only parent lookup to connect the photo actor to a unique original player. Keep Penumbra enabled.

## What’s new in 0.2.10.0

In GPose, select yourself in **Draw** and choose **Create stampable actor**. Penumbra provides a temporary collection for the extra actor. Glamourer can copy your current look. New photo stamps stay in your local GPose scene and disappear when you leave. You can also try **Fill** and **Write** on Lilac paper, check appearance and model loading in **Diagnostics**, and use the updated face conversion checks.

**Save your drawing and leave GPose before updating.** Check that `/sharpie` shows **0.2.10.0** after the update. Keep one copy enabled.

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

**Stampable actor** in Diagnostics shows setup progress and which skin textures were separate. A surface can still be blocked if it is shared during placement. The counters for private rendering below describe the built-in copy. A Sharpie-created actor uses the regular texture swap. A zero count for private draws is expected on that actor.

### Checking the appearance and ink

- **Glamourer=full appearance accepted** means Glamourer accepted the request. Compare the actor with your character in the photo. You can still use the actor if Glamourer is unavailable or locked.
- **Setup** compares hair settings, customization, equipped armor and accessories, both dye channels and visibility settings. A difference gives the actor a short extra window to finish loading. If the settings still differ, Sharpie reports it and lets you stamp on verified skin. Compare hair meshes and hidden weapons visually.
- To test the opposite setting, turn **Weapon Visible** on, then remove and recreate the actor. Switching clears your temporary self-stamps.
- **Actor ink** counts rechecks that kept the existing images, images reattached after displacement and requests for a full rebuild. The counts alone cannot prove what was visible.
- If the stamp flickers, copy the report during GPose while the actor is still present. Note whether it affected the cheek, the shoulder or both, and whether the camera or equipment changed. Keep names, local paths, character files and artwork private.

### Reading the trace

- **Normal play** keeps your latest self-stamp for each surface. **GPose Render Inspector** records the photo session. **Stamp comparison** lines up the live entry and declared map for the same surface on you in both modes and on a permitted photo peer. An unsampled peer is fine. If you stamp again after exit, the normal comparison updates.
- **Aim** records your last hover and click per surface while using Stamp. The slot and section come from the hit triangle. A fallback mesh or a draw that changed after the pick is marked unverified.
- **Live entries** lists the material’s texture entries, even empty or unnamed ones. The catalog uses the aliases of the loaded scene. Each independent aim or binding row starts its own aliases. Match numbers only within their scope.
- **Binding** tracks the upload through redraws and attachment checks. **Initial** and **First change** show the entry list. Counts distinguish changes in the model, material, texture table, selected entry and GPU image. Sampling can miss brief changes. A change alone cannot identify what caused it.
- **Painted attached** means the direct handle pointed at the painted copy at the last resolved check. **Private source intact** means the original shared skin was still in place. For that route, check the private draw counters separately. **Released** is expected when you replace a stamp or leave GPose.

For example, **Body #0** means material section zero on the body model. **\*e0** marks the selected live entry and **d2** links it to declared map two. **s** and **t** show matching runtime IDs in the shader sampler and texture tables. An entry marked **other** has an unrecognized role. A dash indicates no match, a question mark means unavailable, and **multiple** indicates ambiguity. None of these labels authorizes a different texture selection.

### Reading the GPose Render Inspector

| Report line | What it tells you |
| --- | --- |
| **Loaded scene** | Counts player and client objects. A loaded character may be hidden or off camera. Model details cover the original character, the verified photo copy and up to one permitted peer. |
| **Model and texture labels** | Matching labels within one sample point to the same resource. For example, two different models can share one GPU image. The report counts all loaded model slots and examines material sections on paintable slots. |
| **Direct, base, normal, mask** | Direct checks the diffuse name against the live entries. The other columns use the shader package to look up the entry for each map. An absent direct match can be normal. **Base check** compares the shader lookup with Sharpie’s selected entry. A difference is a clue to investigate. An unknown or ambiguous mapping is inconclusive. |
| **Painted uploads** | Shows the latest Sharpie image for each surface. **Replay** rebuilds stored artwork, including after a redraw. **Stamp** is a new placement. **Private draw** supplies an isolated image on a render call. **Direct handle** uses the regular texture swap. |
| **GPU check** | Compares up to 16 changed pixels in the baked image with a readback of Sharpie’s own GPU copy. Each new upload gets a fresh result. The check waits at least 300 ms so rapid clicks can settle. Images over 32 MiB, missing samples, unsupported formats or an early exit can leave it incomplete. A match confirms only the sampled pixels. |

**GPose private draw** shows the model section and live entry prepared for each render call. For example, **Body#0/e1** means body section 0 and texture entry 1. **lookups=4/4** means four references agreed in Sharpie’s temporary draw data. Even a successful GPU check cannot confirm which image the game sampled for the final picture. **GPOSE-005** can still stop a placement when Sharpie cannot isolate the photo model.

The photo report stays in memory until the next GPose session or logout. Normal observations are tracked separately during the same login. It does not record names, file paths, native addresses, pixel values or screenshots in the report.

### How to read the experimental rendering checks

When your verified photo copy shares a skin with your regular character, Sharpie supplies a private copy of the material for two kinds of rendering calls. Each call gets a fresh view of the current pose and releases that view on return. The second call can look up the painted image even after the first has finished. The shared texture and original model tables stay untouched. Independent skins continue through the usual stamping path.

- **Binding=private draw** means the photo copy qualified for this check. If another character also uses the texture, the link is ambiguous or the renderer is unavailable, Sharpie can stop the stamp.
- **Sections** counts the model sections that share this skin. **Submitted** counts calls made with four matching references. **Returned** counts those that returned normally. These counts can differ while a draw is in progress.
- **Model passes** counts calls that received the separate model view. The following **returned** and **rejected** counts apply to that second call. **Model views** breaks preparation down by body part and section. For example, **Body#0=0** means Sharpie prepared no second view for that section. A positive count still needs a visual check. The game can draw another section of the same model.
- **Mismatches** counts draws that no longer match the captured material. **Bypassed** counts calls that passed the first check but could not use a separate model view. **Busy** counts cases where every temporary view was in use.
- **Replay** includes rebuilding existing marks after a redraw or undo. **Stamp** records a new placement. Each line describes the latest prepared image of that kind for that surface. If a mark is missing, include whether it was visible before entering GPose, while posing and after exit.
- For a second test, undo a photo stamp, redraw or change equipment, then exit and enter again. Confirm no duplicate, displaced or leftover stamps. Stop testing if you see instability.

### Reading the GPose section

- **GPose binding** compares the original character with the photo copy. Each surface keeps its latest attempt for you and for another player. **Self replay** covers attempts to display existing marks separately.
- **Material** is the live instance. **Resource** is its material definition. **Sampler** is a live texture entry. **Handle**, **kernel** and **GPU** distinguish the texture reference, the game texture object and the underlying graphics image. Two different handles can point to the same image.
- **Slot usage** shows where Sharpie found a reference. **Live unnamed** means an entry points at the handle but lacks a role label. A resource listing alone cannot prove which image the model draws. **Unseen** means the selected reference was absent in that slot. A separate match by image is labeled explicitly.
- **Isolation** explains the check that passed or stopped the stamp. **Unknown** means the evidence was missing. **Multiple** means there was more than one match. Neither authorizes a swap.
- **GPose comparison** pairs only the same surface on you and another player. **Not sampled** is normal during a solo test. **Applied** means the placement completed locally. For private draws, also check **submitted**. Check the result in the game.
- **GPose resources** tracks changes to your original and photo models, materials and texture bindings over time. A gap means a previously seen draw became unavailable at a sample. Brief changes between samples can be missed. After exit, the report compares the original draw with its entry state. It never prints native addresses or identifiers.

## GPose stamps stay in the photo

Only you see stamps you place in GPose. You can paint a verified photo copy of yourself or a friend who allows it. Your friend can stay in normal play or open a separate GPose session. Each photographer has their own temporary stamps.

- **Before you start**, check that everyone taking photos has Official 0.2.10.0 or newer, or Testing 0.2.9.5 or newer. Earlier builds can still send stamps from GPose. Marks sent before this update follow the usual removal and expiry rules.
- **During GPose**, regular marks still follow normal sharing, visibility and expiry. New photo stamps stay off the relay and out of stamp PNG and skin PMP exports. Imported artwork stays on your own character.
- **Ask First** still sends a permission request. One approval covers one placement. The existing permission can take up to two minutes to close. Watch the **Ask again** countdown. An approval can expire or be revoked while you take photos.
- **When you exit**, Sharpie removes the temporary stamps. Your screenshots and drawing canvas are separate. Losing a connection, changing actors or losing access can clear photo stamps earlier.

## If you saw “Actor unverified”

Enter ordinary GPose with Penumbra enabled. No permission changes are needed for your own character. This build can match a photo copy with incomplete details to its original player. It also checks the original player again when recovering ink after a redraw.

Open **Diagnostics** after the scene settles. For two participating players who are linked and both in the photo, look for **verified=2** and **identity conflict=0**. The **paint allowed** count covers other players. A zero there does not prevent painting yourself.

- **GPose matches** shows how many copies have complete details. When a home world is missing, a unique matching name can corroborate a direct parent link. When a name is missing, Sharpie requires a matching player ID alongside the direct link.
- **Photo details** distinguishes missing information from conflicting names or worlds. A missing field can be normal. A conflicting field blocks the match.
- **GPose skipped** counts players without a photo copy and cases where the evidence was insufficient, an actor overlapped or the object slot changed. Duplicates appear under **ambiguous**.

If it still fails, copy the lines from **Photo actors** through **GPose skipped** and **Last GPose issue**. These lines contain counts and short descriptions. Leave character names and screenshots out of the report.

## Black ink on Lilac paper

**Draw** opens with black ink on soft Lilac paper. Choose **Paper → Midnight** for the original dark canvas. Paper only changes your view. Your stamps, saved drawings and PNGs keep their transparent areas.

Thanks to [Chomuqo](https://github.com/Chomuqo) for [Fill, Write and black ink](https://github.com/mendeko/Sharpie-Test/pull/9).

- **Fill**. Draw a closed shape on one layer. Select a color, choose **Fill** and click inside. Outlines on other layers let ink through.
- **Write**. Type one line, hover over the canvas to preview it and scroll to resize. Click to place the lettering as ink. Sharpie uses Segoe Print on Windows and shrinks long lines to fit.

Both tools use your current color and opacity. **Undo** removes one fill or line at a time. To change a line, undo it, edit the text and click again.

## Two-screen test

1. Place an ordinary mark before entering GPose. Note its position and timer. Ask a friend to stay in normal play. Enter GPose, open `/sharpie` and check the existing mark before drawing. A shared skin can prevent a mark from displaying.
2. With permission, place a small star on the friend's photo copy. You should see the star. Your friend may see an access prompt. They should never see the star on their screen or in Marks. Repeat with each of you in your own GPose session.
3. Try a line across the jaw and neck. Check **Marks** for **GPose only**. **Undo last stamp** should remove both pieces together and stop before the original marks. **Clear pose** clears only temporary stamps on yourself. Removing a specific regular mark or withdrawing shared stamps still affects normal play.
4. Try a camera change and a redraw. Check **Diagnostics** for **Photo stamps** and **Outgoing**. A successful photo placement should increase **created** while **queued** stays at zero. Check that the new mark is absent from both export lists.
5. Exit, wait for the world character to reload and refresh Diagnostics. Check **remaining=0** and compare the original marks and expiry times. Re-enter and check again. Outside GPose, place a regular stamp with permission and verify ordinary sync still works.

**If self-stamping stops with GPOSE-005**, Sharpie detected a shared texture and cannot isolate the photo copy. Changing permissions will not fix a shared texture. Report whether the problem affects your face, body or both.

## Additional checks

If you use pose tools, try them separately after the basic test. Change the camera, redraw a character, add a duplicate, then remove it. Try losing the connection and reconnecting. If identity or texture ownership is unclear, Sharpie should pause painting on that actor. Stop testing if a mark appears on the wrong character.

## Reporting a problem

Use **Diagnostics → Copy full report** to include the inspector and the GPose sync section. Include the tool used, what you did and what you saw. A short report can be just the code, test step and whether it affected yourself or a friend. Leave out names, file paths, account details and private artwork.

**Active** counts marks with all their texture pieces attached locally. **Created** counts new photo stamps for this session. **Remaining** counts those still stored. **Queued** should stay at zero for photo stamps. Replies and incoming activity can still reflect regular artwork. Camera and bone readings are sampled while aiming. The latest session summary stays in memory until the next session or logout.

| Code | What to check |
| --- | --- |
| GPOSE-001 | Check the current match counts, Photo details and GPose skipped. Keep Penumbra enabled. |
| GPOSE-002 | Multiple possible matches. Remove the extra copy and try again. |
| GPOSE-003 | Camera projection unavailable or inconsistent. Try the default camera. |
| GPOSE-004 | No usable skin surface. Try visible skin after the redraw. |
| GPOSE-005 | Check GPose self stamp and GPose binding for shared or unverified textures. |
| GPOSE-006 | Placement stopped. Include the Last stamp result. |
| GPOSE-007 | A stored mark has no active texture. Check equipment and layout. |
| GPOSE-008 | Artwork has not recovered after a redraw. |
| GPOSE-009 | The existing access check stopped placement. |
| GPOSE-010 | Duplicate or stale artwork was observed after exit. |
| GPOSE-SYNC-001 | A previously linked pair disappeared. Check Pairing. |
| GPOSE-SYNC-002 | Painting access changed, including normal use of a one-time grant. |
| GPOSE-SYNC-003 | Outgoing submission failed or the relay rejected a stamp. |
| GPOSE-SYNC-004 | Incoming artwork was skipped. Check eligibility and limits. |
| GPOSE-SYNC-005 | Approved artwork lacks a matching active texture. Check layout and visibility. |
| GPOSE-SYNC-006 | After exit, links or approved artwork had not fully recovered. |

These observations can include expected changes, such as an expired grant or a friend leaving range. A code alone does not establish a bug.
