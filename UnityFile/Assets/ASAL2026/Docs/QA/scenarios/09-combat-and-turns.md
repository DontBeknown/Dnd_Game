# Combat and turns

[All scenarios](../TESTS.md) · [Beginner guide and environment](../README.md)

All cases start **Not Run**. Use the guide to record results. Proposed expectations require owner confirmation before Pass/Fail; preserve confirmed-rule judgments separately.

## Cases in this scenario

- [TC-COMBAT-01 — Start combat and compare initiative](#tc-combat-01)
- [TC-COMBAT-02 — Turn ownership and action budget](#tc-combat-02)
- [TC-COMBAT-03 — End turn, wrap order, and reset](#tc-combat-03)
- [TC-COMBAT-04 — HP changes and zero-HP turns](#tc-combat-04)
- [TC-COMBAT-05 — Remove the active token](#tc-combat-05)
- [TC-COMBAT-06 — Add enemies during combat](#tc-combat-06)
- [TC-COMBAT-07 — End/restart and no eligible actors](#tc-combat-07)

**Scenario:** Combat and turns.

**Shared setup:** Prepare D/P plus at least two healthy placed enemies and P's selected character. Click the relevant token to inspect HP/actions. D uses the phase-change control. R-06 confirms that hit rolls determine hit/miss; the comparison rule and numeric skill formulas remain unresolved.

<a id="tc-combat-01"></a>

## TC-COMBAT-01 — Start combat and compare initiative

1. In exploration, D starts combat.
2. Inspect combat/exploration indicators, turn list, initiative values, active token, and round state where visible on both clients.

**Expected — Proposed:** Both see one encounter and the same active order. Current code rolls d20 initiative, sorts descending, and breaks ties by token ID; confirm tie-breaking before judgment. Do not require a random tie in a short manual run.

**Cleanup:** Keep the encounter for turn checks.

<a id="tc-combat-02"></a>

## TC-COMBAT-02 — Turn ownership and action budget

1. During P's turn, use one valid action-cost-1 skill, then attempt another.
2. On an enemy turn, P tries its own skill/End Turn through normal available controls; D acts with the enemy.

**Expected — Proposed:** Only the eligible token controller can cast on its active turn. Current code starts a normal turn with one action; blocked statuses and Multi shots follow-ups are exceptions. Rejected actions do not change HP/actions. D may end a turn but cannot cast a player's skill under the inspected rule.

**Cleanup:** Advance to the next clean test turn.

<a id="tc-combat-03"></a>

## TC-COMBAT-03 — End turn, wrap order, and reset

1. The active controller ends a turn.
2. D also ends a turn through its authority.
3. Continue through a full living-token cycle and inspect action counts/statuses on the next turn.

**Expected — Proposed:** One accepted End Turn advances once, skips ineligible tokens, and refreshes the next eligible action budget. Round increases after wrapping. Record current active token and all accepted inputs to distinguish an extra click from a duplicate callback.

**Cleanup:** Return to a known turn or restart combat.

<a id="tc-combat-04"></a>

## TC-COMBAT-04 — HP changes and zero-HP turns

1. D uses the token HP change control to apply damage, healing, damage below zero, and healing above Max HP.
2. Set the active token to zero; later restore it.
3. Compare board/details/log on both clients.

**Expected — Proposed:** HP stays in 0..Max HP. A zero-HP token does not act; active-turn progression remains usable. Exact defeat/revival policy needs confirmation; do not assume token deletion or permadeath.

**Cleanup:** Restore starting HP and restart the encounter.

<a id="tc-combat-05"></a>

## TC-COMBAT-05 — Remove the active token

1. D removes the active disposable enemy, then a nonactive one.
2. Compare token views, turn order, active marker, and statuses sourced from the removed token.

**Expected — Proposed:** Removed tokens disappear once from both boards and order; turn state references a valid remaining token or no eligible turn. Source-linked effect cleanup needs comparison with the owner-approved status policy once clarified.

**Cleanup:** Recreate test enemies if needed.

<a id="tc-combat-06"></a>

## TC-COMBAT-06 — Add enemies during combat

1. D places a new enemy during an encounter, then inspects both turn lists.
2. Repeat with multiple copies of the same saved template.

**Expected — Proposed:** Each placement creates a distinct token, enters combat once, and has a consistent initiative/HP. Identical template names must not overwrite another token or its turn state.

**Cleanup:** Remove disposable added enemies.

<a id="tc-combat-07"></a>

## TC-COMBAT-07 — End/restart and no eligible actors

1. D ends combat and checks the exploration state, then restarts.
2. In separate disposable runs, try starting with no placed living tokens and advance until every participant is at zero HP.

**Expected — Proposed:** Ending clears the active encounter UI; restart creates a fresh order/action/status state under the proposed rules. Empty/all-zero cases remain usable without an infinite turn loop. Exact auto-end/empty encounter behavior needs confirmation.

**Cleanup:** Restore HP and exploration or leave.
