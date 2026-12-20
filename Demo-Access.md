# Demo access

## Live application

- Website: **https://skopia.randillasith.me/**
- Sign in: **https://skopia.randillasith.me/login**
- Username: `skopia_public_demo`
- Password: `SkopiaDemo-0xFjfrrNeCV78XlW`
- Role: **Registered Viewer** — no staff, administrator, creator, or premium grants at verification.

This is a deliberately public, shared demonstration account, not a private credential. Registration, sign-in, authenticated identity, and rejection of administrator access were verified on December 20, 2026. The password is intentionally published with the project owner's approval.

## Suggested walkthrough

1. Open the website and browse as a guest.
2. Sign in with the public demo login above.
3. Search or filter the available catalogue and open a free published video.
4. Try viewer features such as watchlist, profile, notifications, and viewing history where records are available.
5. Open the plans/billing screens to inspect the explicitly simulated workflow. Do not enter real payment details.
6. Sign out when finished.

Catalogue availability depends on the deployed database; this account creation did not upload videos, fabricate notifications, grant subscriptions, or create sample purchases.

## Shared-account rules

- **Never enter personal information, real card details, confidential reports, or reusable passwords.** Other visitors share this account and can see its account data.
- Please do not change its username/password, close the account, or delete shared demonstration records.
- Those rules are courtesy guidance, not technical restrictions. Ordinary self-service account editing remains available, so another visitor may disrupt the login. The owner must rotate/recover it if that happens and update this page.
- Use a separate personal account for private use. No public staff or administrator password is provided.
- Production development-seed accounts must stay disabled. Do not enable seeded privileged users to make a public demo work.

## Verification performed

Registration returned HTTP 201; login and authenticated `/api/auth/me` returned HTTP 200. The identity was `REGISTERED_VIEWER`, active, non-premium, and without a staff grant. Requests to `/api/admin/users` and `/api/billing/admin/refunds` returned HTTP 403. Bearer tokens are not published.
