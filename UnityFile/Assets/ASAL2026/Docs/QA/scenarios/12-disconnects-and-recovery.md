# Disconnects and shared-state recovery

[All scenarios](../TESTS.md) · [Beginner guide and environment](../README.md)

All cases start **Not Run**. Use the guide to record results. Proposed expectations require owner confirmation before Pass/Fail; preserve confirmed-rule judgments separately.

## Cases in this scenario

- [TC-SYNC-01 — DM disconnect during combat](#tc-sync-01)
- [TC-SYNC-02 — Player disconnect and join attempts](#tc-sync-02)
- [TC-SYNC-03 — Rapid actions and stale UI](#tc-sync-03)

**Scenario:** Disconnects and shared-state recovery.

**Shared setup:** Use disposable matches and safe client-specific interruption where possible. Record whether only D, only P, or both were disconnected. These cases distinguish current implementation from target recovery requirements.

<a id="tc-sync-01"></a>

## TC-SYNC-01 — DM disconnect during combat

1. Record map, positions, turn, HP, and confirmed inventory; interrupt D during combat.
2. P tries movement, End Turn, and a skill.
3. Restore D and record resulting screens/state.
4. Repeat intentional D Leave separately.

**Expected — Needs clarification:** target REQ-11/12 specifies pause, a 60-second original-DM window, then resume/exit. Current RoomManager appears to abort when original D is absent. Confirm which policy applies now before Pass/Fail; do not assume recovery is implemented.

**Cleanup:** Restore service, exit stale matches, and preserve durable test saves.

<a id="tc-sync-02"></a>

## TC-SYNC-02 — Player disconnect and join attempts

1. Interrupt P, inspect D's roster/token/turn state, and restore P.
2. Separately try joining an already-started room through normal discovery/UI with an additional client if available.

**Expected — Needs clarification:** confirm rejoin identity, token retention, active-turn behavior, and whether late joining is allowed. No duplicate token/actions or cross-room state should be assumed correct just because reconnect returns a screen.

**Cleanup:** Leave extra clients; reset the encounter.

<a id="tc-sync-03"></a>

## TC-SYNC-03 — Rapid actions and stale UI

1. During one short match, alternate movement, public dice, chat, turn changes, and a saved-map publication.
2. Open/close HUD panels; then leave and start a fresh match.
3. Compare both views after each accepted action.

**Expected — Proposed:** Proposed: accepted actions converge once with matching HP/order/map; old callbacks/logs/targeting do not update a new match. For simultaneous commands, record accepted/rejected results rather than imposing an invented global order.

**Cleanup:** Close panels, restore connectivity, and leave.
