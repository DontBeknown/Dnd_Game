# Chat and game log

[All scenarios](../TESTS.md) · [Beginner guide and environment](../README.md)

All cases start **Not Run**. Use the guide to record results. Proposed expectations require owner confirmation before Pass/Fail; preserve confirmed-rule judgments separately.

## Cases in this scenario

- [TC-CHAT-01 — Send through button and Enter](#tc-chat-01)
- [TC-CHAT-02 — Blank, boundary, and special text](#tc-chat-02)
- [TC-CHAT-03 — Public events versus DM-only reports](#tc-chat-03)
- [TC-CHAT-04 — Room isolation and history limits](#tc-chat-04)

**Scenario:** Chat and game log.

**Shared setup:** D/P share an active match. Open Chat on both. Use synthetic messages; save evidence before leaving because room history may clear.

<a id="tc-chat-01"></a>

## TC-CHAT-01 — Send through button and Enter

1. P sends 'QA hello 1' using Send and 'QA hello 2' using Enter.
2. D replies.
3. Compare sender names, text, order for this sequential exchange, and duplicate entries.

**Expected — Proposed:** Each deliberate message appears once per client under the correct sender. Pressing Enter once must not also trigger an unintended extra send.

**Cleanup:** Close chat or keep it open for another chat case.

<a id="tc-chat-02"></a>

## TC-CHAT-02 — Blank, boundary, and special text

1. Try blank/spaces; then separately send 499, 500, and 501 characters, Unicode, a long word, and literal '<b>QA</b>'.
2. Record feedback and wrapping.

**Expected — Proposed:** Current normalization ignores blank/over-500-character text; confirm that limit before judgment. Special text is readable/plain text, not unexpected formatting, and does not break layout. Do not silently lose input on rejected send.

**Cleanup:** Clear unsent test text.

<a id="tc-chat-03"></a>

## TC-CHAT-03 — Public events versus DM-only reports

1. P rolls publicly, D rolls privately, then resolve one combat action.
2. Compare chat/game-log entries after closing/reopening the panel.

**Expected — Proposed:** Public accepted events appear consistently without duplication; DM-only roll/report details do not appear on P. Public attack summary can exist while DM dice details remain private.

**Cleanup:** End the disposable encounter and preserve both views.

<a id="tc-chat-04"></a>

## TC-CHAT-04 — Room isolation and history limits

1. Send a uniquely labeled message in match A; leave and enter fresh match B.
2. Verify B's history.
3. Optionally exchange 101 short messages sequentially and inspect oldest/newest entries.

**Expected — Proposed:** Old room text does not leak into B. Code retains the latest 100 combined chat/log entries; confirm history length/persistence expectations before judging trimming. Reopening the panel alone must not resend messages.

**Cleanup:** Leave B and retain only necessary sanitized evidence.
