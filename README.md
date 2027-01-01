# opencode-sleep-inhibitor

[![npm version](https://img.shields.io/npm/v/opencode-sleep-inhibitor.svg)](https://www.npmjs.com/package/opencode-sleep-inhibitor)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./LICENSE)

OpenCode plugin that prevents system and screen sleep while any OpenCode session is doing work.

The plugin keeps the machine awake for all non-idle session states, including active generation, tool execution, and retry backoff. Sleep is allowed again only when every tracked session is idle.

## Compatibility

This package works with both OpenCode 1 and OpenCode 2. A single module entrypoint exposes both plugin APIs through one default export:

- **OpenCode 1** loads the `server` function from the default export. It reacts to the V1 session events (`session.status`, `session.idle`, `session.deleted`).
- **OpenCode 2** loads the `{ id, setup }` fields from the default export. It reacts to the V2 event stream (`session.execution.*` lifecycle events, fine-grained activity events, and `experimental.job.updated` background job events, with a grace period as a safety net).

A named `server` export is also kept for OpenCode 1 npm-package-style loading.

## Problem this solves

Background jobs can outlive the agent turn that started them. For example, an
OpenCode 2 shell job may still be running after the session emits
`session.execution.succeeded`. If the inhibitor only follows session execution
lifecycle events, it stops too early and the machine can sleep while useful
work is still running.

This plugin keeps the inhibitor active while either a session **or** a
background job is active. It listens to `experimental.job.updated` and treats
any job with status `running` as active work until that job completes, fails,
is cancelled, or its owning session is deleted.

## Architecture

- `src/index.ts` — single default export satisfying both plugin APIs:
  `server` for OpenCode 1 and `{ id, setup }` for OpenCode 2.
- `src/v1.ts` — translates OpenCode 1 session events into active/idle calls.
- `src/v2.ts` — translates the OpenCode 2 event stream into tracker state and
  owns the OpenCode 2 plugin setup.
- `src/inhibitor.ts` — event-shape-agnostic `SleepInhibitor` core. It tracks a
  set of active keys and starts/stops the platform backend when that set
  transitions between empty and non-empty. Background jobs use synthetic
  `job:<jobID>` keys alongside session IDs, so both kinds of work hold the same
  inhibitor.
- `src/platform.ts` — selects the platform backend (`systemd-inhibit` on
  Linux/systemd, `caffeinate` on macOS).
- `src/logger.ts` — structured logging adapters.

## Event flow

### OpenCode 1

- `session.status` with a non-idle status → session active.
- `session.idle` or `session.deleted` → session inactive.

### OpenCode 2 sessions

- `session.execution.started` → mark the session executing, record its
  heartbeat time, and activate it.
- Fine-grained activity events (`session.step.started`,
  `session.reasoning.started`, `session.text.started`, `session.tool.called`,
  `session.retry.scheduled`, `session.compaction.started`) → refresh the
  heartbeat and activate the session.
- `session.execution.succeeded`, `session.execution.failed`,
  `session.execution.interrupted`, or `session.deleted` → release the session
  and clear its executing/heartbeat state.
- A periodic sweep releases heartbeat-only sessions after a 30 second grace
  period when no active execution lifecycle remains. Sessions with an open
  execution stay active regardless of quiet periods.

### OpenCode 2 background jobs

- `experimental.job.updated` with `data.info.status === "running"` → record the
  job's owning session and activate synthetic key `job:<id>`.
- Any other status (`completed`, `error`, `cancelled`) → release `job:<id>`.
- `session.deleted` also releases every running job owned by that session.
- Running jobs are not expired by the heartbeat grace-period sweep; they stay
  active until a terminal job update or owning-session deletion.

### Inhibitor lifecycle

`SleepInhibitor` reconciles after every active/inactive update: it starts one
backend process when the active set becomes non-empty and stops it when the set
becomes empty. Process exit/signal handlers stop the backend on shutdown.

## Platforms

- Linux with systemd: uses `systemd-inhibit`
- macOS: uses `caffeinate`

## Install

Add the package to your OpenCode config (`plugins` in OpenCode 2, `plugin` in OpenCode 1):

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "plugins": ["opencode-sleep-inhibitor"],
}
```

## Remote-server setups

The plugin runs inside the OpenCode server and inhibits sleep on the machine
hosting that server. If you connect the TUI or Desktop app to a remote
OpenCode server and need sleep inhibition on the client host instead, please
open an issue with your setup details so we can gauge demand for that mode.

## Behavior

- Starts one inhibitor process when the first session becomes active
- Keeps that process alive while any session remains active
- Stops the inhibitor process when all sessions return to idle
- OpenCode 1: treats every session `status.type !== "idle"` as active
- OpenCode 2: treats a session as active from `session.execution.started` until `session.execution.succeeded|failed|interrupted` (or `session.deleted`), or while fine-grained activity events keep arriving. Sessions observed only via activity heartbeats (e.g. after a plugin reload mid-execution) are released after a 30 s grace period; sessions with an open execution lifecycle stay active regardless of quiet periods
- OpenCode 2 background jobs: stays active while any `experimental.job.updated` job reports status `running` (shell, subagent, image, video, and code-mode jobs), and releases it when the job ends, fails, is cancelled, or its owning session is deleted

## Backends

### Linux

Runs:

```sh
systemd-inhibit --what=sleep:idle --who=OpenCode --why="OpenCode is active" sleep infinity
```

### macOS

Runs:

```sh
caffeinate -dis
```

## Cleanup

The plugin automatically stops the inhibition process when:

- All sessions return to idle
- OpenCode exits (SIGINT, SIGTERM, SIGHUP, or process exit)

This ensures the system does not stay inhibited if OpenCode crashes or is terminated unexpectedly.

## Local development

```sh
bun install
bun run check
bun run build
bun test test/inhibitor.test.ts
```

Then point OpenCode at the built package or publish it to npm.
