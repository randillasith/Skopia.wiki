# Deployment and maintenance

## Public service

- Live site: **https://skopia.randillasith.me/**
- Application response check: `/api/health`.
- Deployment receipt: `/api/deployment`.

The repository documents a VPS-hosted `skopia.service`, an external private environment file, and a cron-driven main deployment. This handover checked the public endpoints; it did not independently audit or change the host script, service, database, or backup configuration.

## Documented release flow

1. Work on a feature/documentation branch and obtain appropriate review.
2. GitHub Actions tests frontend/backend and packages the application.
3. An approved merge to `main` makes the commit eligible for the VPS cron deployment.
4. On main pushes, the workflow waits for the public receipt to match the expected SHA and checks public health/browse.

The host cron deploys independently of Actions: do not assume a failed workflow prevents deployment after a main push. Respect repository protection and do not bypass review to publish documentation.

## Protect persistent state

Before production changes, take and verify backups of the database, uploads, private billing storage, environment file, previous JAR, and deployment receipt. Keep backups private and outside Git. Rehearse DB/files/JAR restoration on isolated infrastructure. JAR rollback alone cannot reverse a schema change.

The current application uses Hibernate `ddl-auto=update` plus compatibility migration runners; `schema.sql` is not a production upgrade command. Existing schema/entity mismatches and DB readiness are open safeguards, not completed operational guarantees.

## Operational checklist

- Keep auth/SMTP/database credentials external and least-privilege.
- Disable development fixtures in production.
- Rotate/recover the deliberately public viewer account if visitors change it; keep its wiki entry current. Never grant it staff access.
- Monitor disk/media growth, service errors, mail-outbox failures, and failed deployment probes.
- Add a database-aware readiness check before treating health as proof of successful migration.
- Verify backup retention and perform restore drills; this documentation does not assert they already exist.

Further source documentation: [main deployment](https://github.com/randillasith/Skopia/blob/main/docs/main-auto-deploy.md) and [schema/release safeguards](https://github.com/randillasith/Skopia/blob/main/docs/schema-and-release-safeguards.md).
