# Lobby and rooms

[All scenarios](../TESTS.md) · [Beginner guide and environment](../README.md)

All cases start **Not Run**. Use the guide to record results. Proposed expectations require owner confirmation before Pass/Fail; preserve confirmed-rule judgments separately.

## Cases in this scenario

- [TC-ROOM-01 — Create, discover, and join](#tc-room-01)
- [TC-ROOM-02 — Start with only the DM](#tc-room-02)
- [TC-ROOM-03 — Check selection and readiness requirements](#tc-room-03)
- [TC-ROOM-04 — Compare DM and player permissions](#tc-room-04)
- [TC-ROOM-05 — Leave and rejoin](#tc-room-05)
- [TC-ROOM-06 — Investigate limits](#tc-room-06)
- [TC-ROOM-07 — Investigate DM departure](#tc-room-07)

**Scenario:** the DM and player reach the same room and follow its start rules.

**Shared setup:** D/P signed in; a unique disposable room name; P owns valid saved Character A.

<a id="tc-room-01"></a>

## TC-ROOM-01 — Create, discover, and join

1. D creates a uniquely named room.
2. P opens Find Room and joins that room.
3. Compare room name, DM identity, participants, and duplicate rows on both clients.

**Expected — Proposed:** D is DM; P joins the same room; both rosters agree and show each participant once.

**Cleanup:** keep the room for selection checks or P leaves followed by D.

<a id="tc-room-02"></a>

## TC-ROOM-02 — Start with only the DM

**Extra setup:** a fresh setup room with D only.

1. Verify no player is connected.
2. D activates Start once.
3. Record the response and transition reached.

**Expected — Confirmed R-01:** the start gate must allow a DM-only room. Distinguish a rejection because no players exist from a later board/loading failure; the rule does not establish every downstream play behavior.

**Cleanup:** leave/end the room and recreate setup before another start case.

**Type:** Functional, Edge case.

<a id="tc-room-03"></a>

## TC-ROOM-03 — Check selection and readiness requirements

1. With connected P and no character selected, D attempts Start.
2. P selects A but stays unready; D attempts Start again.
3. P marks ready; compare the roster, then D attempts Start.

**Expected — Confirmed R-02:** the first two attempts cannot start. After all connected players have a character and are ready, this readiness gate must no longer block. Report a separate board/loading failure under its own rule. A visible clickable Start button alone is not a failure if activation correctly rejects the request.

**Cleanup:** leave/recreate setup after the final start.

**Type:** Functional, Edge case.

<a id="tc-room-04"></a>

## TC-ROOM-04 — Compare DM and player permissions

1. Inspect Start, Ready, map editor, character/enemy editor, and removal controls on both clients.
2. P tries only actions accessible through the normal UI.
3. If D has a remove-player control, remove P once and inspect both views.

**Expected — Proposed:** only D starts, opens the map editor, or removes players; player-ready controls apply to P. Removal should affect P once and leave a usable return path. Confirm exact permissions before judgment.

**Cleanup:** leave the room. Do not forge network messages or use backend access.

<a id="tc-room-05"></a>

## TC-ROOM-05 — Leave and rejoin

1. In a room with D/P, P leaves normally.
2. Inspect D's roster and P's destination screen.
3. P finds and rejoins the room.

**Expected — Proposed:** P returns to discovery and has one current membership after rejoining. Whether character/readiness survives rejoin still needs confirmation.

**Cleanup:** P leaves, then D leaves.

<a id="tc-room-06"></a>

## TC-ROOM-06 — Investigate limits

**Extra setup:** additional clients/accounts for room capacity; two clients alone cannot complete that portion.

1. Ask the owner to confirm capacity, room-name rules, and concurrent final-slot behavior.
2. Try separate name samples: empty, spaces, and 1/63/64/65 characters.
3. Once a cap is confirmed, fill to one below it and attempt two near-simultaneous final-slot joins.
4. Compare all rosters, then free a slot and retry.

**Expected — Needs clarification:** requirements propose five participants including D; inspected code accepts trimmed room names up to 64 characters. These are investigation starting points, not approved limits. Judge only after confirmation.

**Cleanup:** leave all disposable rooms. Mark capacity Blocked if extra clients are unavailable.

**Type:** Boundary, Edge case.

<a id="tc-room-07"></a>

## TC-ROOM-07 — Investigate DM departure

1. In one fresh setup room, D clicks Leave; P records what happens.
2. In another room, interrupt D unexpectedly using a safe test method.
3. Record timestamps, P's actions/state, and D's return after restoring connectivity.

**Expected — Needs clarification:** ask what should happen during setup for each departure type. Do not assume a target play-mode 60-second recovery rule applies here. A machine-wide network toggle affects both local clients; label that limitation.

**Cleanup:** restore connectivity and leave stale sessions.

**Type:** Edge case.
