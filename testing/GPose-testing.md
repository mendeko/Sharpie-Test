# Sharpie Studio 0.2.9.7 · GPose test guide

**Testing build · Dalamud API 15**

Save your drawing first. Reloading Sharpie clears temporary stamps. Run one copy of Sharpie and check the version in the title bar. This build uses Penumbra’s read-only parent lookup to connect the photo actor to a unique original player. Keep Penumbra enabled.

## GPose rendering rollback

Testing 0.2.9.7 removes the blurry screen overlay from 0.2.9.6. Stamps use the same skin rendering as 0.2.9.5. **GPOSE-005** can still block a stamp if Sharpie finds a shared texture handle.

Check an existing mark first. Try one small stamp on your shoulder. If a friend allows it, try their shoulder in the same session. Open **Diagnostics** and look for **GPose binding**. Sharpie keeps the last comparison for yourself and the last one for another player. You can share just those lines.

### How to read the comparison

- **guard** shows whether Sharpie detected a shared handle when preparing the click. The result can change before the stamp finishes.
- **original** and **photo** describe where Sharpie found the clicked handle on the original character and the GPose copy. **diffuse** means a live base color sampler points to it. **model reference** means only a material list confirmed it. **fallback** means only the fallback skin confirmed it. **unseen** means Sharpie did not find it on that character. **unknown** and **multiple** leave the comparison inconclusive.
- With a single confirmed diffuse binding on each character, **material**, **resource** and **sampler** compare the live material, its underlying material resource and the sampler entry. Separate entries can still point to the same texture handle. These checks only report observations.
- To compare a face as well, save the shoulder results before the next click. A redraw can change the bindings.

## GPose stamps stay in the photo

Only you see stamps you place in GPose. You can paint a verified photo copy of yourself or a friend who allows it. Your friend can stay in normal play or open a separate GPose session. Each photographer has their own temporary stamps.

- **Before you start**, check that everyone taking photos has Testing 0.2.9.5 or newer. Earlier builds can still send stamps from GPose. Marks sent before this update follow the usual removal and expiry rules.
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

Try Brio, Ktisis and Anamnesis separately after the basic test. Change the camera, redraw a character, add a duplicate, then remove it. Try losing the connection and reconnecting. If identity or texture ownership is unclear, Sharpie should pause painting on that actor. Stop testing if a mark appears on the wrong character.

## Reporting a problem

Open **Diagnostics** and copy the GPose and GPose sync sections. Include the tool used, what you did and what you saw. A short report can be just the code, test step and whether it affected yourself or a friend. Leave out names, file paths, account details and private artwork.

**Active** counts marks with all their texture pieces attached locally. **Created** counts new photo stamps for this session. **Remaining** counts those still stored. **Queued** should stay at zero for photo stamps. Replies and incoming activity can still reflect regular artwork. Camera and bone readings are sampled while aiming. The latest session summary stays in memory until the next session or logout.

| Code | What to check |
| --- | --- |
| GPOSE-001 | Check the current match counts, Photo details and GPose skipped. Keep Penumbra enabled. |
| GPOSE-002 | Multiple possible matches. Remove the extra copy and try again. |
| GPOSE-003 | Camera projection unavailable or inconsistent. Try the default camera. |
| GPOSE-004 | No usable skin surface. Try visible skin after the redraw. |
| GPOSE-005 | Another character shares a texture. Sharpie skipped that texture. |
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
