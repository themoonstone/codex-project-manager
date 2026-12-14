# Codex Project Manager

[简体中文](README.zh-CN.md) · [Install and upgrade](INSTALL.md) · [Download the Skill](https://github.com/themoonstone/codex-project-manager/releases/download/v0.1.0-rc.1/project-sessions-v0.1.0-rc.1-apache.zip)

One Codex chat is writing code, another is running tests, and a third is investigating a bug. Where does the project stand? Install `project-sessions`, open a new chat in your project, and ask:

> Which chats are working on this project? What is each one doing, and what needs my attention?

The Skill helps you check progress and plan the next round of work. **You can start with your existing chats. No numbering or task board required.**

[Six-panel order export walkthrough](docs/order-export-case.md) · Simulated example with Chinese illustrations and an English summary.

<a href="docs/order-export-case.md"><img src="docs/images/order-export/01-export-gap.png" width="144" alt="Simulated report: 98 of 100 orders exported (Chinese illustration)"></a>

## Try it in your project

### 1. Install the Skill

1. [Download the pre-release ZIP](https://github.com/themoonstone/codex-project-manager/releases/download/v0.1.0-rc.1/project-sessions-v0.1.0-rc.1-apache.zip), extract it, and open the `skills` folder.
2. In the root of the project you want to manage, create `.agents/skills/` if it doesn't exist.
3. Copy the **entire `project-sessions` folder** into that directory. If a copy already exists, follow the [upgrade instructions](INSTALL.md) to preserve local changes.

Check the result:

```text
your-project/
└── .agents/
    └── skills/
        └── project-sessions/
            ├── SKILL.md
            └── references/
```

### 2. Open that project in Codex and start a new chat

Keep your current model and reasoning effort. Try the question at the top. Look for a chat count, a summary of responsibilities, and any gaps in what Codex could verify. A title can suggest who owns a task but cannot establish that it's complete.

If the Skill doesn't trigger automatically, or you have another copy with the same name, point Codex to the project copy:

> Read `.agents/skills/project-sessions/SKILL.md` and follow its instructions to list the chats in this project. Keep everything read-only.

If your environment can't list chats, paste a few progress summaries and ask for a review limited to those notes.

## What else can I ask?

**Check whether the project is ready to ship**

> Which tasks have passing test results, and which have only been reported as done? What's the most important blocker?

**Decide where more reasoning would help**

> Show the current model and reasoning effort for each chat. Where would you increase effort, and when should I switch back? Recommend changes only.

**Plan the next round of work**

> Based on current progress, suggest who should do what next. Show me each recipient and the exact message. Don't send anything yet.

Check the recipients, messages, allowed changes, and settings. Approve specific items from the current preview in the same chat, for example, “Approve only A01.” Sending a task can start work and consume quota. Some settings may need to be restored manually.

**Continue in a fresh chat**

> Write a handoff I can paste into a new chat. Include the goal, verified results, open questions, and next steps.

## Don't have a project with multiple chats yet?

Open Codex at the root of this repository and try the [sample project](tests/README.md). The examples are in the source repository, outside the small installation ZIP.

> Follow `skills/project-sessions/SKILL.md` and use only `tests/fixtures/m1.md`. Can the project ship? What's missing, and who should follow up? Skip real chats and finish with a handoff I can copy.

To try a version change, paste that handoff into a new chat and ask which tests need to run again after reviewing the [second snapshot](tests/fixtures/m2.md).

[Changelog](CHANGELOG.md) · [Contributing](CONTRIBUTING.md) · [Handoff rules](skills/project-sessions/references/actions.md) · [Reasoning effort](skills/project-sessions/references/effort.md)

## License

Copyright 2026 themoonstone. Licensed under the [Apache License, Version 2.0](LICENSE).
