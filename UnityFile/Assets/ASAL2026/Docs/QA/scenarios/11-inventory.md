# Inventory and saved items

[All scenarios](../TESTS.md) · [Beginner guide and environment](../README.md)

All cases start **Not Run**. Use the guide to record results. Proposed expectations require owner confirmation before Pass/Fail; preserve confirmed-rule judgments separately.

## Cases in this scenario

- [TC-INV-01 — Grant/remove and persist](#tc-inv-01)
- [TC-INV-02 — Denied quantity and recipient](#tc-inv-02)
- [TC-INV-03 — Uncertain delivery and retry](#tc-inv-03)

**Scenario:** Inventory and saved items.

**Shared setup:** Use D/P in play and a disposable supported item. Record P's initial quantity Q and item ID. D uses Items and selects P as recipient; P opens Inventory.

<a id="tc-inv-01"></a>

## TC-INV-01 — Grant/remove and persist

1. D grants one item to P, waits for the displayed completion status, and P reloads Inventory.
2. D removes one; P reloads.
3. Relaunch/rejoin and inspect the saved quantity.

**Expected — Proposed:** Confirmed/persisted quantities follow Q+1 then Q; changes affect the intended account/item only. A click/pending status is not save confirmation.

**Cleanup:** Restore Q after evidence; do not remove unrelated inventory.

<a id="tc-inv-02"></a>

## TC-INV-02 — Denied quantity and recipient

1. With zero quantity, D attempts removal.
2. Inspect grant controls with no connected player; as P, inspect whether DM item controls are available.

**Expected — Proposed:** Proposed quantities cannot become negative; missing recipients and unauthorized normal-UI actions do not change inventory. Record feedback and other unaffected items.

**Cleanup:** Restore fixtures and reconnect P if removed.

<a id="tc-inv-03"></a>

## TC-INV-03 — Uncertain delivery and retry

1. During one grant, safely interrupt delivery/acknowledgment or save completion, then restore access.
2. Use that operation's Retry control if offered; reload/relaunch P and inspect quantity.

**Expected — Proposed:** Retry reuses the same operation and applies once, not another grant. Uncertain/pending/failed is visible. If no controlled way exists to lose only the acknowledgment, mark that exact-once variant Blocked; a second normal Grant is a new operation.

**Cleanup:** Restore connectivity; inspect final durable quantity before cleanup.
