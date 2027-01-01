# Forge Agents — runners, swarms and remote workers

The part of Forge that actually does things: agents with tools, a swarm that shares evidence, and workers that run on the machines you own.

> Most Forge source is private. This page covers the architecture's public outline and the outcomes it reached.

## The agent runtime

- **Several agent shapes** — a chat agent, a hybrid agent, and finite-state-machine variants for work that needs stages instead of vibes.
- **One tool protocol** — tools are described once and executed through a single protocol with typed effects and a durable effect store, so a retried call is not a repeated side effect.
- **Approvals as a pipeline** — risky tools pause in an approval queue rather than relying on a prompt that says "be careful". Denials and timeouts are recorded like any other outcome.
- **Leases** — each run holds a lease on its session, working copy and memory, so automations, retries and a human in the same thread cannot trample each other.

## The swarm

Workers share evidence instead of just messages:

- a worker can submit a classification or a finding with its supporting evidence, and another can check the artifact and verify it;
- the orchestrator chooses depth and concurrency per task, selects specialists at swarm creation, and can revise a plan mid-run;
- sleep/recovery paths exist for long runs, and a VS Code dashboard shows live state;
- regression coverage sits on the handoffs (see the `swarm` notes in the private repo).

## Forge Agent for Mac

The desktop agent client: GitHub-backed working files, model picker across providers, automations on a schedule, conversation-scoped secrets (values encrypted in the vault, only names listed), and two ways to run commands:

- **Mac terminal — ask every time.** One command per approval; runs in a minimal zsh, 60 s timeout, in a temporary copy of the working files, inside a macOS sandbox with no network access; output is bounded and eligible changed files return to Forge.
- **Forge Computer.** An isolated Linux guest on Apple Silicon, opted in per repository, with its own snapshots on disk.

GitHub sync is filtered by a published privacy map: dotfiles, Forge state directories, memory and identity files, databases, build outputs and signing material never leave the machine. A change is scanned for credential formats and private keys; a detected secret stops the entire push, not just the file.

## Forge Agent Remote

The worker form of the same agent: `node server/build-agent-source-worker.mjs` produces one standalone module, deployed under a user service on a VPS, a Mac Studio or a home server.

- Valid host IDs are a fixed set (`vps`, `macstudio`, `forgehome`).
- Each host gets its own 32-byte random token (64 hex chars, mode 0600); only its SHA-256 digest is stored server-side.
- The automation scheduler defaults to **two simultaneous runs per account**; the rest queue.
- Host commands run outside the sandbox only after explicit, per-account opt-in — and the UI says so plainly instead of burying it.

## What it proves

- A personal AI system can run agents across three machines with least-privilege tokens and no inbound network exposure.
- Approvals, leases and a single tool protocol are what make unattended runs survivable — the model is the easy part.
- A privacy map is a feature: you can state exactly which paths never sync, and the system can enforce it at the snapshot and the Git layer.

## Stack

TypeScript / Node · SQLite · Python · Rust · Go sidecars · macOS sandbox · Linux guest · GitHub Apps

## Status

In daily use. Agent internals, prompts and the approval policies are private.
