# Data and secret bindings

Read only when the app requires persistent data, managed PostgreSQL, or secrets.
These settings belong in the deploy override; preserve local Compose behavior.

`x-secret-env` maps environment names to secret references, never literal values:

```yaml
services:
  web:
    x-secret-env:
      DATABASE_URL: db.url
      STRIPE_KEY: stripe_key
  db:
    x-managed: postgres
secrets:
  stripe_key:
    external: true
```

This extends an existing local `db` PostgreSQL service. `db.url` is its managed
output; `stripe_key` is an external secret slot. Add only the dependencies the app
uses. Do not read existing secret values to author these bindings.

**Values only the app needs to know.** For an encryption key, a session or JWT
secret, an admin password or a signing key, never ask the human to run a command
and paste its output. Give the entry a recipe; the slot stays declared
`external: true`:

```yaml
    x-secret-env:
      SESSION_SECRET: { slot: session_secret, generate: random_bytes, bytes: 32 }
      ADMIN_PASSWORD: { slot: admin_password, generate: password }
      ADMIN_HASH: { slot: admin_hash, derive: argon2id, from: admin_password }
```

`generate` takes `random_bytes`, `password`, `uuid_v4` or `ed25519_private_key`;
`derive` takes `public_key`, `argon2id` or `sha256_hex` of a generated slot.
`deploy` fills such a slot itself, once, asks nobody, and reports only its
generation. A human who may deploy can retrieve a generated value once in the
dashboard; you never see it.
A filled slot is kept: a changed recipe warns `SECRET_RECIPE_DRIFT` and
regenerates nothing. Third-party credentials stay plain slots a human fills.

**What happens when a bound slot without a recipe has no value.** A folder
`deploy` does not apply. It returns `action_required` with one `secret_value`
action per such slot and creates nothing, so nothing is billed. Give the human
the result's `bundle.url` and code (one page for all slots; a lone slot has its
own URL), wait for the values, then run the same `deploy` again. A slot no
`x-secret-env` binds never blocks a deploy.

A Git-push deploy has no command to run again and prints no URL to you. It
builds first, then waits (`awaiting_human`) on the same requests; see the Git
reference for where the human acts and what happens next.

You cannot read, set, or verify a value, and no command takes one: it goes from
the human's browser, or from the platform's generator, into the container out of
band. `deploy` tells you whether a slot is filled, never what it holds.

**Removing a slot destroys its value.** Deleting a slot from the Compose file is
a destructive plan step: it needs confirmation, and once applied the stored value
is gone everywhere and cannot be recovered. Never remove a slot to "reset" it: a
regenerated key cannot read what the old one encrypted.

**Schema migrations.** A managed PostgreSQL service also outputs
`db.migration_url`, a URL for its migration role: it creates and owns the app's
tables and may create schemas in its own database. `db.url` and its parts only
read and write rows; bind them on long-running services such as `api` and
`worker`. Bind `migration_url` only on a cron service with
`x-schedule: "manual"`, whose base Compose entry has the app's image and
`command:` set to the migration command:

```yaml
services:
  db:
    x-managed: postgres
  api:
    x-public: true
    x-secret-env: { DATABASE_URL: db.url }
  worker:
    x-secret-env: { DATABASE_URL: db.url }
  migrate:
    x-schedule: "manual"
    x-secret-env: { DATABASE_URL: db.migration_url }
```

`shipd run migrate` runs that command; `docker compose run migrate` does
locally. `shipd run` starts from the image of the last healthy deploy, so ship a
schema change in two steps: deploy the image with the migration and code that
works on both the old and the new schema (add first, remove later), run
`shipd run migrate`, then deploy code that needs only the new schema. On the
first deploy, the app must become healthy before its tables exist.
`shipd run migrate -- <cmd>` (e.g. `-- node dist/migrate.js`) runs any command
with the DDL credential; pass only the migration. Never migrate from a
long-running service's start command: the DDL credential must not live there.

A `manual` cron never runs on its own (its CronJob is suspended); `shipd run`
is its only trigger. Any cron may be `manual`, for any on-demand job. The
command should still be safe to repeat (take a lock, do nothing when the
schema is current) and must exit; the role allows 5 connections. A cron that
binds `migration_url` with any other schedule, including a date like
`0 4 29 2 *`, is refused with `MIGRATION_CRON_REQUIRES_MANUAL`, and a
`depends_on` on a `manual` cron is refused because it would never be met.

Binding `migration_url` on a long-running or `x-public` service is refused with
`MANAGED_OUTPUT_REQUIRES_CRON` at that `x-secret-env` line; an `x-managed: s3`
service has no such output (`MANAGED_OUTPUT_NOT_SUPPORTED_BY_ENGINE`). Shipd
puts the credential only into cron containers, which no route reaches; never
copy it elsewhere. Also not supported: `depends_on` with
`service_completed_successfully` (refused; the run is a separate step),
`migrate` behind `profiles:` (never deployed), or `migrate` without `image` or
`build`. `shipd run` output redacts the URL and its password, but not a
re-encoded form such as base64; never print it.

Named volumes use `x-storage: persistent`, `object`, or `ephemeral`. Databases and
SQLite need the required durability/locking semantics; do not move them onto
object storage to avoid a warning. Account for migrations and backups before
changing stored data. Never publicly expose a database just to connect the app.

For any returned human action, use the actions route in SKILL.md. Do not add
a database, storage service, or secret slot unless the application needs it.
To read or change the objects inside an `x-managed: s3` bucket, use the objects
route in SKILL.md.
