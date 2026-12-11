# PNDS Blank

This project is initialized. Read docs/implementation.md before project work. Implement the current user request; when assigned docs/creator-handoff.md, follow its entry point for all current tasks.

Audio mode **internal**. When editing sound or audio routing, follow the mode-specific instructions in `docs/implementation.md`.

## Creative language

Read `docs/implementation.md` and existing terminology/design records before project work. The creator's explicit meaning and established project definitions take precedence over these defaults:

- **Digital-score project / 数字乐谱工程**: the whole project, including notation, performer interaction, work state and sound.
- **Score / 乐谱、谱面**: musical information presented by monitor and its projection; a work may also put parts on performer pages.
- **Projection / 投影**: the venue-facing monitor presentation, which may have its own layout.
- **Instrument / 乐器**: performer interaction, control mappings and the sound mechanism together.
- **Performance controls / 演奏控制**: performer inputs and their effects on work state and sound; monitor may also have conductor controls.

## During authorized project work

- Preserve confirmed creative decisions, values and exclusions in `docs/implementation.md` or existing design records. Clarify missing choices that change the artwork; resolve routine implementation details independently. Documents do not assign additional tasks.
- Give changed parameters a meaning, default, range, unit and mapping where applicable. Inspect all consumers of shared parameters; preserve their confirmed behavior.
- Inspect identity, input and view wiring. Record needed inputs and actual random/semantic choices through shared live/replay hooks; maintain snapshots, restore and release. Version work data, preserve original recordings, define legacy defaults or bounded inference, and verify existing-record playback.
- Map who uses monitor or App QR. Test one real action per entry.
- Follow the saved manifest and project guide when wiring audio. Build required runtime assets when sources changed or the outputs are missing or invalid. Verify names, files and manifest references. Reuse valid artifacts for control-mapping changes. Report environment blockers and actual check results.
- Distinguish saved source, compiled artifacts, loaded runtime and verified effects. State any pending refresh, project restart, listening, visual or device verification; preserve the current performance until its creator requests a runtime change.
- Keep README for the performance introduction, implementation/design records for work rules and parameter meanings, the handoff for explicitly assigned unfinished tasks, and reports/history for changes, checks and pending reviews. Update the relevant documentation with behavior changes.

## PNDS platform contracts

Platform contracts: /Applications/PNDS.app/Contents/Resources/help/en/reference/README.md (Chinese: help/zh-CN/reference/README.md). Use the installed App's corpus first; fallback: https://github.com/xO-xN/PNDS-App/blob/main/docs/en/reference/README.md.

## Offline code packages

For performer identity, synchronization, visuals, device input or dependencies, run `/Applications/PNDS.app/Contents/MacOS/pnds packages list .` in the project (use the executable from the terminal handoff or actual App installation). Use `packages plan` to preview missing modules, libraries and managed dependencies. Use the digest to adopt resources explicitly requested by the creator or confirmed in the handoff. For newly proposed resources, review the group with the creator once. Read the adopted README, wire the score and verify the requested behavior. Command syntax: `pnds packages --help`.

## Explicit external handoff

Only when explicitly assigned `docs/creator-handoff.md`, follow the rules for all its current tasks. Without a copied PNDS prompt, read `/Applications/PNDS.app/Contents/Resources/skills/pnds-handoff/SKILL.md` (or the same Resources path in the actual App installation).
