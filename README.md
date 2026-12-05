# fleet-presence-dispatch

A reusable workflow. On every push to an app's trunk it tells that app's marketing and docs sites to rebuild, all at
the same time.

- `.github/workflows/presence-dispatch.yml`: the workflow. Usage is in its header comment. It also carries the
  feature diff script (which features a push touched or shipped, from `presence/features.json`), so nothing is
  downloaded at run time and the `uses:` pin covers the script.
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

The feature diff reads the caller repo through the API of the server the run is on (`github.server_url`), so it works
the same on GitHub and Forgejo. `kit_ref` is deprecated and ignored.

## Socials

The `feature-shipped` send to TDPPublic was removed (2026-12-05): TDPPublic moved to Forgejo and its GitHub copy is
deleted, so the send could only fail. Each app repo now sends it through `templates/release-signals` in
tdp-agent-skills. The `send_socials` and `socials_repo` inputs are still accepted, so existing callers keep working,
and do nothing.

## Where it lives

Canonical on Forgejo (`git.cluster.thedoodleproject.net/doodlemania2/fleet-presence-dispatch`; Derek, TDP-802,
2026-12-05: Forgejo only). Open PRs there. The GitHub copy is a temporary read-only push mirror: it exists only so
the callers still running on GitHub (Antiphona, MassCast, TDPdf, documenso) resolve `uses:`, and it is deleted once
they all run their presence job on Forgejo. Keep the workflow free of hostnames, tokens and other internal detail
while that copy is public (the Forgejo address comes from the run's own `github.server_url`).
