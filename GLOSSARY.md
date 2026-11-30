# Flow Runner

A browser extension that locally rewrites Google Flow's regional eligibility response for single-account and multi-account sessions.

## Language

**Account Slot**:
The numeric Google multi-account session index embedded in a Flow URL prefix (`/u/<n>/`), where slot `0` or an unprefixed path targets the default signed-in session.
_Avoid_: profile, user ID, tenant

**Batch Configuration Request**:
The Google Flow `batchexecute` RPC request carrying the regional eligibility flag (`cPZSdc`) for either the default session or an Account Slot.
_Avoid_: API call, config endpoint

**Unsupported Country Route**:
The regional block page Google Flow navigates a session to (`/unsupported-country` or `/u/<n>/unsupported-country`) when regional eligibility is rejected.
_Avoid_: error page, geo-block screen

**Recovery Navigation**:
A user-initiated return from an Unsupported Country Route back to the same Account Slot's Flow home (`/u/<n>/` or `/`).
_Avoid_: auto-redirect, hard reload
