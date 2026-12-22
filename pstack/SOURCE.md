# Source of the pstack skills

The pstack skills in this repository are copied from [cursor/plugins](https://github.com/cursor/plugins), folder `pstack/`, at commit [`6e5454d3122958dd6a90e7299668a37cf2440ec3`](https://github.com/cursor/plugins/tree/6e5454d3122958dd6a90e7299668a37cf2440ec3/pstack) (pstack version 0.15.51).

pstack is MIT licensed, Copyright (c) 2026 Lauren Tan. The licence is in [`LICENSE`](LICENSE) and in each copied skill folder.

## What is where

- `../skills/<name>/`: 58 of the 60 pstack skills, unchanged except for the links listed below.
- `README.md`, `docs/` and `agents/`: pstack's readme, guide, Claude Code adapter and subagent definitions. The skills link to them.

Two pstack skills are not copied, because this repository already has a different skill with the same name:

- `tdd`: this repository has `skills/tdd`. Get pstack's from [pstack/skills/tdd](https://github.com/cursor/plugins/tree/6e5454d3122958dd6a90e7299668a37cf2440ec3/pstack/skills/tdd).
- `teach`: this repository has `skills/productivity/teach`. Get pstack's from [pstack/skills/teach](https://github.com/cursor/plugins/tree/6e5454d3122958dd6a90e7299668a37cf2440ec3/pstack/skills/teach).

The `assets/`, `automations/` and `plugin.json` files are not copied either.

## Changed links

Only link targets changed, so that the links work in this layout:

- `../skills/poteto-help/SKILL.md`: links to `../../docs/` and `../../README.md` now point into `../../pstack/`.
- `README.md` and `docs/guide/*.md`: links to skills now point at `../skills/` and `../../../skills/`.
- Links to pstack's `tdd` and `teach` skills and to `automations/benny/` now point at GitHub at the commit above.
