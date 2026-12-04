# Complete human actions

Read when an operation returns `action_required` or a pending confirmation.

1. Preserve the outer managed payload's operation ID and every returned action.
   Actions live inside its `result`, which can have a different nested operation
   ID. Resume managed deployment with the outer ID, not that nested ID. Use the returned fields;
   different command versions can expose different envelope schemas.
2. Explain each action's purpose and consequence. When the result has a
   `bundle`, it is the one page for every listed action: open or show
   `bundle.url` once, with `bundle.display_host` and `bundle.verification_code`,
   and name the actions by kind and message instead of opening each action's
   own `url`. Without a `bundle`, open or show each action's exact `url`. Use
   the client's supported navigation flow, check the host against the
   configured Shipd installation and display it. The page handles secrets,
   billing, provider authorization or approval; never invent its URL or ask the
   user to navigate through settings.
   The link works only for a human signed in to the Shipd dashboard as the
   account that started the work: the account itself, or the one that
   authorized this CLI login or MCP connection. Signed out, the page sends
   them to sign in and back. Any other account, and anyone holding only the
   link, sees "Link not found"; that is not a broken link. Do not fetch the
   page yourself: without that sign-in it shows and decides nothing.
3. Secret/password/payment values belong on that page and never in agent chat,
   terminal arguments, tool arguments, logs, or saved project files. A verification
   code, if this surface returns one, identifies the action; it is not a credential.
   Never claim a missing code or fabricate one.
4. Use `shipd confirmations watch <id> --timeout 5m --non-interactive` if a
   bounded watcher fits the harness, otherwise
   `shipd confirmations status <id> --non-interactive` when resuming. `<id>` is
   `bundle.bundle_id` when the result has a bundle, else the action's
   `confirmation_id`. A bundle's watch ends once none of its requests is
   pending and lists each one's state; only `approved` means all were approved.
   Expiry/timeout is not approval. Avoid tight repeated polling.
5. On approval, managed local deployments continue with
   `shipd operations resume <operation_id> --non-interactive`. Other operations
   follow their returned retry hint or command-specific help (for example, Git
   binding uses its confirmation ID). Resume the exact requested action, not a
   fresh deploy of possibly changed files.

One `action_required` can list several actions of different kinds: approvals,
billing and secret values a deployment needs are returned together. Have the user
complete all of them before resuming. A resumed deployment can return one more
`action_required` under the same operation ID, for approvals that depend on the
live plan (a destructive change, a public data exposure); that is not a repeat.

One link per deploy. Running the same deploy again returns only what is still
open, with a fresh `bundle.url`; the bundle ID and its verification code stay
the same, and the earlier link stops working. Give the user the latest link
only, and wait with the watcher rather than rerunning while they are on the
page. A result without `bundle` (one new request, a `compose.safety.yaml`
review, an older control plane) keeps a link per action.

A Git-push deploy that waits on a human returns no action to you; the Git
reference says where its requests appear and how it continues.

For a `compose.safety.yaml` false-positive review before upload, no uploaded
operation exists yet. After approval, rerun `plan`/`deploy` from the same folder
as the action directs. Offline `validate` cannot verify server approval and may
still report `SAFETY_EXCEPTION_REVIEW_REQUIRED`; use online `plan` to continue.

`declined`, `cancelled`, `expired`, and `failed` are terminal outcomes. Do not
reopen the same request automatically or treat it as consent. Explain what
stopped the operation; a fresh request needs relevant user intent. If multiple
independent actions remain, keep them visible instead of silently completing
only the first.

An MCP client with URL elicitation may carry the same human handoff: one
elicitation for the bundle (its ID is the elicitation ID), or one per action
when there is none. Elicitation completion is a signal to check/resume the
operation, not permission for unrelated effects. If URL elicitation is unavailable, show the provided action and retain
its IDs for the next turn.

The user's prior deployment request already authorizes ordinary preparation and
deployment within its scope. Do not add a generic approval ceremony before every
command. Shipd's explicit cost, destructive-change, and secret boundaries still
apply to the exact operation returned.
