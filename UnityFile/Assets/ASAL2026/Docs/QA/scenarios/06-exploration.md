# Exploration and the live map

[All scenarios](../TESTS.md) · [Beginner guide and environment](../README.md)

All cases start **Not Run**. Use the guide to record results. Proposed expectations require owner confirmation before Pass/Fail; preserve confirmed-rule judgments separately.

## Cases in this scenario

- [TC-EXP-01 — Enter play and spawn characters](#tc-exp-01)
- [TC-EXP-02 — Move and inspect owned tokens](#tc-exp-02)
- [TC-EXP-03 — Walls, corners, and other tokens](#tc-exp-03)
- [TC-EXP-04 — Start with no map](#tc-exp-04)
- [TC-EXP-05 — Camera and modal input](#tc-exp-05)
- [TC-EXP-06 — Place and cancel enemies](#tc-exp-06)
- [TC-EXP-07 — Publish another saved map during play](#tc-exp-07)

**Scenario:** Exploration and the live map.

**Shared setup:** D/P are in a started match with valid characters, a small wall map, open floor, and a saved enemy template. Reset to exploration between cases. A token is the character or enemy piece on the board.

<a id="tc-exp-01"></a>

## TC-EXP-01 — Enter play and spawn characters

1. Start from setup with all players selected/ready.
2. D starts; compare map, player tokens, names, HP, and duplicates on both clients.

**Expected — Proposed:** Each ready player gets one correctly owned token; both views agree on the committed board. Record startup errors separately.

**Cleanup:** Leave/recreate setup if startup fails.

<a id="tc-exp-02"></a>

## TC-EXP-02 — Move and inspect owned tokens

1. P drags its own token across open floor and releases; compare both views.
2. P tries an enemy/other player's token.
3. D drags each token type.
4. Click without dragging to inspect.

**Expected — Proposed:** P moves/inspects its own token; D can inspect/move all tokens. Unauthorized normal-UI attempts do not move others. Final positions agree.

**Cleanup:** Return tokens to marked start positions.

<a id="tc-exp-03"></a>

## TC-EXP-03 — Walls, corners, and other tokens

1. Drag P's token into a wall, around a corner, and into another token.
2. Repeat with one fast long drag across the wall, then along an open route.

**Expected — Proposed:** Wall/token collisions prevent overlap or tunneling; an open route remains usable and both clients agree. Use actual wall-layer tiles, not decorative props.

**Cleanup:** Restore token positions; preserve collision evidence.

<a id="tc-exp-04"></a>

## TC-EXP-04 — Start with no map

1. Use a fresh setup room with no editor draft/map loaded.
2. Select/ready P and D starts.
3. Locate P's token, inspect, and move it.

**Expected — Proposed:** Players can spawn without a map as proposed by REQ-06; no invisible blocking map from a previous room. R-01 alone does not establish this map rule.

**Cleanup:** Leave the disposable match.

<a id="tc-exp-05"></a>

## TC-EXP-05 — Camera and modal input

1. Pan with WASD and zoom with the wheel.
2. Open Chat and type text containing WASD.
3. Open dice/character panels and click controls over the map; close with normal controls/Escape.

**Expected — Proposed:** Camera responds to board input while available; typing and modal clicks do not move tokens, cast skills, or pan accidentally. The board is usable after close.

**Cleanup:** Close modals and restore camera position.

<a id="tc-exp-06"></a>

## TC-EXP-06 — Place and cancel enemies

1. D opens the enemy list, chooses a valid saved template, and places it on open floor.
2. Repeat near a wall/occupied token; start another placement and right-click to cancel.

**Expected — Proposed:** One enemy appears per accepted placement with correct name/stats on both clients; blocked locations are rejected; cancel leaves no phantom token. Player placement is unavailable.

**Cleanup:** D removes disposable enemies through normal UI.

<a id="tc-exp-07"></a>

## TC-EXP-07 — Publish another saved map during play

1. D loads saved map M1 from the play HUD.
2. Keep P watching while D edits an uncommitted draft, then explicitly loads/publishes saved M2.
3. Repeat under a safe interrupted transfer.

**Expected — Proposed:** Both retain the old committed map until a complete replacement is accepted; draft edits do not leak. Failed transfer does not leave a half-map. Record token relocation behavior for owner confirmation rather than inventing it.

**Cleanup:** Restore service and load the original test map.
