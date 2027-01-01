# Forge Agents

**A tool writes a file. The connection drops before the agent sees the result. Should it run the tool again?**

The missing reply tells us the agent lost contact. It tells us very little about what happened to the file.

I built Forge Agents to coordinate work across an editor, a Mac and remote machines. A run can involve several workers, a human approval and an interruption between any two steps. The runtime keeps enough state to ask what has already happened before deciding what to do next.

[Explore the project](https://jimpopoola.tech/work#agents) · [See a production handoff](https://github.com/bdrazn/forge-bdleads) · [Follow a remote job](https://github.com/bdrazn/forge-remote)

## Follow an early run

[Watch the May 25, 2026 editor demonstration](https://www.youtube.com/watch?v=OmpmWuX9aqA) · [Explore the timeline](https://jimpopoola.tech/history) · [Short videos on TikTok](https://www.tiktok.com/@soundforge000)

In the recording, watch for the moments when the agent needs information from an earlier step. The design question I kept coming back to was what another worker would need to resume the same investigation.

## Three decisions the runtime has to make

| Question | What Forge records | Why it matters |
| --- | --- | --- |
| Did the action run? | Tools describe their effects through a shared protocol. A durable record survives the call. | A retry can check the prior outcome before repeating a side effect. |
| Who can change this workspace? | A run holds a temporary lease on its session, working copy and memory. | A scheduled run and a person working in the same thread need a way to coordinate. |
| Who authorized the action? | Sensitive requests wait for a decision. Approval, denial and timeout are distinct outcomes. | A worker that resumes later can distinguish a refusal from a request that expired. |

## What one worker hands to another

Imagine two workers investigating a failing build. One says the packaged extension is stale. The other needs enough evidence to check that claim before rebuilding anything.

1. The first worker attaches the relevant artifact to its finding.
2. A second worker inspects the artifact and can verify the classification.
3. The coordinator can change the plan, choose a specialist or reduce parallel work as the evidence changes.

That handoff is where I put regression tests. A run can look healthy in a dashboard while the worker making the next decision lacks the file that justified it. [The extension packaging case](https://github.com/bdrazn/forge-vsix) shows why the actual artifact matters.

## Where commands run

| Environment | Execution boundary |
| --- | --- |
| Mac terminal | One approval per command. A temporary copy runs in a macOS sandbox without network access, with a 60-second limit and bounded output. Eligible file changes return to Forge. |
| Forge Computer | An isolated Linux guest on Apple Silicon. The user enables it per repository and can retain snapshots. |
| Remote worker | A registered host requests jobs. Running commands outside the sandbox requires an explicit account choice. |

I also built a filter for GitHub sync. Local state, memory and identity files, databases, build output and signing material stay out of the snapshot. If the scan detects a credential or private key, it stops the whole push.

## Choosing how much autonomy to give a job

A conversational investigation benefits from workers that can revise a plan. A workflow with approvals benefits from explicit stages. Forge supports both, with scheduled automations, recovery after sleep and a VS Code dashboard for following progress. The scheduler allows two concurrent runs per account by default and queues the rest.

**Engineering notes** · The production runtime is private. I built it with TypeScript, Node.js, SQLite, Python, Rust, Go, GitHub Apps and macOS and Linux isolation tools.

[Forge Remote](https://github.com/bdrazn/forge-remote) · [Forge Web and iOS](https://github.com/bdrazn/forge-web-ios) · [Jimmy Popoola](https://github.com/bdrazn/bdrazn)
