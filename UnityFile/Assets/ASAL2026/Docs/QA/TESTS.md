# ASAL: what to test and how

Read [the beginner guide](README.md) first. This index links to 13 scenario files containing 67 reusable cases. All cases initially have status **Not Run**.

## How to use each case

- **Setup** says where to begin and what data you need.
- Follow the numbered actions in order.
- Compare the actual result to the **Expected** result.
- **Confirmed** expectations use the game owner's R rules. You can judge them once setup is satisfied.
- **Proposed** expectations need owner confirmation before Pass/Fail.
- **Needs clarification** checks are investigations. Record observations and the question.
- Record the case ID, build, actual result, status, and evidence using the guide's report format.

For a mixed case, keep confirmed assertions separate from proposed ones. A confirmed failure can be reported even if another assertion is unresolved.

## First run: smoke checklist

Run these in order. Reuse the room only while its setup still matches the next case.

| Order | Case | Purpose |
| --- | --- | --- |
| 1 | [TC-ACC-01](scenarios/01-accounts.md#tc-acc-01) | Open Main on both clients. |
| 2 | [TC-ACC-02](scenarios/01-accounts.md#tc-acc-02) | Sign in with D and P. |
| 3 | [TC-ROOM-01](scenarios/02-lobby-and-rooms.md#tc-room-01) | Create and join one room. |
| 4 | [TC-CHAR-01](scenarios/03-characters.md#tc-char-01) | Select a saved character. |
| 5 | [TC-CHAR-02](scenarios/03-characters.md#tc-char-02) | Change ready state. |
| 6 | [TC-MAP-01](scenarios/04-map-editor.md#tc-map-01) | Open the map editor and paint. |
| 7 | [TC-ROOM-05](scenarios/02-lobby-and-rooms.md#tc-room-05) | Leave and rejoin. |

Most smoke expectations remain Proposed. You can record whether the walkthrough is operational, but do not claim an approved passing smoke gate before the rules are confirmed. If login/join fails, record the problem and mark dependent cases Blocked. Independent local checks can continue.

## Choose a scenario

Each file contains shared setup, case steps, expected results, and cleanup for one scenario area.

| Scenario | Cases |
| --- | --- |
| [Accounts](scenarios/01-accounts.md) | 5 |
| [Lobby and rooms](scenarios/02-lobby-and-rooms.md) | 7 |
| [Characters](scenarios/03-characters.md) | 5 |
| [Maps](scenarios/04-map-editor.md) | 6 |
| [Navigation and cleanup](scenarios/05-navigation-and-cleanup.md) | 4 |
| [Exploration and the live map](scenarios/06-exploration.md) | 7 |
| [Dice rolls and ability checks](scenarios/07-dice-and-ability-checks.md) | 5 |
| [Chat and game log](scenarios/08-chat-and-game-log.md) | 4 |
| [Combat and turns](scenarios/09-combat-and-turns.md) | 7 |
| [Skills and status effects](scenarios/10-skills-and-status-effects.md) | 10 |
| [Inventory and saved items](scenarios/11-inventory.md) | 3 |
| [Disconnects and shared-state recovery](scenarios/12-disconnects-and-recovery.md) | 3 |
| [Balance investigation](scenarios/13-balance.md) | 1 |

## In-game testing: prepare one playable session

These 40 cases extend the original 27 setup cases. Every new gameplay expectation is **Proposed** unless it explicitly refers to an already confirmed R rule. Code and assets provide a starting expectation; the game owner still confirms the rule. No case below has been executed.

1. Run the Editor as D and Windows as P with different accounts and matching test services.
2. P selects a valid saved character and marks ready; D starts.
3. Begin with a saved small map containing open floor and wall tiles. Have an alternate saved map, healthy enemy templates, and a disposable inventory item available.
4. Verify that both clients reach the same playable board. If startup is blocked, record that and mark dependent gameplay cases Blocked.
5. For combat/skills, D places enemies and starts combat. Wait for the appropriate token's turn. Use a fixture that actually owns each tested skill.
6. Record current map, token positions, HP, active turn, actions, and statuses before each attempt. Reset these between cases; an earlier buff or damaged target can change the result.

**Quick navigation:** [exploration](scenarios/06-exploration.md), [dice](scenarios/07-dice-and-ability-checks.md), [chat](scenarios/08-chat-and-game-log.md), [combat](scenarios/09-combat-and-turns.md), [skills](scenarios/10-skills-and-status-effects.md), [inventory](scenarios/11-inventory.md), [recovery](scenarios/12-disconnects-and-recovery.md), [balance](scenarios/13-balance.md).

**First in-game smoke pass:** [TC-EXP-01](scenarios/06-exploration.md#tc-exp-01) → [TC-EXP-02](scenarios/06-exploration.md#tc-exp-02) → [TC-DICE-01](scenarios/07-dice-and-ability-checks.md#tc-dice-01) (one public die) → [TC-CHAT-01](scenarios/08-chat-and-game-log.md#tc-chat-01) → [TC-COMBAT-01](scenarios/09-combat-and-turns.md#tc-combat-01) → [TC-SKILL-01](scenarios/10-skills-and-status-effects.md#tc-skill-01) → [TC-COMBAT-03](scenarios/09-combat-and-turns.md#tc-combat-03) → [TC-COMBAT-07](scenarios/09-combat-and-turns.md#tc-combat-07) (normal end only). This is a quick subset; complete the remaining variants during functional/edge/regression runs.

## After a change: choose regression checks

Always repeat the original failed case first, then select related checks:

| Changed area | Cases to repeat |
| --- | --- |
| Accounts | [TC-ACC-01](scenarios/01-accounts.md#tc-acc-01) to 05, [TC-TRANS-04](scenarios/05-navigation-and-cleanup.md#tc-trans-04) |
| Rooms/start rules | [TC-ROOM-01](scenarios/02-lobby-and-rooms.md#tc-room-01) to 07, [TC-CHAR-02](scenarios/03-characters.md#tc-char-02)/03 |
| Character selection | [TC-CHAR-01](scenarios/03-characters.md#tc-char-01) to 05, [TC-ROOM-03](scenarios/02-lobby-and-rooms.md#tc-room-03), [TC-TRANS-01](scenarios/05-navigation-and-cleanup.md#tc-trans-01) |
| Map editor/save | [TC-MAP-01](scenarios/04-map-editor.md#tc-map-01) to 06, [TC-TRANS-01](scenarios/05-navigation-and-cleanup.md#tc-trans-01)/03 |
| Navigation/input | [TC-TRANS-01](scenarios/05-navigation-and-cleanup.md#tc-trans-01) to 04, [TC-EXP-05](scenarios/06-exploration.md#tc-exp-05), plus smoke |
| Movement/map publication | [TC-EXP-01](scenarios/06-exploration.md#tc-exp-01) to 07, [TC-SKILL-03](scenarios/10-skills-and-status-effects.md#tc-skill-03), [TC-SYNC-03](scenarios/12-disconnects-and-recovery.md#tc-sync-03) |
| Dice/ability checks | [TC-DICE-01](scenarios/07-dice-and-ability-checks.md#tc-dice-01) to 05, [TC-CHAT-03](scenarios/08-chat-and-game-log.md#tc-chat-03), [TC-SKILL-08](scenarios/10-skills-and-status-effects.md#tc-skill-08) |
| Combat/skills/statuses | [TC-COMBAT-01](scenarios/09-combat-and-turns.md#tc-combat-01) to 07, [TC-SKILL-01](scenarios/10-skills-and-status-effects.md#tc-skill-01) to 10, [TC-CHAT-03](scenarios/08-chat-and-game-log.md#tc-chat-03) |
| Chat/log | [TC-CHAT-01](scenarios/08-chat-and-game-log.md#tc-chat-01) to 04, [TC-DICE-02](scenarios/07-dice-and-ability-checks.md#tc-dice-02)/03, [TC-SYNC-03](scenarios/12-disconnects-and-recovery.md#tc-sync-03) |
| Inventory | [TC-INV-01](scenarios/11-inventory.md#tc-inv-01) to 03, [TC-TRANS-04](scenarios/05-navigation-and-cleanup.md#tc-trans-04) |
| Connection handling | [TC-SYNC-01](scenarios/12-disconnects-and-recovery.md#tc-sync-01) to 03; repeat affected action with confirmed rules |

Clarification and environment blockers still apply during regression. A fix claim is not a passing retest.
