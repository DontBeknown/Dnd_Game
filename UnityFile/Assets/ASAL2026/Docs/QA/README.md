# ASAL: start here as a new QA tester

Read this guide first, then open the [scenario index](TESTS.md) and choose the area you want to test. Each scenario has its own file with setup, steps, expected results, and cleanup.

The scope is current ASAL2026 Main: accounts, lobby, room setup, characters, map editing, exploration, dice and ability checks, chat/log, combat, skills/statuses, inventory, and connection behavior. Use this guide for setup and terminology, then the checklist for actions and expected results.

## 1. Understand the three main terms

| Term | What it means | ASAL example |
| --- | --- | --- |
| Test Scenario | The situation or feature you want to check. | A player switches characters after becoming ready. |
| Test Case | The setup, actions, and expected result for one specific check. | Select A, mark ready, switch to B, and check that readiness clears. |
| Test Environment | The software, devices, services, accounts, and data used to run the check. | Unity Editor as DM, Windows build as player, two test accounts, the same test services, saved characters A and B. |

A scenario can have several cases. For character switching, you could check switching to a different character, selecting the same character again, or having no characters available.

**Expected result** means what the approved rule says should happen. **Actual result** means what you observed. A **test run** is your recorded attempt on a particular build.

## 2. Prepare your test environment

Ask the developer for the matching test build, service configuration, and test accounts if they are not already available.

| You need | How to prepare it |
| --- | --- |
| Unity Editor | Open the project's UnityFile folder using the version in [ProjectVersion.txt](../../../../ProjectSettings/ProjectVersion.txt). Open Assets/ASAL2026/Scene/Main.unity. |
| Windows build | Use an executable built from the same source version and configured to start Main. An old build can behave differently. |
| Two clients | Run the Editor and Windows build together. Use the Editor as DM and Windows as player for your first run. |
| Two accounts | Use separate disposable accounts: D for the Dungeon Master and P for the player. Do not sign both clients into the same account. |
| Test services | Both clients must use the same isolated Firebase and Photon test services, Photon region, and app version. Ask the developer to configure them. |
| Test data | P needs two valid saved characters, A and B, with different saved IDs. D needs disposable maps M1 and M2 for save/load checks. |
| Evidence | Be ready to capture screenshots or a short video of both clients and relevant sanitized logs. |

A saved ID identifies a record. Two characters with the same display name can still be different records.

Before testing, record the source/build version, Unity version, Windows version, window size, client roles, test-service labels, and date. If an executable or account is missing, record **Blocked** for the cases that need it.

Use only test accounts and disposable data. Keep passwords, tokens, and personal information out of reports.

## 3. Do your first test

