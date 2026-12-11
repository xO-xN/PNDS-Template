# PNDS Blank

Read docs/implementation.md before project work. If manifest.json still uses pnds-blank-template, follow the README for initialization or first backup. Implement the current user request; when assigned docs/creator-handoff.md, follow its entry point for all current tasks.

Audio mode **internal**. When editing sound or audio routing, follow the mode-specific instructions in `docs/implementation.md`.

## Creative language

Read `docs/implementation.md` and existing design records. Use the creator's terms and project definitions first.

- **Digital-score project / 数字乐谱工程**: the whole project, including notation, performer interaction, work state and sound.
- **Score / 乐谱、谱面**: musical information that the work presents on its monitor, performer pages or audience view.
- **Projection / 投影**: the read-only view shared by Blank Host and Client projectors. The monitor holds conductor controls.
- **Instrument / 乐器**: performer interaction, control mappings and the sound mechanism together.
- **Performance controls / 演奏控制**: performer inputs and their effects on work state and sound; monitor may also have conductor controls.

## During authorized project work

- Preserve confirmed creative decisions, values and exclusions in `docs/implementation.md` or existing design records. Clarify missing choices that change the artwork; resolve routine implementation details independently. Documents do not assign additional tasks.
- Give changed parameters a meaning, default, range, unit and mapping where applicable. Inspect all consumers of shared parameters; preserve their confirmed behavior.
- Inspect identity, input and view wiring. Record needed inputs and actual random/semantic choices through shared live/replay hooks; maintain snapshots, restore and release. Version work data, preserve original recordings, define legacy defaults or bounded inference, and verify existing-record playback.
- Test monitor controls, a performer action via the App QR, and the audience view when used.
- Follow the saved manifest and project guide when wiring audio. Build required runtime assets when sources changed or the outputs are missing or invalid. Verify names, files and manifest references. Reuse valid artifacts for control-mapping changes. Report environment blockers and actual check results.
- Distinguish saved source, compiled artifacts, loaded runtime and verified effects. State any pending refresh, project restart, listening, visual or device verification; preserve the current performance until its creator requests a runtime change.
- Keep the performance introduction in README, work rules and parameters in design records, assigned unfinished tasks in the handoff, and checks and pending reviews in reports. Update these with behavior changes.

## PNDS platform contracts

On macOS, start with /Applications/PNDS.app/Contents/Resources/help/en/reference/README.md or the matching help/zh-CN/reference/README.md under the actual App installation. In Codespaces or another checkout without PNDS App, use the [reference manual](https://github.com/xO-xN/PNDS-App/blob/main/docs/en/reference/README.md).

## Offline code packages

On a Mac with PNDS App installed, inspect available performer identity, synchronization, visual and device resources with `/Applications/PNDS.app/Contents/MacOS/pnds packages list .` in the project (use the executable from the terminal handoff or actual App installation). Use `packages plan` to preview missing modules, libraries and managed dependencies. Use the digest to adopt resources explicitly requested by the creator or confirmed in the handoff. For newly proposed resources, review the group with the creator once. Read the adopted README, wire the score and verify the requested behavior. Run the same executable with `packages --help` for command syntax. On a machine without the App, use the project’s implementation guide and its installed modules for the browser preview. Run App-dependent checks on a Mac.

## Explicit external handoff

Only when explicitly assigned `docs/creator-handoff.md`, follow the rules for all its current tasks. Without a copied PNDS prompt, read `/Applications/PNDS.app/Contents/Resources/skills/pnds-handoff/SKILL.md` under the actual App installation. In Codespaces or another environment without PNDS App, use the [handoff instructions](https://github.com/xO-xN/PNDS-App/blob/main/src-tauri/resources/skills/pnds-handoff/SKILL.md).
