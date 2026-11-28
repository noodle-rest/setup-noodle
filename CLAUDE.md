# CLAUDE.md

This file provides guidance to Claude Code when working with code in this repository.

## Purpose

`noodle-rest/setup-noodle` is a GitHub Action (published to the Marketplace as **Setup Noodle**) that installs an exact Noodle CLI release on a runner. It downloads the platform binary plus `SHA256SUMS` from the matching `noodle-rest/noodle` GitHub release, verifies the SHA-256, and appends a fresh `RUNNER_TEMP/setup-noodle-*` directory to `GITHUB_PATH`. The action runs on GitHub's built-in `node24` runtime, so there is no `package.json`, no dependencies, and no build step.

## Commands

- Unit tests (offline, Node 24): `node --test`
- Run one test by name: `node --test --test-name-pattern "<regex>"`
- Smoke test (needs Noodle CLI `v0.10.3` on PATH): `node scripts/smoke.mjs`

There is no linter or formatter configured.

## Architecture

- `action.yml` - action metadata; single required input `version`; `runs.main` points directly at `src/install.js` (no bundling/`dist/`).
- `src/install.js` - the whole installer (CommonJS). Exports `install(env, platform, arch)`; runs it only when `require.main === module`. Reads the input from `env.INPUT_VERSION` and needs `RUNNER_TEMP` and `GITHUB_PATH`. Uses only Node built-ins and global `fetch`.
- `test/install.test.js` - `node:test` suite that mocks `globalThis.fetch` and passes fake `platform`/`arch`, so all five platforms are tested on any host.
- `scripts/smoke.mjs` (ESM) - runs the real CLI: asserts `noodle --version` is exactly `0.10.3`, then copies `test/fixtures/api/health.yml` into a temp collection, writes `.environments/ci.env` pointing at a loopback HTTP server, and checks `noodle collection run --json` exits 0 on HTTP 200 and 1 on HTTP 201.
- `.github/workflows/ci.yml` - `unit` job (`node --test`) plus a `smoke` matrix (ubuntu/macos/windows) that installs via `uses: ./` and then runs the smoke script.

## Conventions and gotchas

- Do not use npm packages (including `@actions/core`): the action is shipped as raw source with no `node_modules`. Keep it dependency-free.
- Version input must match `^vMAJOR.MINOR.PATCH$` exactly (no leading zeros, prereleases, build metadata, whitespace, or `latest`). Validation and platform checks must happen **before** any fetch; tests assert zero fetch calls for rejected input.
- Supported platforms are exactly the `assets` map in `src/install.js` (linux x64/arm64, darwin x64/arm64, win32 x64). Adding one means updating the map, the test table, and the README runner table.
- `SHA256SUMS` parsing must find exactly one entry for the asset (accepts an optional `*` binary marker, CRLF, and uppercase hex). Duplicate or missing entries are errors.
- Each invocation installs into a new `mkdtemp` directory (the binary is written with `flags: 'wx'`); on any failure that directory is removed. Tests call `install` twice and expect two distinct PATH entries.
- The pinned CLI version `v0.10.3` appears in `ci.yml`, `scripts/smoke.mjs`, `README.md` and `RELEASING.md`; bump them together.
- Releases are manual (see `RELEASING.md`): tag `vX.Y.Z` on a commit where all CI jobs pass, publish via the Marketplace release flow, then move the major tag `v1` to the same commit.

## graphify

This project has a knowledge graph at graphify-out/ with god nodes, community structure, and cross-file relationships.

Rules:
- For codebase questions, first run `graphify query "<question>"` when graphify-out/graph.json exists. Use `graphify path "<A>" "<B>"` for relationships and `graphify explain "<concept>"` for focused concepts. These return a scoped subgraph, usually much smaller than GRAPH_REPORT.md or raw grep output.
- If graphify-out/wiki/index.md exists, use it for broad navigation instead of raw source browsing.
- Read graphify-out/GRAPH_REPORT.md only for broad architecture review or when query/path/explain do not surface enough context.
- After modifying code, run `graphify update .` to keep the graph current (AST-only, no API cost).
