---
name: shipd
description: Deploy and operate apps on Shipd through its CLI or MCP. Covers CLI installation, project connection, organisations and access, deployment, approvals, credential-scan exceptions, diagnosis, and bucket objects. Not for developing Shipd itself or deploying to other clouds.
---

# Shipd

Shipd is a managed cloud operated by the user's coding agent. Standard
`compose.yaml` plus `compose.deploy.yaml` describe the app; Shipd builds and runs
it. The dashboard manages personal and org projects and human actions.
Publishing uses a project token bound to the application's folder.

## Load only the current task

Read **one** reference for the immediate task; load another only as needed.
Do not preload references or copy the skill into AGENTS.md, CLAUDE.md, or
memory. Retain only project folder, operation ID, state, and next action.

| Immediate need | Read |
|---|---|
| Missing CLI, login, or wrong folder | [connect](references/connect.md) |
| Personal/org ownership, roles, invites, billing, transfers | [organisations](references/organisations.md) |
| First publish, changed source, or interrupted deployment | [deploy](references/deploy.md) |
| Create or repair Compose and public HTTP exposure | [compose](references/compose.md) |
| `SHIPD_*` variables | [env](references/platform-env.md) |
| Custom domain or DNS/TLS publication | [domains](references/domains.md) |
| `action_required`, pending approval, or secret entry | [actions](references/actions.md) |
| `LEAKED_CREDENTIAL` or a suspected scanner false positive | [safety exceptions](references/safety-exceptions.md) |
| Health or a failed public check | [diagnose](references/diagnose.md) |
| Persistent data, PostgreSQL or secret bindings | [data and secrets](references/data-and-secrets.md) |
| MCP setup or client connection | [MCP](references/mcp.md) |
| Push or CI deployment | [Git/CI](references/git.md) |
| Read, upload or delete bucket objects; `aws s3` | [objects](references/objects.md) |
| Static website from a bucket folder | [websites](references/websites.md) |
| Restore or verify a volume; DB dumps or big imports | [backups](references/backups.md), [verify](references/backup-verify.md) |

## Shared rules

- Work in the exact authenticated project root. Run CLI commands with
  `--non-interactive` (structured output, no prompts). Discover unfamiliar
  syntax with `shipd <command> --help --json`; load only that command's help.
  Installed help and returned schemas take precedence over examples here.
- Keep the user's Compose intent and existing files. Inspect before asking;
  plan before deploying new source. Existing user authorization carries
  forward; this skill grants no extra permissions.
- Never ask for tokens or secret values in chat, read credential files, or print
  secret environment values. Humans enter credentials in the hidden `shipd auth`
  terminal prompt or secrets on Shipd's returned action page.
- For a verified scanner false positive, use the reviewed exception workflow in
  optional `compose.safety.yaml`. Discuss the finding with the user before adding
  an entry; the file grants no approval and disables no credential check.
- Preserve the server-returned operation ID. A retry continues that operation;
  changed source requires a new one. Do not turn a status request into a deploy.
- A completed apply is not proof of a live website. Report the returned public
  verification evidence and URL; never invent a hostname or a successful check.
