# workflows

Reusable GitHub Actions workflows shared across repos managed by the
[autopilot](https://github.com/arap-korir/autopilot) daemon.

## Versioning

Pin to a sliding major tag in caller workflows:

```yaml
uses: arap-korir/workflows/.github/workflows/<verb>.yml@v0
```

`v0` is force-pushed by `release-tag.yml` to the latest stable `v0.x.y` on
every release. Pin to a specific patch (`@v0.1.0`) if you need
immutability.

## Workflows

| Workflow           | Trigger (in caller)                         | Purpose                                                    | Self-gates on                                          |
| ------------------ | ------------------------------------------- | ---------------------------------------------------------- | ------------------------------------------------------ |
| `format.yml`       | `pull_request`                              | Run `pnpm format:check` (or named script)                  | `package.json` + script presence                       |
| `migrate.yml`      | `pull_request` (validate) + `push` (deploy) | Validate Supabase migrations on PR, push to prod on merge  | `supabase/migrations/` directory                       |
| `deploy.yml`       | `push` to develop                           | Deploy to Vercel                                           | `vercel_org_id` + `vercel_project_id` inputs non-empty |
| `drift.yml`        | `push` to `auto/**`                         | Detect force-pushes that invalidate advisor verdicts       | (autopilot caller convention)                          |
| `schema-drift.yml` | scheduled / manual                          | Detect live Supabase schema drift vs local migrations      | always runs (caller decides when)                      |
| `guard.yml`        | `workflow_run.types: [completed]`           | Post `ci-failed` marker on auto/\* PRs whose CI failed     | `auto/*` branch name                                   |
| `conflict.yml`     | `push` to develop                           | Post `conflict-detected` marker on CONFLICTING auto/\* PRs | mergeable state                                        |

Each workflow auto-no-ops cleanly when its prerequisites are missing —
non-Supabase repos can call `migrate.yml`, non-Vercel repos can call
`deploy.yml`, etc., and the job runs as a fast pass-through.

## Secrets

| Workflow           | Required                                        | Optional                                                                         |
| ------------------ | ----------------------------------------------- | -------------------------------------------------------------------------------- |
| `migrate.yml`      | —                                               | `SUPABASE_ACCESS_TOKEN`, `SUPABASE_DB_PASSWORD`, `SUPABASE_MANAGEMENT_API_TOKEN` |
| `deploy.yml`       | —                                               | `VERCEL_TOKEN` (required only when Vercel inputs are set)                        |
| `schema-drift.yml` | `SUPABASE_ACCESS_TOKEN`, `SUPABASE_DB_PASSWORD` | —                                                                                |
| All others         | —                                               | —                                                                                |

Pass via `secrets: inherit` from the caller workflow.

## Releasing

Push a stable `v<MAJOR>.<MINOR>.<PATCH>` tag (e.g., `git tag v0.1.0 && git push origin v0.1.0`).
The `release-tag.yml` workflow force-updates `vMAJOR` and `vMAJOR.MINOR`
to point at the same commit. Pre-release tags (`-rc.1`, `-beta.2`) are
ignored and never advance the sliding aliases.
