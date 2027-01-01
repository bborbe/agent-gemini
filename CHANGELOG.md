# Changelog

All notable changes to this project will be documented in this file.

## Unreleased

- chore: update github.com/bborbe/cqrs to v0.6.21, github.com/bborbe/errors to v1.7.5, github.com/bborbe/kafka to v1.31.0, github.com/bborbe/sentry to v1.11.5, github.com/bborbe/service to v1.12.5, github.com/bborbe/vault to v0.13.1, github.com/onsi/ginkgo/v2 to v2.41.1, github.com/onsi/gomega to v1.47.7, google.golang.org/genai to v1.85.0

## v0.4.0

- refactor: switch vault domain types from github.com/bborbe/vault-cli/pkg/domain to github.com/bborbe/vault/pkg/domain

## v0.3.7

- fix: derive the `hack/build-job.yaml` `vendor` init container's Go image from the built ref's `go.mod` `go` directive (`hack/build-cluster.sh` renders `golang:<directive>`), and bump the template's fallback pin to `golang:1.27.5` to match `go.mod` — a Go bump no longer leaves the build job behind

## v0.3.6

- docs: use the new agent-gemini checkout path in the README

## v0.3.5

- chore: update go module dependencies

## v0.3.4

- chore: update Go to 1.27.5 and github.com/bborbe/agent to v0.151.0, github.com/bborbe/cqrs to v0.6.19, github.com/bborbe/errors to v1.7.2, github.com/bborbe/kafka to v1.30.5, github.com/bborbe/sentry to v1.11.2, github.com/bborbe/service to v1.12.3, github.com/bborbe/time to v1.27.31, github.com/bborbe/vault-cli to v0.207.1, github.com/onsi/ginkgo/v2 to v2.36.0, github.com/onsi/gomega to v1.45.0, google.golang.org/genai to v1.81.0

## v0.3.3

- chore: update github.com/bborbe/agent to v0.150.0, github.com/bborbe/vault-cli to v0.203.1, github.com/onsi/ginkgo/v2 to v2.35.0

## v0.3.2

- chore: update github.com/bborbe/agent to v0.149.0, github.com/bborbe/cqrs to v0.6.18, github.com/bborbe/errors to v1.7.1, github.com/bborbe/kafka to v1.30.4, github.com/bborbe/sentry to v1.11.1, github.com/bborbe/service to v1.12.2, github.com/bborbe/time to v1.27.30, github.com/bborbe/vault-cli to v0.200.6, google.golang.org/genai to v1.79.1

## v0.3.1

- chore: remove 21 stale vulnerability ignore IDs
- ci: install Trivy from a pinned, checksum-verified release tarball so the test job stops failing on the removed `apt-key` helper

## v0.3.0

- feat: `make build` resolves `BUILD_TARGET` from a bounded sun probe - sun when reachable, local docker as the fallback. An explicit `BUILD_TARGET` always wins, and the decision prints at parse time so it is visible under `make -n`

## v0.2.4

- chore: update github.com/bborbe/agent to v0.139.7, github.com/bborbe/kafka to v1.29.12, github.com/bborbe/time to v1.27.26, github.com/bborbe/vault-cli to v0.191.0, github.com/onsi/ginkgo/v2 to v2.34.0

## v0.2.3

- chore: restate the do-not-merge contract in the gate workflow

## v0.2.2

- fix: keep the existence probe's stderr out of the existence signal — a warning on a successful `kubectl get` (the client/server version-skew warning) was read as an existing Job and failed every build with a false message

## v0.2.1

- fix: harden the cluster build runner — the namespace is read back from the rendered manifest instead of the environment, a kubectl error fails loudly instead of reading as an absent Job, `TIMEOUT` is parsed as base 10, `SOURCE_DATE_EPOCH` is covered by the newline rejection, both init containers drop all capabilities and cannot escalate, and `upload` / `clean` say they did nothing when `BUILD_TARGET` is not `local`

## v0.2.0

- feat: build the image inside a cluster via `make build BUILD_TARGET=<cluster>`

## v0.1.17

- chore: update github.com/bborbe/agent to v0.136.0, github.com/bborbe/cqrs to v0.6.15, github.com/bborbe/errors to v1.6.6, github.com/bborbe/kafka to v1.29.11, github.com/bborbe/sentry to v1.10.7, github.com/bborbe/service to v1.11.2, github.com/bborbe/time to v1.27.25, github.com/bborbe/vault-cli to v0.185.1, google.golang.org/genai to v1.77.0

## v0.1.16

- chore: update github.com/bborbe/agent to v0.129.1, github.com/bborbe/cqrs to v0.6.13, github.com/bborbe/errors to v1.6.4, github.com/bborbe/kafka to v1.29.0, github.com/bborbe/sentry to v1.10.6, github.com/bborbe/vault-cli to v0.183.0, google.golang.org/genai to v1.76.0

## v0.1.15

