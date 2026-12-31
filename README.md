[README.md](https://github.com/user-attachments/files/37044399/README.1.md)
# EA-WRC-Lessions-Fix# EA SPORTS WRC — Snow Rally School Reset Fix

Fixes the known bug where the snow Rally School lessons (**#2, #3, #4 and #11**)
give you a "Reset Penalty" a couple of seconds after the start, while driving
straight down the middle of the road.

## Videos

- The bug: https://youtu.be/S9HfO9nUFXc
- The fix working: https://youtu.be/i93zvqyf23s

## What was wrong

The lessons themselves are fine. The culprit is an invisible physics mesh
tagged `REST` (the surface code that triggers a vehicle reset) left over in a
world tile of the Norway environment (`X_Tile_X-15_Y-15`). It is a vertical
wall standing right across the start straight, about **15 metres** from where
the car spawns — which is why the penalty hits ~2 seconds after launch, next
to the wooden fence.

Only 3 world tiles in the whole Norway environment contain these leftover
reset walls. This fix collapses them so they no longer cross any road.

Tested in-game: lessons #2, #3, #4 and #11 on snow now run without the
phantom penalty.

## Install (offline only)

1. Download `pakchunk99-neve-sem-reset_P.pak` from the Releases page.
2. Drop it into `EA SPORTS WRC\WRC\Content\Paks`.
3. Add `-fileopenlog` to the game's advanced launch options
   (EA App: Library → game → View properties; Steam: Properties → Launch Options).
4. Play the snow lessons.

To uninstall, delete the `.pak` file and remove `-fileopenlog`.
No original game files are modified.

**Use offline only.** Remove the mod before playing online, Clubs or
leaderboards.

## Notes

- This fix is made by MacedoSTI
- PC only (EA App / Steam).
- This is an unofficial community fix, not affiliated with EA or Codemasters.
