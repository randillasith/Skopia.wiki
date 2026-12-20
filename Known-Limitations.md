# Known limitations and remaining work

This documentation handover does **not** represent a bug-fix release. Items below were identified in the December 20, 2026 review of `23a1d45`; they remain open unless a later verified release says otherwise.

## Priority fixes

1. **Dependency alerts / development exposure:** update affected dependency versions/lockfile, rerun audits and tests, and bind Vite locally by default. Audit findings include Vite, React Router, Vitest/mocker, and Undici. Static production deployment is not the same exposure as a public Vite server.
2. **Paused history:** `viewer.tsx:671–689` still saves progress to the server despite the local pause preference. Gate periodic and cleanup saves and test in-flight transitions.
3. **Per-video progress isolation:** watch-route state/refs can carry a previous video's position into the next video's saves. Scope lifecycle to video identity and test rapid navigation.
4. **Complaint transitions:** `ComplaintService.java:75–130` allows generic status changes to bypass dedicated resolution/close behavior. Centralize valid transitions and their side effects.
5. **Timestamp sharing:** generated `?t=` share links are not consumed by the player. Validate/apply the requested starting position.
6. **Sequential playback:** queue and playlist play-all do not consistently preserve order, and the autoplay preference does not initiate next-title playback. Carry explicit sequence context and handle browser autoplay policy.
7. **Recommendation honesty:** current “For you” uses a generic catalogue filter while claiming interest/history-based matching. Implement real rules or relabel it.

## Source-traced backend findings requiring targeted reproduction

- Deleting a liked video may fail on Hibernate-created schemas because the likes foreign key lacks corresponding service/entity cascade cleanup.
- `PUBLIC` is accepted for direct visibility/playback but browse queries use `PUBLISHED` only; normalize legacy statuses or query both.
- Fresh reference schema versus entity report identifier (`report_id` / `id`) requires reconciliation and disposable MariaDB migration verification.

## Product boundaries

- Checkout/refunds are simulated, not real financial settlement.
- Existing-viewer channel conversion and channel-settings editing are explicitly unavailable in the current UI.
- Some route/UI features are incomplete; the presence of navigation is not evidence of a complete backend workflow.
- A public shared viewer account is not a locked/read-only sandbox; visitors can alter its normal self-service state.

## Engineering follow-up

- Split large routes to reduce the initial JS bundle.
- Address hooks/ref/state lint warnings with behavioral tests, not blanket suppression.
- Remove legacy generated static assets and runtime uploads from version control through a separate reviewed change; preserve deployed files and data.
- Add DB-aware readiness, deterministic/versioned schema upgrades, and verified restoration procedures.

Keep these limitations visible during demonstrations and assessment. Do not mark them resolved based solely on documentation publication or the existing passing test suite.
