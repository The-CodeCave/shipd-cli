# Platform environment

Shipd sets read-only variables on every workload; no `x-` key is needed:

| Variable | Value | On |
|---|---|---|
| `SHIPD_PROJECT` | the project id `--project` takes | every service |
| `SHIPD_ENVIRONMENT` | the environment name, e.g. `production`, `staging` | every service |
| `SHIPD_RELEASE` | the service's image build identity, `c` + 64 hex | `build:` services |
| `SHIPD_SOURCE_SHA` | the 40-hex commit Shipd fetched itself | `build:` services, Git deploys only |

From Railway: `RAILWAY_ENVIRONMENT_NAME` becomes `SHIPD_ENVIRONMENT` and
`RAILWAY_GIT_COMMIT_SHA` becomes `SHIPD_SOURCE_SHA`. A CLI deploy has no
`SHIPD_SOURCE_SHA`; use `SHIPD_RELEASE` as a release id there, or set the SHA
yourself in `compose.deploy.yaml`. Until the platform has recorded the
environment name, `SHIPD_ENVIRONMENT` is absent and plan says so.

They are unset locally: put defaults in code or `compose.override.yaml`, not in
`compose.yaml`. A name the Compose files set, even to the same value or `""`, wins,
and plan notes it. The first deploy after Shipd adds these restarts every workload
once, databases with volumes included. If the environment name was not yet recorded
then, the first deploy after it is recorded restarts every workload once more.
Beyond that, a redeploy with the same source and environment changes nothing,
and a new commit restarts only `build:` services.
