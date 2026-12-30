# Sharpie Studio 0.2.9.4 · GPose test guide

**Testing build · Dalamud API 15**

Save your drawing first. Reloading Sharpie clears temporary stamps. Run one copy of Sharpie and check the version in the title bar. This build uses Penumbra’s read-only parent lookup to connect the photo actor to a unique original player. Keep Penumbra enabled.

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

## First GPose test

1. In normal play, stamp a small arrow on a cheek and a dot on a shoulder. Note the positions, count and time left. A mirrored layout can still mirror a stamp.
2. Enter ordinary GPose without extra posing tools. If necessary, type `/sharpie` to open the window. Look for **GPose active**. Before drawing, check both existing marks. Change expression, turn the head, move the camera, hide the window and check a screenshot.
3. Choose yourself under **Painting target** and use **Stamp** on visible, supported skin. Try camera roll, zoom and a raised arm. Check where the stamp lands. Undo once and check that only the last mark disappears.
4. Repeat with a consenting pair. Check Always Allow, Ask First, a declined stamp, and revoked access during placement. Check both screens. Imported artwork stays on your own character.
5. Exit GPose. Wait a few seconds and refresh **Diagnostics**. Allow up to ten seconds for the exit check if artwork is still loading. Compare **Before**, **During** and **After**. Each approved mark should appear once, with the original expiry time.

## Additional checks

Try Brio, Ktisis and Anamnesis separately after the basic test. Change the camera, redraw a character, add a duplicate, then remove it. Try losing the connection and reconnecting. If identity or texture ownership is unclear, Sharpie should pause painting on that actor. Stop testing if a mark appears on the wrong character.

## Reporting a problem

Open **Diagnostics** and copy the GPose and GPose sync sections. Include the tool used, what you did and what you saw. A short report can be just the code, test step and whether it affected yourself or a friend. Leave out names, file paths, account details and private artwork.

**Active** counts marks with all their texture pieces attached locally. **Queued** records submission to the existing local sync queue. An accepted reply confirms approval. Only the other player can confirm what appeared on their screen. Camera and bone readings are sampled while aiming. The latest session summary stays in memory until the next session or logout.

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
