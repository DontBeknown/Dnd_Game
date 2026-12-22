# Accounts

[All scenarios](../TESTS.md) · [Beginner guide and environment](../README.md)

All cases start **Not Run**. Use the guide to record results. Proposed expectations require owner confirmation before Pass/Fail; preserve confirmed-rule judgments separately.

## Cases in this scenario

- [TC-ACC-01 — Open the game](#tc-acc-01)
- [TC-ACC-02 — Sign in](#tc-acc-02)
- [TC-ACC-03 — Register a new account](#tc-acc-03)
- [TC-ACC-04 — Try invalid input, then correct it](#tc-acc-04)
- [TC-ACC-05 — Switch accounts](#tc-acc-05)

**Scenario:** a tester can open the game and use the correct account.

**Shared setup:** Main in the Editor plus the matching Windows build; isolated test services; disposable D and P accounts.

<a id="tc-acc-01"></a>

## TC-ACC-01 — Open the game

1. Enter Play Mode from Main in the Editor.
2. Launch the Windows executable.
3. Inspect the first screen and any startup errors.

**Expected — Proposed:** each client shows usable Login controls without overlapping active screens. Record service errors separately from UI errors.

**Cleanup:** continue to sign-in or stop both clients.

<a id="tc-acc-02"></a>

## TC-ACC-02 — Sign in

1. Sign D in on the Editor.
2. Sign P in on Windows.
3. Compare displayed names and check whether Lobby/discovery is usable.

**Expected — Proposed:** each client uses its own account and reaches Lobby; no previous account's data appears.

**Cleanup:** remain signed in for room checks, or sign out.

<a id="tc-acc-03"></a>

## TC-ACC-03 — Register a new account

**Extra setup:** a new disposable account alias N.

1. Open Registration and enter a synthetic display name and matching credentials.
2. Submit once and observe account/profile completion.
3. Sign out, relaunch, and sign N in again.

**Expected — Proposed:** one usable account/profile exists and its display name persists. Record any profile-retry screen rather than creating duplicate accounts to bypass it.

**Cleanup:** sign out; retain N for retest or use the authorized test-account cleanup process.

<a id="tc-acc-04"></a>

## TC-ACC-04 — Try invalid input, then correct it

1. In separate attempts, try empty email, empty password, and an incorrect password.
2. In Registration, try a blank display name and mismatching password confirmation.
3. Record feedback, then correct the inputs and retry with valid test data.

**Expected — Proposed:** invalid input does not authenticate/create an unintended account; feedback and retry are usable. Exact length/password limits need confirmation.

**Cleanup:** sign out and clear credential fields. Do not include passwords in evidence.

<a id="tc-acc-05"></a>

## TC-ACC-05 — Switch accounts

1. Sign D out from Lobby.
2. Sign P in on that same client.
3. Inspect the display name and visible account-specific data.

**Expected — Proposed:** D's UI/session state is cleared and subsequent actions belong to P.

**Cleanup:** sign P out unless the next case needs it.
