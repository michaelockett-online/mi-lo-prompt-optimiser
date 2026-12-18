# Changelog

All notable changes to MI.LO Prompt Optimiser are listed here.

## 0.2.0 (18 December 2026)

### Changed

- Version raised to 0.2.0 in the Claude manifest (`plugins/mi-lo-prompt-optimiser/.claude-plugin/plugin.json`), the Claude marketplace and the Codex manifest (`plugins/mi-lo-prompt-optimiser/.codex-plugin/plugin.json`). The Claude plugin moved from the repository root into `plugins/mi-lo-prompt-optimiser`, so that folder is a self-contained plugin for both Claude and Codex. The root Claude manifest and icon were removed, the Claude marketplace now points to that folder, the folder's `LICENSE` became `LICENSE.md` and the Claude manifest icon points to `assets/mi-lo-icon.png`, the only icon in the folder.
- The Codex manifest long description adds one sentence naming the model adapters and the snippet library.
- Skill mi-lo-prompt-optimiser updated (operating specification version 2026-12-13, checked against Grok and Claude guidance on 13 December 2026):
  - new Precedence section and a version line;
  - default prompt shape of a goal, the constraints and a done-when line;
  - rules on plain wording with reasons, self-check lines by model, act or advise, placement and examples;
  - one return checklist ("Before returning") replacing the earlier check;
  - the operating specification moved from the plugin-level `references/` folder into the skill's own `references/` folder, so the link is one level deep.
- Operating specification updated from version 2026-09-23 to 2026-12-13:
  - new sections on precedence, emphasis and reasons, placement, act or advise and cache layout;
  - self-check lines made model-conditional;
  - evaluation packs now include repeat runs and a run log;
  - new Appendix A with dated Grok and Claude adapter settings;
  - new Appendix B snippet library: B1 progress updates, B2 status-report audit, B3 payments, account numbers and financial records and B4 act or advise;
  - the earlier closing quality checklist removed, because the skill's return checklist replaces it.

### Added

- New second skill mi-lo-reference, which points to the operating specification for prompts that target agents, tools, structured output, research, coding, multimodal work, production use or evaluations. It carries its own copy of the specification in its `references/` folder, so it works on its own.
