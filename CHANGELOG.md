# Changelog

All notable user-facing changes to ContextVault are documented here. Internal review rounds, raw verification evidence, and development-stage labels are intentionally excluded.

The project will follow Semantic Versioning after its first release.

## [Unreleased]

### Security

- Raised the pinned `minimatch` override to 11.0.25+ (GHSA-p9q2-3w37-w9wr, moderate, development tooling only); `pnpm audit` reports no known vulnerabilities.
- Pinned patched transitive versions of `cross-spawn` (7.1.2; GHSA-ghv9-86vm-4v8m critical, GHSA-m6qr-m48x-3xhh and GHSA-w3gc-668g-rf8f high), `semver` (7.8.6; ReDoS) and `minimatch` (11.0.10+; cache-key bypass) through scoped pnpm overrides, fixing the failing weekly supply-chain audit.
- Upgraded `@modelcontextprotocol/sdk` to 1.32.2 and `zod` to 4.6.7, and pinned patched transitive versions (`proxy-addr`, `body-parser`, `hono`, `@hono/node-server`, `qs`, `fast-uri`, `ip-address`, `minimatch`, `source-map-js`) through pnpm overrides; `pnpm audit` now reports no known vulnerabilities (previously 33, including 1 critical and 8 high).
- Upgraded development tooling within current majors (`vite` 7.3.8, `vitest` 4.1.12, Stryker 10.1.1, ESLint 10.16.0, typescript-eslint 8.74.0, Prettier 3.10.1).
- Source files are opened with `O_NONBLOCK` in addition to `O_NOFOLLOW`, so a path swapped to a FIFO between validation and open cannot block the server.
- Startup arguments without a `rootId=` separator are rejected explicitly.
- The secret scanner now also detects GitHub fine-grained tokens, Anthropic, OpenAI, npm, Google and Stripe live keys, and DSA/encrypted/PGP private keys.

### Changed

- Upgraded `fast-check` to 5.0.1. Its `assert` is now asynchronous, so every property test awaits it; without the `await` a failing property would not fail its test.
- CI also runs on pushes to `develop`; Dependabot targets `develop` and now tracks GitHub Actions.
- The supply-chain audit also runs on pushes to `main` and `develop` that change the dependency manifests or lockfile.

- `inspect` now announces only the selector kinds a version 1 grant can actually honor (`chunk`, `json_node`, `line_range`), derived from the same policy that gates retrieval; previously announced selector kinds that v1 cannot prepare or honor (`exact_text`, `symbol`, `json_path`, `event_id`, `time_range`, `row_range`) are no longer advertised, and the JSON Schemas were aligned accordingly.
- `prepare` sweeps expired envelopes before enforcing the active-envelope cap, so a session holding only expired envelopes can prepare again without a purge.
- `verify` reports an unreadable source (deleted, unauthorized, over-limit, or lost to a read race) as a per-check `unavailable` / `source_unreadable` result instead of failing the whole tool call; envelope-local checks still evaluate.
- Documentation and schemas were rebuilt from the implementation: resource limits and deadlines, the error-code registry (two never-thrown codes were removed from the union), and all six tool contracts now match runtime behavior; requirements and acceptance-rubric items that depend on unimplemented v1+ design are explicitly marked `FUTURE DESIGN — NOT IMPLEMENTED`.

### Added

- A contract test keeps the documented error-code registry and the production `ContextVaultErrorCode` union from drifting apart.
- Focused scanner hardening tests for whitespace-padded empty JSON containers and post-separator whitespace, and use-case-level tests proving the retrieval grant barrier fails closed for non-object inputs without touching any port.
- Local `stdio` MCP server with six tools: inspect, prepare, retrieve, verify, stats, and purge.
- Startup-declared workspace roots with strict identifiers and canonical absolute paths.
- Fail-closed path authorization, linked-path denial, canonical containment, and bounded regular-file reads.
- Content-free inspection metadata, bounded structural envelopes, capability-scoped retrieval, integrity verification, exact session counters, and two-step derived-state purge.
- Conservative content classification that never returns or logs matched secret values.
- Process-scoped in-memory derived state with TTLs and hard resource ceilings.
- Strict JSON Schema contracts, stable `CV_*` error envelopes, and correlation identifiers.
- English and Arabic documentation for installation, MCP integration, security boundaries, tool usage, and troubleshooting.
- A ContextVault agent Skill with bounded retrieval and verification guidance.
- Static engineering diagrams and animated runtime wiring in English and Arabic.
- Reproducible TypeScript build, coverage gates, mutation testing, secret scanning, dependency auditing, SBOM generation, and pinned CI actions.

### Security

- Capability tokens contain 256 bits of cryptographic randomness; only SHA-256 digests are retained.
- Capability comparisons use constant-time digest comparison.
- Unexpected failures collapse to content-free internal errors.
- Source reads validate identity and stability before, during, and after bounded reading.

### Limitations

- Install from source only; no package or hosted service is published.
- The runtime is not approved for production or sensitive data.
- Current CI results are available in this repository's
  [Actions tab](https://github.com/D0shi-Eng/Context_Vault/actions).
  Hosted CI success does not imply production readiness or an independent
  security audit.