- chore: update Go to 1.27.3 and github.com/bborbe/agent to v0.114.0, github.com/bborbe/kafka to v1.28.5, github.com/bborbe/sentry to v1.10.5, github.com/bborbe/service to v1.11.1, github.com/bborbe/time to v1.27.18, github.com/bborbe/vault-cli to v0.177.0

## v0.1.14

- chore: update Go to 1.27.2 and github.com/bborbe/agent to v0.101.0, github.com/bborbe/cqrs to v0.6.12, github.com/bborbe/errors to v1.6.3, github.com/bborbe/kafka to v1.27.1, github.com/bborbe/sentry to v1.10.4, github.com/bborbe/service to v1.10.16, github.com/bborbe/time to v1.27.16, github.com/bborbe/vault-cli to v0.169.4, github.com/onsi/ginkgo/v2 to v2.33.1, github.com/onsi/gomega to v1.44.0, github.com/prometheus/client_golang to v1.25.0, google.golang.org/genai to v1.75.0

## v0.1.13

- fix: bump `osv-scanner` to v2.6.0 and `golang.org/x/net` to v0.60.0 so the Linux vulnerability gates stop failing. v2.3.1 pins `golang.org/x/tools` v0.38.0, whose SSA builder aborts with `unexpected expr: *ast.KeyValueExpr` on the promoted-field composite-literal key Go 1.27 permits in the Linux stdlib, so a repo on the old pin passes locally on darwin and fails only in Linux CI. `x/net` v0.58.0 carries `GO-2026-6603/6610/6611/6612/6617`, which fail both `vulncheck` and `trivy`.

## v0.1.12

- chore: update Go to 1.27.1

## v0.1.11

- fix: `make build` refuses to stamp a version onto a tree that is not that version's tag (`check-version-tag`, escape hatch `ALLOW_UNTAGGED_BUILD=1`). `VERSION` defaults to the newest tag repo-wide, so an operator-run build from an untagged or older tree silently republishes under the newest tag. The guard compares `git describe --exact-match HEAD` against `$(VERSION)` and exits non-zero on mismatch.

## v0.1.10

- fix: update `golang.org/x/crypto` to v0.56.0 — clears the vulnerability gate blocking this repo's CI
- fix: `Dockerfile` `ARG DOCKER_REGISTRY` default now points at `docker.prod.nuke.benjamin-borbe.de:443` instead of the decommissioned `docker.quant.benjamin-borbe.de:443`. Inert in CI (which passes `DOCKER_REGISTRY` explicitly) but a bare local `docker build` silently targeted a dead host

## v0.1.9

- chore: update github.com/bborbe/agent to v0.86.0, github.com/bborbe/cqrs to v0.6.10, github.com/bborbe/errors to v1.6.0, github.com/bborbe/kafka to v1.25.11, github.com/bborbe/sentry to v1.10.1, github.com/bborbe/service to v1.10.11, github.com/bborbe/time to v1.27.12, github.com/bborbe/vault-cli to v0.121.2, github.com/onsi/gomega to v1.43.0, google.golang.org/genai to v1.71.0

## v0.1.8

- chore: update github.com/bborbe/agent to v0.83.1, github.com/bborbe/cqrs to v0.6.8, github.com/bborbe/errors to v1.5.21, github.com/bborbe/kafka to v1.25.9, github.com/bborbe/sentry to v1.9.27, github.com/bborbe/service to v1.10.9, github.com/bborbe/time to v1.27.10, github.com/bborbe/vault-cli to v0.116.2, google.golang.org/genai to v1.70.0

## v0.1.7

- chore: update Go to 1.27.0

## v0.1.6

- chore: Bump errcheck to v1.20.0 and golangci-lint to v2.13.1 for Go 1.27 support

## v0.1.5

- update Go to 1.26.6 and update dependencies (GO-2026-5026, GO-2026-5972, GO-2026-6090, GO-2026-6218)

## v0.1.4

- fix(deps): bump google.golang.org/grpc to v1.82.1 (GHSA-hrxh-6v49-42gf)
- fix(deps): bump go.opentelemetry.io/otel to v1.44.0 (GO-2026-5158)

## v0.1.3

- Bump `golang.org/x/text` to v0.39.0 (CVE-2026-56852)

## v0.1.2

- Bump Go toolchain 1.26.4 -> 1.26.5 and Alpine 3.23 -> 3.24 in Dockerfile
- Update bborbe/* and google.golang.org/genai dependencies
- Ignore no-fix vuln advisory GO-2026-5932 in osv-scanner and trivy configs

## v0.1.1

- refactor: converge build to bborbe/kafka-topic-reader publish-only model — make buca publishes docker.io/bborbe/agent-gemini:$(VERSION); deploy machinery removed.

## v0.1.0

- Bump `github.com/bborbe/agent` to v0.72.0 and `github.com/bborbe/cqrs` to v0.6.0.
- Add optional `TopicPrefix` config (`TOPIC_PREFIX` env / `--topic-prefix`) for explicit Kafka
  topic prefixing, independent of the existing `Branch` field. `NewKafkaResultDeliverer` now
  takes `base.TopicPrefix` instead of `base.Branch`; `Branch` is kept for its other uses.
