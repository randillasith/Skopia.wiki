# Developer setup

## Prerequisites

- Git, JDK **17**, Maven (or the included Maven wrapper).
- Node.js **24** is used by GitHub Actions. A compatible Node/npm installation must already exist: Maven uses `exec-maven-plugin`, not a Node-downloading plugin.
- A local MySQL/MariaDB database and a dedicated application database user. Do not use production credentials or data.

## Clone and configure

```bash
git clone https://github.com/randillasith/Skopia.git
cd Skopia
```

Set the following in your shell or an external private environment configuration:

```bash
export SKOPIA_DB_URL='jdbc:mysql://localhost:3306/skopia?connectionTimeZone=SERVER&preserveInstants=false'
export SKOPIA_DB_USER='skopia_app'
export SKOPIA_DB_PASSWORD='<local-database-password>'
export SKOPIA_AUTH_SECRET='<unique-random-secret-at-least-32-characters>'
export SPRING_PROFILES_ACTIVE='prod'
```

Replace placeholders; never commit real values. Generate an auth secret using an established random-secret generator (for example `openssl rand -base64 48`). Create the local database/user with appropriate permissions before startup. The environment-variable names above are read by `src/main/resources/application.yml`. Plain `.env` files are not automatically loaded by Spring Boot or these commands.

## Run the application

```bash
./mvnw spring-boot:run
```

On Windows use `mvnw.cmd`. Open **http://localhost:8081**. Maven builds the frontend and serves it alongside the backend.

## Frontend development with hot reload

Start the backend without rebuilding the frontend:

```bash
./mvnw spring-boot:run -DskipFrontend=true
```

In another terminal:

```bash
cd frontend
npm ci
npm run dev -- --host 127.0.0.1
```

Open **http://localhost:5175**. Vite proxies `/api` and `/uploads` to **http://localhost:8081**. Bind locally; the reviewed Vite version has security alerts and `vite.config.ts` otherwise enables network hosting.

## Tests and packaging

```bash
cd frontend
npm ci
npm test
npm run lint
npm run build
cd ..
./mvnw -DskipFrontend=true test
./mvnw clean package
java -jar target/skopia-0.0.1-SNAPSHOT.jar
```

The final command needs the same database/auth environment. The complete package command builds the frontend; the isolated backend-test command skips it.

## Configuration boundaries

- Mail is opt-in through `SKOPIA_MAIL_ENABLED` and the `SKOPIA_MAIL_*` SMTP settings. No SMTP secrets belong in documentation.
- Password-reset and email public origins must point to the intended canonical HTTPS host.
- Development fixtures require both the `dev` profile and explicit seed opt-in, and are blocked in `prod`/`test`. Do not enable them on the public site.
- H2 is a **test-scope** dependency in the reviewed POM. The existing `h2` profile file alone does not make the standard packaged JAR runnable with H2; use the tested test profile for automated tests rather than promising a standalone H2 demo.
- `schema.sql` is a fresh-install reference, not an existing-database upgrade script. Review [deployment safeguards](Deployment-and-Maintenance) before schema changes.
