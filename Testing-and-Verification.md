# Testing and verification

## Executed baseline — December 20, 2026

Application source commit: `23a1d45ba287bf0319f41fd9989a354539f545cb`.

- Backend: `mvn -B -DskipFrontend=true test` — **248 tests, 45 suites, zero failures/errors/skips**.
- Frontend: `npm ci`, `npm test` — **100 tests across 20 test files passed**.
- `npm run lint` — successful exit with React/hooks and related warnings; not warning-free.
- `npm run build` — successful TypeScript/Vite production build.
- Build warning: main JS bundle approximately **834.18 kB minified / 231.99 kB gzip**; route splitting remains recommended.
- `npm audit` — **6 affected packages: 1 critical, 3 high, 2 moderate**. Fixes available according to the audit; none applied in this documentation-only handover. Counts are time-sensitive and count affected packages, not distinct exploit paths. Advisory applicability depends on execution mode.
- The production-only audit also reported affected dependencies; passing functional tests must not be described as a clean security audit.

## Public verification

- `https://skopia.randillasith.me/api/health` returned HTTP 200 and `status: ok`.
- `/api/deployment` reported the reviewed application commit.
- Public demo registration: HTTP 201.
- Fresh demo login and authenticated identity read: HTTP 200.
- Viewer requests to `/api/admin/users` and `/api/billing/admin/refunds`: HTTP 403.

The account is a real dedicated public viewer account. No bearer token was included in the documentation. No real billing transaction, subscription grant, privileged-account mutation, or video upload was performed during this handover.

## Limits of this evidence

- Automated tests are not proof that all end-user flows work; the source review found gaps listed on [Known limitations](Known-Limitations).
- This review did not rerun every role through a full browser walkthrough, verify SMTP delivery, or rehearse production restore.
- Backend tests use isolated test configuration, not the production database. Database-dependent findings still need targeted MariaDB regression tests.
- The application health endpoint returns a fixed response; it is not a database-readiness test.
- Wiki/documentation changes do not fix application issues or change the deployed application SHA.

## Recommended acceptance checks before a final software release

Resolve dependency alerts; add regression tests for paused history, video-to-video progress, complaint transitions, timestamp links, and ordered playback; run tests/lint/build and representative browser/mobile checks; exercise supported schema upgrades and restore against a disposable database; verify deployment SHA, assets, readiness, and role boundaries after an approved release.
