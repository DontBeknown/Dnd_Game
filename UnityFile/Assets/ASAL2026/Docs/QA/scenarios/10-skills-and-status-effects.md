# Skills and status effects

[All scenarios](../TESTS.md) · [Beginner guide and environment](../README.md)

All cases start **Not Run**. Use the guide to record results. Proposed expectations require owner confirmation before Pass/Fail; preserve confirmed-rule judgments separately.

## Cases in this scenario

- [TC-SKILL-01 — Cast a valid learned skill](#tc-skill-01)
- [TC-SKILL-02 — Invalid target and cancel](#tc-skill-02)
- [TC-SKILL-03 — Range, diagonal, and walls](#tc-skill-03)
- [TC-SKILL-04 — Heal, self, ally, and zero HP](#tc-skill-04)
- [TC-SKILL-05 — Multi shots follow-up targets](#tc-skill-05)
- [TC-SKILL-06 — Area skills and race restrictions](#tc-skill-06)
- [TC-SKILL-07 — Buffs, dodge, taunt, and expiry](#tc-skill-07)
- [TC-SKILL-08 — Attack and healing calculations](#tc-skill-08)
- [TC-SKILL-09 — Passive skills and details](#tc-skill-09)
- [TC-SKILL-10 — Every skill, pagination, and ownership](#tc-skill-10)

**Scenario:** Skills and status effects.

**Shared setup:** Prepare valid saved characters/enemies that actually own the skill under test. Ask the developer for fixtures across classes/races if necessary; do not edit production data or invent unlocked skills. Start combat and wait for the caster's eligible turn. Repeat named variants as separate attempts.

<a id="tc-skill-01"></a>

## TC-SKILL-01 — Cast a valid learned skill

1. Inspect the caster, read the skill detail/hit/damage labels, and use an available active skill.
2. If prompted, click a valid target.
3. Compare actions, target HP/status, feedback, and logs on both clients.

**Expected — Proposed:** Proposed skill definition governs target, cost, and effect; exactly one accepted cast applies once. P casts its own character and D casts an enemy. A disabled button alone is not proof of backend correctness.

**Cleanup:** Reset HP/status or begin a fresh encounter.

<a id="tc-skill-02"></a>

## TC-SKILL-02 — Invalid target and cancel

1. Begin a targeted skill, then right-click/Escape to cancel.
2. Repeat with an ally for enemy-only skills, enemy for ally-only, empty space, and an invalid race for race-restricted skills.

**Expected — Proposed:** Cancel does not spend an action or apply an effect. Invalid targets do not change combat state. Record how targeting resumes/exits; do not require an unconfirmed message string.

**Cleanup:** Cancel targeting and return to a clean turn.

<a id="tc-skill-03"></a>

## TC-SKILL-03 — Range, diagonal, and walls

1. Using Slash, test adjacent horizontal/vertical, diagonal, and just-outside positions.
2. Repeat with a ranged skill at its stated boundary and with a wall between caster/target.
3. Use exact supported positions or ask for a safe fixture.

**Expected — Proposed:** Current range uses |dx|+|dy|, with Slash range 1; diagonal and wall/line-of-sight policy must be confirmed. Record accepted targets and distances rather than assuming another tabletop ruleset.

**Cleanup:** Restore positions and action budget.

<a id="tc-skill-04"></a>

## TC-SKILL-04 — Heal, self, ally, and zero HP

1. With a caster that owns Heal, test a damaged ally, self if selectable, full-HP ally, zero-HP ally, and enemy in separate fresh attempts.
2. Record level, ability modifier, roll, actual healing, action cost, and final HP.

**Expected — Proposed:** Ally targeting and healing clamp follow the proposed rule. Current implementation scales a dice-plus-modifier amount by level and permits selected allies at zero HP; exact healing formula, self/revival, and wasted-action behavior need confirmation.

**Cleanup:** Restore HP and fresh combat state.

<a id="tc-skill-05"></a>

## TC-SKILL-05 — Multi shots follow-up targets

1. Use Multi shots on enemy E1, attempt E1 again, then E2 and E3, then a fourth enemy.
2. Repeat after ending the turn midway and after a target leaves range.

**Expected — Proposed:** Current data permits up to three distinct targets with one initial action cost and constrained follow-ups. Repeated/fourth/stale follow-ups do not deal extra damage or overspend actions. Confirm whether all three are optional and how interrupted follow-ups behave.

**Cleanup:** Reset enemies and begin a fresh turn.

<a id="tc-skill-06"></a>

## TC-SKILL-06 — Area skills and race restrictions

1. Place valid and invalid targets inside, at, and outside the stated area.
2. Separately use Circle slash, Roar, and Turn undead with a caster that owns each; include Zombie/non-Zombie variants according to the live asset.

**Expected — Proposed:** Only eligible targets receive the proposed damage/status once. Current area policy is caster-centered, not automatically a clicked blast radius. Fireball is configured as single-target despite its name; do not assume it is area damage.

**Cleanup:** Reset targets/statuses between each skill.

<a id="tc-skill-07"></a>

## TC-SKILL-07 — Buffs, dodge, taunt, and expiry

1. Apply the statuses in the status matrix below using their owning skills.
2. Observe application, next turns, attacks, repeat application, and source removal.
3. Compare ability modifiers, action availability, and status labels.

**Expected — Proposed:** Effects and expiry match the owner-confirmed rule. Code-derived duration/countdown/stacking behavior is provisional; especially distinguish source-turn and target-turn expiry. An identical icon is not proof of a correct modifier.

**Cleanup:** Start a fresh encounter between status variants.

<a id="tc-skill-08"></a>

## TC-SKILL-08 — Attack and healing calculations

1. In a clean encounter, record skill, class/race, level, ability, statuses, rolled faces, reported hit/damage, and HP before/after.
2. Compare a normal cast, buffed cast, and level-boundary fixture where available.

**Expected — Confirmed R-06, with unresolved calculation details:** The hit roll determines hit or miss; valid damaging attacks must not universally bypass that decision. DamageEffect currently lacks this gate, which is a code-review discrepancy rather than an executed failure. Before judging particular rolls, confirm the comparison/defense formula and tie behavior under G-01. Then add separate attempts below, at, and above the approved threshold, recording hit/miss, HP change, and action cost. Expected HP, cost-on-miss, and status consumption on a miss must follow their confirmed rules; these details remain unconfirmed. Do not import a D&D formula for damage scaling, criticals, or healing.

**Cleanup:** Restore fixtures; mark hidden roll components unverified rather than fabricating exact arithmetic.

<a id="tc-skill-09"></a>

## TC-SKILL-09 — Passive skills and details

1. Open characters with each passive in the matrix; inspect skill lists, details, and any documented effect condition.
2. Try normal UI actions only.

**Expected — Proposed:** Passive entries are readable and do not appear as ordinary active casts. Empty effect arrays do not prove a passive is missing: some may be descriptive or applied during character generation. Ask which mechanical effects are intended.

**Cleanup:** Close details and restore fixtures.

<a id="tc-skill-10"></a>

## TC-SKILL-10 — Every skill, pagination, and ownership

1. Use the matrix below to record one separate attempt per skill and relevant case.
2. On characters with several skills, inspect every page, return to page one, and compare visible details to the selected cast.
3. Inspect unauthorized tokens through normal UI.

**Expected — Proposed:** All 26 inspected skill assets have a documented coverage route; each eligible fixture shows its correct learned/passive set with no page-slot mismatch. Missing fixtures are Blocked coverage, not a passing all-skills claim.

**Cleanup:** Close panels and reset fixture encounters.

## Skill coverage matrix

Repeat the linked case IDs for **each** listed skill using an eligible character/enemy. Record the skill name/ID with the execution result. These are inspected asset configurations, not newly approved rules.

| Skill asset labels | Cases and extra checks |
| --- | --- |
| Slash, Bonk | TC-SKILL-01/02/03/08: single enemy, configured range 1, cost 1. |
| Single shot, Ice shot, Lightning Strike | TC-SKILL-01/02/03/08: single enemy, configured range 15, cost 1. |
| Fireball, Holy Shot | TC-SKILL-01/02/03/08: single enemy, configured range 10, cost 1; do not infer AoE/multiple targets from names or projectile count. |
| Multi shots | TC-SKILL-05: up to three distinct follow-up targets, configured range 10, initial cost 1. |
| Circle slash | TC-SKILL-06/08: caster-centered enemy area, configured range 1. |
| Roar | TC-SKILL-06/07: enemy area, configured range 5, taunt source/expiry. |
| Turn undead | TC-SKILL-06/07: configured range 5 and race restriction; description versus action-blocking status needs confirmation. |
| Heal | TC-SKILL-04/08: selected ally, healing formula/zero-HP behavior. |
| Rage, Focus, Amplify Magic, Ancestor Guidance, Warrior’s sense | TC-SKILL-01/07/08: self effects, cost, modifier/dodge behavior, and expiry/consumption. |
| Blessing | TC-SKILL-06/07: all eligible allies rather than one clicked target. |
| Brrr, Master of forest, Mind resistance, Reincarnated, Remainder, Sense of wild, Size matter, Versatile | TC-SKILL-09/10: each passive's text, eligibility, and any approved mechanical effect. |

## Status-effect coverage matrix

For TC-SKILL-07, record the source token, target token, application turn, each next turn, and the exact action that consumes/expires the effect. Numbers below describe assets; confirm their gameplay interpretation.

| Status | Inspected configuration and check |
| --- | --- |
| Amplify Magic | Duration 2, ability-point bonus +2 with its configured ability filter; observe modifier recalculation and expiry. |
| Ancestor Guidance | Duration 2, ability-point bonus +2 with its configured filter; do not assume this is a direct +2 roll modifier. |
| Blessing | Duration 3, ability-point bonus +1; check all eligible allies and odd/even score boundaries. |
| Dodge | Expires at target turn; one damage application may consume it. Check Warrior’s sense, a blocked attack, and a later attack separately. |
| Focus | No numeric turn duration, consumed on attack; check configured bonus damage and consumption. |
| Rage | Duration 2, extra hit dice per term; inspect both roll components and modifier behavior. |
| Roar | Expires at source turn, constrains enemy targeting to a living taunt source; test source removal/defeat and multiple sources. |
| Turn undead | Duration 1, blocks actions; check target-turn countdown and exact skipped-action policy. |

The code replaces an existing status of the same ID rather than stacking duplicate entries. Confirm refresh/stacking intent before assigning Pass/Fail.