Use [TC-CHAR-03 in the character scenario](scenarios/03-characters.md#tc-char-03) as a worked example:

1. Start Main in the Editor and launch the Windows build.
2. Sign D into the Editor and P into Windows.
3. D creates a test room; P finds and joins it.
4. P selects saved Character A and marks ready.
5. P opens character selection and selects saved Character B.
6. Look at P's ready state on both clients.
7. Expected: P is no longer ready and must mark ready again.
8. Record what actually happened, with evidence if it differs.

This rule is confirmed. If P remains ready after switching to B, record **Fail** and report a **Bug**. If P becomes unready, record **Pass** for that check. If B is unavailable, record **Blocked**, prepare the missing data, then retry.

Afterward, leave the room or restore its setup for the next case. Do not start a second case with leftover state unless its setup calls for it.

## 4. Choose the type of testing

| Type | What you do | Example |
| --- | --- | --- |
| Functional | Check that behavior follows a rule. | An unready connected player blocks starting. |
| Smoke | Run a small set of important checks before deeper testing. | Launch, sign in, create/join a room, select a character, open the map editor. |
| Regression | Repeat relevant checks after a change to catch broken existing behavior. | After a character-selection fix, repeat selection, readiness, switching, and start checks. |
| Edge case | Try an unusual state, boundary, or timing. | Start with only the DM, switch while ready, or close during a save. |

One case can have several labels. A character-switch check is functional, explores an edge case, and can be rerun for regression.

Start with the smoke order in TESTS.md. After a fix, repeat the original failing case and related cases. Passing smoke does not prove the entire game works.

## 5. Know which expectations are confirmed

The game owner confirmed these rules:

| Rule | Expected behavior |
| --- | --- |
| R-01 | The DM may start with no players in the room. |
| R-02 | Every connected non-DM player must select a character and mark ready before starting. |
| R-03 | Switching to a different character clears the player's readiness. |
| R-04 | Closing the map editor discards unsaved map edits. |
| R-05 | Reopening the map editor shows an empty map. Saved maps remain available through Load. |
| R-06 | Damaging attacks can miss; the hit roll determines hit or miss. The comparison rule and defense calculation still need confirmation. |

Other expectations in the scenario files are labeled **Proposed** or **Needs clarification**. They come from requirements/code and still need the game owner's confirmation. Record observations, but do not assign Pass or Fail against an unresolved expectation.

The inspected map-editor close code appears to retain the draft, which conflicts with R-04/R-05. Test it; do not assume current code defines the intended rule. No runtime failure has been verified by writing these documents.

## 6. Record the result and classify the finding

These answer different questions:

| Test result | Meaning |
| --- | --- |
| Not Run | You have not attempted the case. |
| Pass | The observed result matches all confirmed expectations for the check. |
| Fail | A confirmed expectation was violated. |
| Blocked | Missing setup, an environment problem, or an unresolved expectation prevents completing or judging it. |

If an attempted case cannot be judged, use Blocked and say why. If you already observed a confirmed failure before another step became blocked, retain Fail and explain both.

| Finding classification | How to decide |
| --- | --- |
| Bug | Behavior violates a confirmed rule. |
| Intended Behavior | Behavior follows a confirmed rule. |
| Balance Issue | Behavior follows the rules but produces an unfair advantage, unsuitable difficulty, or poor pacing, supported by playtest evidence. |
| Needs Clarification | The expected rule or supporting evidence is unresolved. Ask the game owner. |

Example: a solo DM start is intended under R-01. Starting with an unready connected player is a bug under R-02. Clearing readiness just from opening/canceling the picker needs clarification.

Intended behavior can also have a balance issue. For balance reports, record the intended goal, conditions, comparison, number of trials, outcomes, and player impact. One unlucky dice roll does not establish imbalance. Balance comparisons need an owner-approved goal before their outcomes can be judged; see TC-BAL-01.

**Severity** describes impact; **priority** describes when to address it. For example, inability to join a room may have major impact; the team decides its scheduling priority. Explain the impact and workaround rather than guessing a label alone.

## 7. Write a short report

Copy this format into your test notes or issue tracker. Use this guide and the relevant scenario file as references; real run records are created when tests are performed.

### Test run

```text
Run / tester / date:
Source revision / Windows build / Unity version:
Environment: Windows version, window size, test-service labels
Roles: Editor = D; Windows = P
Case ID / scenario:
Rule: confirmed R-ID, or proposed expectation/question
Setup and test data:
Steps performed:
Expected result:
Actual result:
Status: Not Run / Pass / Fail / Blocked
Evidence:
Finding link or ID, if any:
Cleanup / remaining blockers:
```

### Finding

```text
Title:
Build / environment / role:
Related case and rule:
Classification:
Steps to reproduce:
Expected:
Actual:
Frequency: e.g. 3 of 5 attempts
Impact / proposed severity:
Proposed priority and reason:
Evidence:
Question for game owner or retest needed:
```

Illustration only: “TC-CHAR-03; expected unready after selecting B; actual ready on both views; Fail; Bug against R-03.” This is an example, not a real test result.

Capture both roles for shared-state problems, preserve evidence before cleanup, and link screenshots/logs only after they exist. Leave test rooms and restore any interrupted connection afterward.

## 8. Write a new case yourself

Choose a scenario, identify its rule, then write:

```text
ID and title:
Scenario: what situation are you checking?
Type: Functional / Smoke / Regression / Edge case
Setup and test data:
1. First action.
2. Next action.
Expected: a specific visible result.
Cleanup:
```

Write “P is unready on both rosters” rather than “works correctly.” Start with a normal action, then add invalid input, a confirmed boundary, or a transition as separate checks.


## In-game setup and terms

Prepare these additional fixtures for the gameplay cases in [TESTS.md](TESTS.md#in-game-testing-prepare-one-playable-session):

| Fixture | What to prepare |
| --- | --- |
| Playable session | D hosts, P has a valid saved character and is ready, and D starts. Check that both clients reach the same board. |
| Training map | Open floor, a wall/corner, room to move around tokens, and a second distinguishable saved map for publication tests. D can use the live map dropdown and Load control after entering play. |
| Enemies | Valid saved enemy templates with enough HP to survive a test. D opens the enemy list, selects a template, then clicks an open location to place it. Right-click cancels placement. |
| Skill fixtures | Eligible characters/enemies for Warrior, Wizard, Ranger, Priest, and relevant races. Use the actual learned skill set; request missing fixtures from the developer. |
| Combat | D changes from exploration to combat; inspect the turn list. Click a token to inspect its character, HP, actions, skills, and ability checks. |
| Items | One supported disposable item and a known initial quantity for P. D selects P in Items; P opens Inventory to verify. |
| Failure tests | A safe way to interrupt the relevant test client/service. Record if an interruption affects both local clients; do not call that a player-only disconnect. |

A **token** is a player's or enemy's board piece. **Exploration** is play without an active combat encounter. **Combat** adds initiative order, active turns, action limits, and statuses. An **ability check** rolls for an ability; a **skill** is a learned action or passive trait. A **status** is a temporary effect that may change actions, modifiers, targeting, or damage.

These terms describe the inspected system. Exact rules are still proposed unless listed as confirmed R-01 to R-06.

### Play controls to try

- Drag a controlled token to move; click without dragging to inspect.
- Use WASD and the mouse wheel for board pan/zoom. Opening a modal or typing should be checked for accidental board input.
- For a targeted skill, use its Cast control and click a target; right-click or Escape cancels targeting.
- D starts/ends combat; the active eligible controller ends its turn. D can end turns as well.
- Open Dice for public rolls; the Private toggle is DM-only. Open Chat and send using the button or Enter.

These mappings come from code inspection; verify that the selected build exposes the controls. Missing panels/assets or invalid fixtures are blockers to record, not evidence that all gameplay tests passed.

### Choose your gameplay area

| Area | Start with | Then test |
| --- | --- | --- |
| Exploration | TC-EXP-01/02 | Walls, ownership, no-map start, enemies, map changes. |
| Dice | TC-DICE-01 | Private results, repeated animation, ability checks, exposed limits. |
| Chat/log | TC-CHAT-01 | Blank/long text, special text, privacy, room isolation. |
| Combat | TC-COMBAT-01/03 | Turn ownership, action budget, HP/defeat, spawn/remove, restart. |
| Skills | TC-SKILL-01 | Wrong targets, range, healing, multi-target, every named skill/status. |
| Inventory | TC-INV-01 | Invalid quantity/recipient, uncertain delivery, retry, persistence. |
| Connections | TC-SYNC-01/02 | DM/player interruption and fresh-match cleanup. |
| Balance | TC-BAL-01 | A controlled comparison against an owner-approved balance goal. |

For your first gameplay run, follow the **in-game smoke pass** in TESTS.md. The longer sections are there for focused testing after the basic session works.

### Important rules still awaiting confirmation

The inspected code allows free token movement even outside a token's active combat turn, while skills require an eligible turn. Do not assume another game's movement-point rules.

Damage code calculates/reports a hit roll but currently applies damage without a hit/miss gate. The user confirmed R-06: the hit roll must determine whether a damaging attack hits or misses. This creates an implementation discrepancy to investigate. The comparison rule, defense calculation, and tie behavior remain unresolved in the [skill calculation case](scenarios/10-skills-and-status-effects.md#tc-skill-08); do not invent exact successful/missed-roll expectations until those are confirmed. No runtime failure has been verified.

The legacy code does not supply the missing formula: [Combat.IsThisMiss](../../../Script/Game/Combat.cs) always returns false, ignoring its hit value. Its attack path calls this placeholder before applying damage. Legacy Warrior’s sense/dodge can separately prevent an HP change, but that is not a hit-roll-versus-defense calculation. Therefore, do not describe the missing threshold as a proven regression from working legacy hit/miss logic.

Some skill descriptions may differ from effects: Fireball is configured for one selected enemy; Turn undead applies an action-blocking status despite different descriptive wording. Compare description, configured effect, and observed result separately.

### Where the gameplay cases came from

These repository links are optional references for the developer or tester investigating a mismatch:

- [Play controls and movement](../../Script/UI/Play/PlayPanel.cs), [character/skill HUD](../../Script/UI/Play/PlayCharacterHud.cs).
- [Dice manager](../../Script/Gameplay/Manager/DiceManager.cs), [chat manager](../../Script/Gameplay/Manager/ChatManager.cs).
- [Combat actions](../../Script/Gameplay/Manager/CombatManager.cs), [turn rules](../../Script/Gameplay/Room/CombatRules.cs), [skill targeting](../../Script/Gameplay/Room/CombatSkills.cs), [damage/healing/status effects](../../Script/Gameplay/Room/CombatSkillEffects.cs).
- [Skill assets](../../Resources/Rules/Skill), [status assets](../../Resources/Rules/Status), [inventory](../../Script/Gameplay/Manager/InventoryManager.cs).
- [Match synchronization](../../Script/Gameplay/Room/MatchSession.cs), [room lifecycle](../../Script/Gameplay/Room/RoomManager.cs), [target requirements](../../../../../docs/01-game-requirements.md).

File presence and code inspection do not prove that these flows work in Play Mode or the Windows build.

**Document status:** this guide and checklist define tests. No Unity or Windows-client test run has been performed as part of writing or simplifying them.
