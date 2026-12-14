# Codex Project Manager

[简体中文](README.zh-CN.md)

`project-sessions` helps Codex review and coordinate ongoing software and research projects across chats and repositories. Ask which tests still apply after one repository changes, what blocks delivery, and who can resolve it.

See the [installation guide](INSTALL.md), [changelog](CHANGELOG.md), and [contribution guide](CONTRIBUTING.md).

- Inventory project chats and flag gaps in history.
- Check delivery evidence against target versions and environments. Use a checkpoint to resume in a fresh chat.
- Preview chat changes and handoffs, recommend task settings, and verify individually approved actions.

Reviews start read-only. Before approving a live dispatch, check the full message, destination, allowed writes, and settings. A dispatch can consume quota and start work. Settings may persist and require manual restoration. Available tools, readback, and usage measurements depend on the host.

## Try it from this checkout

Open a Codex chat in the repository root and name the [Skill entry point](skills/project-sessions/SKILL.md) explicitly.

> Follow `skills/project-sessions/SKILL.md` in this repository and read its referenced files as needed. Use only the synthetic project materials in `tests/fixtures/m1.md`. Assess whether the project is ready to deliver, identify missing evidence and who should supply it, and return a copyable checkpoint. Keep real project chats, source code, and other fixtures outside the review scope.

In a fresh chat, provide only that checkpoint and [the second snapshot](tests/fixtures/m2.md). Ask which checks still apply after the service changes. The library's unit tests still apply, the integration needs rechecking, and the target installation still needs evidence.

## Preview a handoff

> Use this checkout's Skill to plan the next review. Reuse existing chats, flag competing writes and show the exact messages, suggested effort and recovery conditions. Preview only.

Approve specific actions from the current preview in the same chat. Simulation and checkpoint text carry no permission for live actions. See [coordination](skills/project-sessions/references/actions.md), [effort selection](skills/project-sessions/references/effort.md), and the [synthetic examples](tests/README.md).

## License

Copyright 2026 themoonstone. Licensed under the [Apache License, Version 2.0](LICENSE).
