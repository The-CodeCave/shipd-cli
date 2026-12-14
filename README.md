# Shipd CLI

The official prebuilt `shipd` command-line client. Releases are published on
[CodeReleases](https://releases.thecodecave.de/the-codecave-gmbh/shipd-cli), the download source for
the installers, Homebrew and the GitHub Action. v0.1.41–v0.1.45 are there too, in the `archive`
channel: CodeReleases re-signed and notarized their macOS archives on import, so those checksums differ
from the copies on GitHub. The build source remains in Shipd's private source-of-truth repository;
every release records its source revision and SHA-256 checksums in `shipd-release.json` and
`SHA256SUMS`.

## Install

Homebrew on Apple Silicon, Intel macOS, or x86-64 Linux:

```sh
brew install The-CodeCave/tap/shipd
```

Homebrew pours a prebuilt, notarized binary — no Xcode, Command Line Tools, or
compiler is required. If Homebrew offers to build from source, run
`brew update` and try again.

Verified installer on Apple Silicon, Intel macOS, or x86-64 Linux:

```sh
curl --proto '=https' --tlsv1.2 -LsSf https://releases.thecodecave.de/dl/the-codecave-gmbh/shipd-cli/install.sh | sh && export PATH="${SHIPD_INSTALL_DIR:-$HOME/.local/bin}:$PATH"
```

PowerShell on x86-64 Windows:

```powershell
irm 'https://releases.thecodecave.de/dl/the-codecave-gmbh/shipd-cli/releases/latest/download/install.ps1' | iex
```

**ARM64 Linux and x86-64 Windows builds are paused.** The last release with them is v0.1.41. On
those platforms the installers stop with that message instead of installing; set
`SHIPD_VERSION=0.1.41` (PowerShell: `$env:SHIPD_VERSION = '0.1.41'`) before running the installer
to get that release. Homebrew on ARM64 Linux reports that the formula requires x86-64.

The Unix installer writes to `~/.local/bin` without `sudo`; the command above makes it available in your current terminal immediately. The installer also prints the exact command for connecting the folder if a later terminal cannot find `shipd`. The Windows installer writes to `%LOCALAPPDATA%\Shipd\bin` and adds that directory to both the current PowerShell and user PATH. Set `SHIPD_INSTALL_DIR` to an absolute directory to override the destination. Set `SHIPD_VERSION=0.1.46` to pin a release (v0.1.41 or later) instead of installing `latest`. `SHIPD_RELEASES_URL` (an `https://` base with `latest/download/` and `download/vX.Y.Z/` below it) selects another source, e.g. `https://github.com/The-CodeCave/shipd-cli/releases`.

Confirm the installed artifact:

```sh
shipd --version
```

## Connect

Open a terminal in your project's root folder, then run:

```sh
shipd auth
```

Paste the agent token from your Shipd project into the hidden prompt. Shipd verifies the token and saves it outside your repository, bound to this exact folder. Subfolders and other checkouts need their own connection.

Open your coding agent in the same folder and say:

> Deploy this project to Shipd.

The agent inspects your app with `shipd doctor`, prepares the Compose files, previews the changes with `shipd plan`, and publishes with `shipd deploy` (also named `shipd apply`). Shipd uploads the current source and runs builds and deployment on its managed executor. You do not need local Docker, cluster credentials, or a Git connection to deploy this way.

The CLI uses Shipd's official endpoint automatically. `shipd auth login` also supports browser sign-in. Self-hosted operators can choose a trusted endpoint with `shipd auth --url <https-origin>`.

Deployment output includes the public checks for DNS, TLS, HTTP responses, redirect loops, and broken critical assets. `publication.verified_urls` contains only URLs whose checks passed. A failed public check preserves the completed deployment and its operation ID; `shipd operations resume <operation_id>` rechecks it without deploying again. If the agent needs a secret or approval, it gives you the exact page to complete, then resumes the same uploaded source.

`shipd plan`, `shipd deploy`, and operation resumes emit JSON Lines in `--json` mode: progress when the execution state changes, then one final result. They wait up to 10 minutes (`--wait 30m` waits longer, up to 60m). If the wait elapses first, nothing has failed: the final line carries `timeout` and `resume_command`, stderr says so in one sentence, and the command exits 4; run the resume command to wait again instead of deploying twice. Exit 2 is reserved for usage errors. A completed apply whose public checks fail exits 1 with `state: succeeded` and `publication.status: failed`; use its resume command to recheck DNS/TLS readiness, or `shipd status` for diagnosis.

## Give your agent the Shipd skill

The optional Shipd skill teaches your agent CLI installation, project and organisation access,
publishing, and recovery. It is published on CodeReleases as its own component,
[`shipd-skill`](https://releases.thecodecave.de/the-codecave-gmbh/shipd-skill), with the same version as every CLI release. Install it from your
application's root folder:

```sh
npx skills add https://releases.thecodecave.de/the-codecave-gmbh/shipd-skill --skill shipd
```

The older address `https://releases.thecodecave.de/the-codecave-gmbh/shipd-cli` installs the same skill.

Choose your agent in the installer's prompts. This uses the
[open Agent Skills installer](https://github.com/vercel-labs/skills) and requires
Node.js; it installs instructions, not Shipd credentials. You can also copy the
entire `skills/shipd` directory from the public repository into your agent's supported skills location.
Keep `references/` beside `SKILL.md`. For Codex, a project installation belongs in
`.agents/skills/shipd`; for Claude Code, `.claude/skills/shipd`. Follow your client's
skill discovery/reload instructions, then ask it to deploy the project to Shipd.

The skill exposes a short description for discovery, a small overview when
selected, and independent references loaded only for the current task. It
uses the installed CLI's command-specific help when needed. Do not paste all of
its files into a system prompt or AGENTS.md: that defeats progressive disclosure.
The folder CLI works without the skill; installing it adds no authentication step.

## Automation and agent shells

Every ordinary command in this public `shipd` binary supports the global `--non-interactive` mode. It
implies JSON output, never opens a browser, never prompts, and is safe with stdin closed. A shell
without a TTY also suppresses interactive effects; add `--non-interactive` whenever an automation
consumer needs the machine-output contract explicitly.

The equivalent environment switch is `SHIPD_NON_INTERACTIVE=1`, which is useful when a runner
injects execution policy separately from argv.

```sh
shipd --non-interactive status
shipd --non-interactive confirmations watch cnf-01JEXAMPLE --timeout 15m
shipd --non-interactive auth login --label ci-runner
SHIPD_NON_INTERACTIVE=1 shipd status
```

Machine-readable global and per-command help describe required parameters, accepted flags,
defaults, and environment or stored-credential sources. Missing inputs return the same information
as structured JSON, including every missing parameter, so an agent can construct the next argv
without parsing prose:

```sh
shipd --help --json
shipd confirmations watch --help --json

# Exit 2 with a structured missing-parameter response for confirmation_id.
shipd --non-interactive confirmations watch
```

For authentication, `auth login --non-interactive` emits JSON Lines: a pending record containing
the verification URL and user code appears before polling, followed by one final success or error
record. Secrets are never accepted as a raw command-line argument; use `SHIPD_TOKEN` or the
folder-scoped credential created by `shipd auth`. Automation may explicitly supply one token line
through `shipd auth --token-stdin --non-interactive`; ordinary non-interactive commands never prompt.
Parse and runtime-bootstrap failures are
also structured as `shipd.envelope/v2` in machine mode; v2 adds the retry-oriented `error.help`
object without changing the published `shipd.envelope/v1` contract.

Exit codes retain their stable meanings: `0` success, `1` command failure, `2` invocation or usage
failure, and `3` a structured human action is required. `shipd mcp` is the one stdin/stdout
exception: it speaks the MCP protocol over stdio instead of emitting ordinary CLI JSON. The
separately built human-approver utility `shipd-ops` is not part of the public CLI or this
non-interactive contract.

## Deploying from CI without a token

`shipd ci deploy` deploys the commit a CI job checked out **without any Shipd credential in the
repository**. The job asks its CI provider for a short-lived OIDC id-token, the control plane
verifies that token against a binding a human already reviewed, and it returns a ten-minute,
read-only capability scoped to exactly one deploy intent. There is nothing to rotate and nothing a
repository secret could hold.

```sh
# In a GitHub Actions job with `permissions: id-token: write`.
shipd ci deploy --project shop --json
shipd ci deploy --project shop --no-wait
shipd ci deploy --project shop --wait-timeout 300
```

`--issuer` accepts `github-actions` today and refuses anything else by name. The id-token is minted
for the control plane's own origin as its audience, so a token minted for one control plane is
worthless at another; `--audience` (or `SHIPD_OIDC_AUDIENCE`) overrides that only when the operator
has configured a different one on both sides. `--wait-timeout` defaults to 600 seconds and may not
exceed 600 — the capability's own life.

Exit codes follow the ordinary contract with one thing worth reading twice. A deploy that is
waiting for CI evidence exits **0**, not 1 and not 4: when the binding gates on the very workflow
run that called this command, waiting for that evidence would deadlock the run. `succeeded`,
`awaiting_ci` and `awaiting_action` exit 0; `failed` and `superseded` exit 1; a `--wait-timeout`
that elapses exits 4 **with the intent still running** — re-run the command to wait again, on the
same commit and therefore the same intent.

The id-token and the capability appear in no output, log line or diagnostic, even when the control
plane echoes them back inside a refusal message. A pending human action is printed with its URL and
host but never its verification code: that belongs to the person approving on the dashboard, and a
CI log is a broadcast channel.

For GitHub Actions, prefer the official Action, which pins an exact CLI version and verifies its
checksum before executing anything.

## Verification and platform status

Installers verify the selected archive against the release's `SHA256SUMS` before replacing an existing binary. Linux archives are statically linked musl binaries. Windows is built and smoke-tested as a first-class release target, but receives less field coverage than Apple Silicon and Linux today.

macOS binaries from v0.1.1 onward are Developer ID signed with hardened runtime and accepted by Apple’s notarization service before publication. Version v0.1.0 remains unsigned. The standalone executable cannot carry a stapled notarization ticket, so Gatekeeper may need network access to retrieve Apple’s ticket on first use. From v0.1.46 CodeReleases signs and notarizes the macOS binaries and signs every release file and its `SHA256SUMS` (`SHA256SUMS.sig`, `<file>.sig`) with The CodeCave's key, published at `https://releases.thecodecave.de/dl/the-codecave-gmbh/keys/current.pub`; `crel verify <file>` checks them. Windows builds do not yet carry Authenticode signatures.

Report suspected vulnerabilities privately to security@thecodecave.de ([SECURITY.md](SECURITY.md)) and [LICENSE](LICENSE) for the binary distribution terms.
