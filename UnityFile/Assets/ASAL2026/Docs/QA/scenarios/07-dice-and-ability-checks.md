# Dice rolls and ability checks

[All scenarios](../TESTS.md) · [Beginner guide and environment](../README.md)

All cases start **Not Run**. Use the guide to record results. Proposed expectations require owner confirmation before Pass/Fail; preserve confirmed-rule judgments separately.

## Cases in this scenario

- [TC-DICE-01 — Roll each available die publicly](#tc-dice-01)
- [TC-DICE-02 — DM-only roll privacy](#tc-dice-02)
- [TC-DICE-03 — Animation, repeated rolls, and reopening](#tc-dice-03)
- [TC-DICE-04 — Player ability check](#tc-dice-04)
- [TC-DICE-05 — Unsupported or multiple-die requests](#tc-dice-05)

**Scenario:** Dice rolls and ability checks.

**Shared setup:** D/P are in play. Use the dice panel and current supported die buttons. Capture both views and the game log; animation frames are not additional dice results.

<a id="tc-dice-01"></a>

## TC-DICE-01 — Roll each available die publicly

1. P rolls every available die once, waiting for each final result.
2. Repeat as D with Private off.
3. Compare the final face, die label, total, and public log on both clients.

**Expected — Proposed:** A dN face is in 1..N; both clients receive the same accepted result and public entry once. Total equals the sum of faces. Do not expect a specific random number.

**Cleanup:** Close dice and preserve roll evidence.

<a id="tc-dice-02"></a>

## TC-DICE-02 — DM-only roll privacy

1. D enables Private and rolls; P watches dice/log while D records its result.
2. Switch Private off and roll publicly again.

**Expected — Proposed:** Private face/total/log stays DM-only; public rolling works afterward. Player has no private-roll control. UI absence proves only visible privacy: mark transport/data non-delivery unverified unless supported sanitized diagnostics are available.

**Cleanup:** Disable Private and close dice.

<a id="tc-dice-03"></a>

## TC-DICE-03 — Animation, repeated rolls, and reopening

1. Make one public roll, close/reopen the dice panel, then perform several deliberate rolls, including a second while animation is active.
2. Count accepted entries on both views.

**Expected — Proposed:** Opening/animation does not create a new result. Each accepted request has one final recorded outcome; an interrupted animation must not change committed totals. Several deliberate clicks may legitimately create several rolls.

**Cleanup:** Wait for animations to finish and record accepted-request counts.

<a id="tc-dice-04"></a>

## TC-DICE-04 — Player ability check

1. P clicks its token, records one displayed ability modifier, and uses that ability's check button.
2. Compare the raw d20, reported modifier/final check, and public log.
3. Try another owned/unauthorized token through normal UI.

**Expected — Proposed:** Player check uses the selected ability and proposed d20-plus-modifier rule; both public views agree. The dice panel's raw die total may differ from the modified check result. DM ability checks are private in manager code but manual UI reachability must be verified.

**Cleanup:** Close the character panel.

<a id="tc-dice-05"></a>

## TC-DICE-05 — Unsupported or multiple-die requests

1. Inspect the normal UI for die/count controls.
2. Test exposed min/max/count inputs only after confirming their limits.
3. If only single-die buttons exist, record that advanced requests cannot be exercised manually.

**Expected — Proposed:** No invented controls or forged requests. Manager code permits supported dice arrays of 1..20 dice; that is an observed boundary needing confirmation, not a promised UI feature. Mark unavailable multi-die checks Blocked pending an existing supported test harness.

**Cleanup:** Restore any exposed inputs.
