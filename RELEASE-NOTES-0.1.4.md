# GuideME 0.1.4 for Sunrise

## Changed
- The guide item has GuideME's own book texture (as on the mod's icon) instead of the vanilla book.

## Fixed
- Scenes with `zoom` (0.1.2's Java sizing) could be taller than the page's visible area. Big multiblocks then showed
  at the bottom edge or cut off. A scene's box is now at most 80% of the visible page height and the page width, and
  the whole scene is fitted and centred in it.

## Known gaps
- On this Sunrise version, Java's `/give @p guideme:guide[guideme:guide_id="ae2:guide"]` disconnects the client
  (sunrise#6083); use `custom_data={"guideme:guide_id":"ae2:guide"}`.
- `<PlayerName>` shows "you" (no client player name API); scene particles keep their screen size when zoomed out;
  scenes show living mobs only.
