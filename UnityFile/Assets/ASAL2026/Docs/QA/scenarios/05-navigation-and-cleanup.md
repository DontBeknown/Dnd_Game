# Navigation and cleanup

[All scenarios](../TESTS.md) · [Beginner guide and environment](../README.md)

All cases start **Not Run**. Use the guide to record results. Proposed expectations require owner confirmation before Pass/Fail; preserve confirmed-rule judgments separately.

## Cases in this scenario

- [TC-TRANS-01 — Repeat opening and closing](#tc-trans-01)
- [TC-TRANS-02 — Inspect two window sizes](#tc-trans-02)
- [TC-TRANS-03 — Leave with a feature open or pending](#tc-trans-03)
- [TC-TRANS-04 — Switch accounts after delayed work](#tc-trans-04)

**Scenario:** repeated actions and changes of room/account leave a usable current screen.

**Shared setup:** D/P setup room and disposable character/map data. Expectations here are Proposed unless confirmed later.

<a id="tc-trans-01"></a>

## TC-TRANS-01 — Repeat opening and closing

1. D opens/closes Map Editor five times.
2. P separately opens/closes selection five times.
3. After each close, try keyboard and pointer controls.
4. Activate one normal action once and inspect duplicate responses.

**Expected — Proposed:** one usable panel owns interaction, focus returns, closed editor input does not interfere, and one action produces one response. Five cycles are an exploratory sample, not an approved limit. Picker-only readiness changes need clarification.

**Cleanup:** close panels and leave.

<a id="tc-trans-02"></a>

## TC-TRANS-02 — Inspect two window sizes

1. Inspect all scoped screens at 1920×1080.
2. Repeat in a smaller 1280×720 window; record actual size and Windows scaling.
3. Try Tab/Shift+Tab, normal activation, and error dismissal.

**Expected — Proposed:** essential labels/actions remain readable and reachable. Supported resolutions and exact keyboard order need confirmation before judging a mismatch.

**Cleanup:** restore the window size.

<a id="tc-trans-03"></a>

## TC-TRANS-03 — Leave with a feature open or pending

1. Open a feature panel in Room A.
2. Leave through a normal available exit path; if none exists, record that and close normally.
3. In a separate attempt, repeat while an operation is pending if the UI permits.
4. Enter Room B and inspect panels, roster, and late responses.

**Expected — Proposed:** Room A's views/callbacks do not replace Room B's current UI. Pending-write completion and DM-departure policies need clarification.

**Cleanup:** leave B, restore service, and inspect late writes before removing data.

<a id="tc-trans-04"></a>

## TC-TRANS-04 — Switch accounts after delayed work

1. Begin a delayed load/save using disposable account A.
2. Leave/sign out using normal UI when allowed, then sign account B in.
3. Restore service and record timestamps, B's identity, records, and late messages.

**Expected — Proposed:** A's late responses do not change B's UI or records. A server-accepted write finishing under A is a separate unconfirmed policy. If the UI prevents switching while pending, record that policy question.

**Cleanup:** restore service, sign out, and inspect only run-owned records.
