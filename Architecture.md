# Architecture

## Request flow

```text
Browser
  ├─ React + TypeScript application
  ├─ relative /api requests with bearer authentication
  └─ media requests
           ↓
Spring Boot / Spring Security
           ↓
Controllers → domain services → Spring Data JPA → MySQL/MariaDB
           ├─ video / advertising upload storage
           ├─ private billing-slip storage
           └─ persisted mail outbox → configured SMTP service
```

## Repository layout

- `frontend/src/routes/`: viewer, authentication, creator, advertising, support, billing, and administrator screens.
- `frontend/src/components/`: shared interface controls, media player, advertising, navigation.
- `frontend/src/lib/`: API clients, session, catalogue, and viewer-library state.
- `src/main/java/org/gp14/skopia/`: backend domain modules, security, repositories, entities, controllers, and services.
- `src/main/resources/application.yml`: environment-backed default configuration.
- `src/main/resources/mail/`: transactional email templates.
- `src/test/` and frontend `*.test.*`: automated tests.
- `docs/`: implementation notes, API collections, design evidence, and operational safeguards.

## Build and persistence

Maven runs `npm ci` and `npm run build` through `exec-maven-plugin`, then copies `frontend/dist` into `target/classes/static`. Spring Boot packages UI/API into one JAR. The source tree also currently contains older tracked static bundles; treat those as legacy generated artifacts, not the current frontend source of truth.

MySQL/MariaDB is persistent application storage. Uploads and private billing files are separate from the JAR and need independent backups. Some viewer UI state is browser/account-scoped rather than synchronized as server records; do not promise cross-device persistence for every frontend feature.

## Authentication and access

Registration/login return a signed bearer token. The frontend resolves the current identity through `/api/auth/me`; the backend enforces account and role access. Keep the auth signing secret private. No token, production credential, or privileged login is included in this wiki.

## Pattern examples

Video playback strategies separate free/premium access policy; advertising uses selectable prioritization strategies; refund status observers coordinate activity, notification, and mail behavior. See the corresponding source modules and existing FR5 design/testing notes for implementation details.
