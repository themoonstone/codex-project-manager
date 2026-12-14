# Install project-sessions in one project

[简体中文](INSTALL.zh-CN.md)

Project discovery and chat tools vary by Codex host and session. With limited tools, use supplied materials for read-only reviews and handoff drafts.

## Try with an explicit path

In a new chat, explicitly reference `skills/project-sessions/SKILL.md` and its references. Start with the [first read-only fixture](tests/fixtures/m1.md).

## Install and verify

1. In the target project, confirm that `.agents/skills/project-sessions` is absent. If it exists, identify its owner and version before upgrading.
2. Copy the complete `skills/project-sessions` directory to that path. Verify `SKILL.md` and every file in `references/` against the chosen revision. Leave personal installations in place.
3. In a new chat, request a read-only review without specifying a path. Check the source shown by the host or the actual paths it read. If the project copy cannot be confirmed, use its explicit path.

Same-name selection and refresh behavior may vary across hosts and sessions.

## Upgrade, roll back, or uninstall

- **Upgrade.** Keep a full backup outside Skill discovery paths. Check the incoming copy, replace the project directory as a whole, and verify the version and source in a new chat.
- **Roll back.** If verification fails, restore the full backup and repeat the source and read-only checks.
- **Uninstall.** Confirm ownership and remove only that project copy. Check its path in a new chat. A same-name personal copy may still appear.

If installing from a ZIP, extract it first and use its `skills/project-sessions` directory.
