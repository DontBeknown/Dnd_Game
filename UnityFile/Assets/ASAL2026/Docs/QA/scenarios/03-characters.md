# Characters

[All scenarios](../TESTS.md) · [Beginner guide and environment](../README.md)

All cases start **Not Run**. Use the guide to record results. Proposed expectations require owner confirmation before Pass/Fail; preserve confirmed-rule judgments separately.

## Cases in this scenario

- [TC-CHAR-01 — Select a saved character](#tc-char-01)
- [TC-CHAR-02 — Mark ready, then unready](#tc-char-02)
- [TC-CHAR-03 — Switch characters while ready](#tc-char-03)
- [TC-CHAR-04 — No characters or failed loading](#tc-char-04)
- [TC-CHAR-05 — Investigate editing and same-record selection](#tc-char-05)

**Scenario:** P selects a saved character and confirms readiness.

**Shared setup:** D/P in editable room setup; P owns A and B with different saved IDs. The current selection panel also exposes character editing.

<a id="tc-char-01"></a>

## TC-CHAR-01 — Select a saved character

1. P opens character selection.
2. Choose saved A and use the Select action after loading finishes.
3. Inspect P's selected character on both clients.

**Expected — Proposed:** the correct saved record is assigned and the panel returns to room setup. A name alone does not establish record identity.

**Cleanup:** keep A selected and unready for the next case.

<a id="tc-char-02"></a>

## TC-CHAR-02 — Mark ready, then unready

1. With A selected, P marks ready; inspect both rosters.
2. P marks unready; inspect again.
3. D attempts Start while P is unready.

**Expected:** roster reflection is **Proposed**; blocking the unready connected player from starting is **Confirmed R-02**. Record these assertions separately.

**Cleanup:** keep P unready.

<a id="tc-char-03"></a>

## TC-CHAR-03 — Switch characters while ready

1. Select A and mark P ready.
2. Open selection, choose different saved B, and return to setup.
3. Inspect readiness on both clients; D attempts Start before P readies again.
4. P explicitly marks ready again.

**Expected — Confirmed R-03/R-02:** switching clears readiness; Start is blocked until P readies again. Clearing readiness when the panel opens can satisfy this rule; the exact timing before the switch is not separately confirmed.

**Cleanup:** mark P unready or leave.

**Type:** Functional, Edge case; useful for regression.

<a id="tc-char-04"></a>

## TC-CHAR-04 — No characters or failed loading

**Extra setup:** use a disposable account with no records for the empty-list attempt; use a safe service interruption for the separate loading-failure attempt.

1. Open selection with no saved characters.
2. In a separate normal account run, interrupt loading and record feedback.
3. Restore service and reopen/retry.

**Expected — Proposed:** an empty list differs from a failed load; neither silently assigns a different record. Closing/retrying remains usable and recovery loads the correct records.

**Cleanup:** restore service and leave rooms. Do not delete a shared account's records to make it empty.

<a id="tc-char-05"></a>

## TC-CHAR-05 — Investigate editing and same-record selection

1. With disposable unassigned C, try create/save, reopen, edit/save, reopen, and delete through normal controls.
2. Confirm A remains unaffected.
3. In separate ready-state attempts using A, open/cancel selection, select A again, and edit A.
4. Record readiness after each action.

**Expected — Needs clarification:** confirm creation values, numeric limits, deletion protection, and same-record readiness. R-03 covers a different-character switch only. Record any DM enemy-template entry separately; detailed enemy rules remain unconfirmed.

**Cleanup:** remove only disposable C and restore A's fixture values if edited.
