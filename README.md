# fleet-presence-dispatch

A reusable workflow. On every push to an app's trunk it tells that app's marketing and docs sites to rebuild, all at
the same time.

- `.github/workflows/presence-dispatch.yml`: the workflow. Usage is in its header comment.
- `scripts/presence-diff.mjs`: works out which features a push touched or shipped, from `presence/features.json`.
- `schemas/features.schema.json`: the format of `presence/features.json`.

## Where the sites are told

| Caller runs on | Site repo lives on | How | Secret the caller passes |
| --- | --- | --- | --- |
| GitHub | GitHub | `repository_dispatch` `app-changed`, with `client_payload` | `dispatch_token` |
| Forgejo (an app repo, or a GitHub repo's Forgejo pull mirror via `.forgejo/workflows/`) | Forgejo | `workflow_dispatch` of every site workflow that lists `app-changed` and has a `workflow_dispatch` trigger; ref = the site's default branch, no inputs | `site_dispatch_token` |
| Forgejo | GitHub | `repository_dispatch`, as above | `dispatch_token` |
| GitHub | Forgejo | **Not possible.** The run prints a `::notice` naming the site. Call this workflow from the app's Forgejo pull mirror instead, or start the site's deploy by hand | |

A Forgejo site repo is told only if one of its workflows keeps `app-changed` in its `repository_dispatch` types (or
anywhere in the file) and has `workflow_dispatch:`. A site with none gets a warning naming it; its nightly run is the
fallback.

On Forgejo, `job.workflow_sha` is not available, so pass `kit_ref:` set to the same SHA as the `uses:` pin, or the
feature list is sent empty (it only feeds GitHub `client_payload`, so Forgejo sites lose nothing).

## Socials

The `feature-shipped` send to TDPPublic was removed (2026-12-05): TDPPublic moved to Forgejo and its GitHub copy is
deleted, so the send could only fail. Each app repo now sends it through `templates/release-signals` in
tdp-agent-skills. The `send_socials` and `socials_repo` inputs are still accepted, so existing callers keep working,
and do nothing.

Public on purpose, so public app repos can call it. It holds no hostnames, tokens or other internal detail; keep it
that way (the Forgejo address comes from the run's own `github.server_url`).
