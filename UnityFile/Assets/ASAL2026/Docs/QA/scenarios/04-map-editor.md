# Maps

[All scenarios](../TESTS.md) · [Beginner guide and environment](../README.md)

All cases start **Not Run**. Use the guide to record results. Proposed expectations require owner confirmation before Pass/Fail; preserve confirmed-rule judgments separately.

## Cases in this scenario

- [TC-MAP-01 — Open and paint](#tc-map-01)
- [TC-MAP-02 — Discard an unsaved map](#tc-map-02)
- [TC-MAP-03 — Preserve the saved version](#tc-map-03)
- [TC-MAP-04 — Save, reload, and delete](#tc-map-04)
- [TC-MAP-05 — Failed operation and retry](#tc-map-05)
- [TC-MAP-06 — Close during a save](#tc-map-06)

**Scenario:** D edits a draft, discards unsaved changes, and loads saved maps explicitly.

**Shared setup:** editable room setup; D uses the editor; test maps are disposable. Perform these outside play mode, with no pending operation unless the case explicitly tests one.

<a id="tc-map-01"></a>

## TC-MAP-01 — Open and paint

1. D opens Map Editor.
2. Select an available tile and paint a recognizable three-cell arrangement.
3. Move over UI controls without intending to paint; try available pan/zoom controls.

**Expected — Proposed:** painting affects intended cells and UI interaction does not paint accidentally. Use current controls; do not invent shortcut requirements.

**Cleanup:** keep the unsaved draft for the next case or close normally.

<a id="tc-map-02"></a>

## TC-MAP-02 — Discard an unsaved map

1. Begin with a new empty map and paint a distinctive arrangement.
2. Do not save. Close with the normal Back/close control.
3. Reopen in the same room and inspect the canvas.

**Expected — Confirmed R-04/R-05:** unsaved tiles are gone and the map is empty. Existing retained-draft code is a test target, not permission to override this rule.

**Cleanup:** preserve failure evidence, then close and leave.

**Type:** Functional, Edge case; useful for regression.

<a id="tc-map-03"></a>

## TC-MAP-03 — Preserve the saved version

**Extra setup:** saved M1 has a known arrangement S.

1. Load M1 and confirm S as the starting fixture.
2. Add distinctive change U without saving.
3. Close/reopen; inspect the canvas.
4. Explicitly Load M1 again.

**Expected — Confirmed R-04/R-05:** reopening shows an empty map. Explicit loading restores saved S without discarded U; closing has not deleted M1. If saving/loading cannot establish the initial fixture, mark the case Blocked at setup.

**Cleanup:** retain M1 for retest or remove only this run's copy.

<a id="tc-map-04"></a>

## TC-MAP-04 — Save, reload, and delete

1. Save distinguishable disposable maps M1 and M2; record completion feedback.
2. Close/reopen and explicitly load each.
3. Delete M1 through the normal confirmation flow.
4. Reopen the list and load M2 again.

**Expected — Proposed:** saves persist, each map loads its correct data, and deletion affects M1 only. **Confirmed R-05:** closing alone preserves saved maps.

**Cleanup:** remove run-owned maps after evidence is preserved.

<a id="tc-map-05"></a>

## TC-MAP-05 — Failed operation and retry

1. Record the healthy M2 baseline.
2. Safely interrupt test access and attempt a separate map save or load, keeping the editor open.
3. Record pending/error feedback and elapsed time.
4. Restore access, retry normally, explicitly reload, and check M2 remains unchanged.

**Expected — Proposed:** no false durable-success report; retry is usable and unrelated saved data remains intact. Pending SDK retries may outlast a brief interruption; no timeout threshold is approved.

**Cleanup:** restore connectivity and inspect late writes before removing disposable maps.

**Type:** Negative, Edge case.

<a id="tc-map-06"></a>

## TC-MAP-06 — Close during a save

1. Begin saving a disposable map.
2. While pending, attempt normal close and record whether it is allowed.
3. Reopen and inspect the map list/load result after service recovery.

**Expected — Needs clarification:** ask how pending or already accepted writes should complete. Discarding unsaved local edits does not automatically cancel a server-accepted save or delete saved data.

**Cleanup:** restore service and inspect late writes before cleanup.

**Type:** Edge case.
