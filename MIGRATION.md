# Migration to Nebula Buildkite Hosted Agents

**Pipeline:** `hubr` / `myob-oss/hubr` ([DEVEX-4016](https://arlive.atlassian.net/browse/DEVEX-4016))
**Source platform:** Distributed Buildkite (DBK). Evidence: pipeline-level `queue: devex-dev`.
**Target:** Nebula Buildkite Hosted Agents (AWS), template "Run on Hosted Agents (Nebula)"

> Scope: this change only makes the pipeline run on Hosted Agents. The test step is unchanged.

## Blocking before the first green build

- None in code. The step uses no AWS, so no OIDC trust policy entry is needed.

## Manual steps (Buildkite)

1. [ ] Buildkite → `hubr` → Settings → Steps → **Convert to YAML Steps** if offered, then select **Run on Hosted Agents (Nebula)**. `.buildkite/pipeline.yml` is a default path.

## Changes made

| File | Change | Why |
|---|---|---|
| `.buildkite/pipeline.yml` | Removed pipeline-level `agents: queue: devex-dev`. | Hosted Agents use their default queue. |
| `MIGRATION.md` | Added this report. | Change tracking. |

## Needs verification

- The Buildkite pipeline `hubr` has no recorded builds, and the distribution export marks it inactive. The first build is also the first test of `make install-deps test` in `golang:1.14` in years.

## Deliberately not changed

- `docker#v3.9.0` with `golang:1.14` (image and plugin versions).
- `pipeline.sh` and `ops/bin/*`: the older release generator, which `.buildkite/pipeline.yml` doesn't use. It also sets `queue: $QUEUE` and triggers `hubr-myob`. If it's ever revived, it needs the same queue removal.

## Optional improvements (not applied)

- Archive the `hubr` Buildkite pipeline if nobody uses it (no builds recorded).

## References

- Migration guide (DBK → Hosted Agents, AWS): https://myobconfluence.atlassian.net/wiki/spaces/DELPLAT/pages/12002689203
- Help: `#svc-nebula`
