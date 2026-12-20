# Features and roles

## Functional modules

- **FR1 — Video content and playback:** public catalogue, search/category filtering, video details and playback, viewer comments, watchlist/history, and creator video-management APIs.
- **FR2 — Subscriptions and payment:** plans, simulated orders and payment history, subscription entitlement, receipts, and administrator refund workflows. No real processor or settlement.
- **FR3 — Reports and complaints:** viewer report submission/tracking, support queues, assignment, priority, resolution, and history.
- **FR4 — Notifications and recommendations:** persisted user notifications and announcements. The current “For you” selection is not genuinely personalized; see limitations.
- **FR5 — Advertising:** campaigns, creative uploads, targeting/placement, scheduling/expiry, serving, impressions, and performance reporting.
- **FR6 — Administration:** account/staff management, video moderation, plans/refunds, announcements, and activity views.

This is a module inventory, not a claim that every screen is complete or free of defects. [Known limitations](Known-Limitations) is part of the handover.

## Role boundaries

- **Guest:** public discovery and eligible free playback.
- **Registered Viewer:** authenticated viewer features and their own records.
- **Content Creator:** permitted own-content management.
- **Marketing Officer:** advertising operations.
- **Support Officer:** complaint operations.
- **Administrator:** platform administration and authorized management functions.

Server-side authorization is authoritative. The public demo has viewer access only. Creator registration is supported, but converting an existing viewer through `/studio/create` and changing channel settings are explicitly unavailable in the current UI. Do not describe channel-scoped moderation as fully delivered merely because a route exists.

## Useful entry points

- Viewer: `/browse`, `/search`, `/watch/:id`, `/watchlist`, `/history`, `/notifications`, `/reports`.
- Billing: `/plans`, `/subscription`, `/billing`.
- Creator: `/studio`, `/studio/upload`.
- Marketing: `/campaigns`.
- Support: `/queue`.
- Administration: `/admin`.

Protected screens require the relevant server-granted role; a public demo viewer is expected to be refused staff access.
