# Voice Orchestrator

A clean-room Codex skill for supervising several durable, user-visible tasks from one voice or chat conversation.

Say **“read the voice orchestrator”** or invoke **`$voice-orchestrator`**. The coordinator splits independent outcomes into bounded worker tasks, pins them, routes follow-ups back to the correct task, verifies current state before reporting it, and summarizes material progress without flooding the conversation.

## Why it works this way

Voice is the supervision interface, not a second execution system. The useful abstraction is one conversational control plane over inspectable, resumable Codex tasks:

- **Durable workers:** each substantial outcome gets a visible task that survives interruptions.
- **Bounded autonomy:** every worker receives an explicit outcome, scope, authority, acceptance criteria, and evidence requirement.
- **Event-driven reporting:** workers send compact `STATUS` and `HANDOFF` callbacks only at material boundaries.
- **Truth before fluency:** the coordinator refreshes task state before saying that work is pending, blocked, failed, or complete.
- **Steering without duplication:** follow-ups update the existing matching task with a versioned boundary.
- **Safe voice behavior:** voice mode never implies permission to capture the screen or inspect unrelated app context.

The skill uses Codex's native task coordination tools. It does not ship a custom speech-to-text service, text-to-speech daemon, or hidden agent runtime.

## Install

Install it as a user skill:

```bash
git clone https://github.com/Samin12/voice-orchestrator.git ~/.agents/skills/voice-orchestrator
```

Or clone it elsewhere and symlink the repository into a discovered skill directory:

```bash
git clone https://github.com/Samin12/voice-orchestrator.git ~/voice-orchestrator
mkdir -p ~/.agents/skills
ln -s ~/voice-orchestrator ~/.agents/skills/voice-orchestrator
```

Restart or refresh Codex's skill catalog after installation.

## Use

Try a request such as:

> Read the voice orchestrator. Create three tasks: research Yosemite campsites, compare current open-source AI models, and build a dark-mode pelican illustration. Keep me updated only when something material changes.

The coordinator will:

1. resolve its exact task ID;
2. create one pinned task per independent outcome;
3. send each task the contract in [`references/worker-contract.md`](references/worker-contract.md);
4. maintain a task ledger and version each redirection;
5. verify callbacks against the live task record; and
6. synthesize the results in the original conversation.

## Requirements

This skill targets Codex environments that expose native task coordination capabilities such as task creation, listing, reading, waiting, pinning, titling, and cross-task messaging. Creation is only performed when the user explicitly asks to create, delegate, or fan out work.

## Files

- [`SKILL.md`](SKILL.md) — orchestrator behavior and safety rules
- [`references/worker-contract.md`](references/worker-contract.md) — initial assignment, callback, redirection, and ledger schemas
- [`agents/openai.yaml`](agents/openai.yaml) — Codex skill metadata

## Provenance

This is a clean-room reconstruction inspired by [George Pickett's voice-orchestration demonstration](https://x.com/georgepickett/status/2088031186555900368). It incorporates additional safeguards for stale status, boundary-version races, queued task setup, overlapping write scopes, and implicit screen capture.

The skill is also mirrored in the public [`Samin12/skills`](https://github.com/Samin12/skills/tree/main/voice-orchestrator) catalog.
