# Source of the pstack skills

The pstack skills in this repository are copied from [cursor/plugins](https://github.com/cursor/plugins), folder `pstack/`, at commit [`6e5454d3122958dd6a90e7299668a37cf2440ec3`](https://github.com/cursor/plugins/tree/6e5454d3122958dd6a90e7299668a37cf2440ec3/pstack) (pstack version 0.15.51).

pstack is MIT licensed, Copyright (c) 2026 Lauren Tan. The licence is in [`LICENSE`](LICENSE) and in each copied skill folder.

## What is where

- `../skills/<name>/`: 59 of the 60 pstack skills, unchanged except for the links listed below.
- `README.md`, `docs/` and `agents/`: pstack's readme, guide, Claude Code adapter and subagent definitions. The skills link to them.

pstack's `tdd` skill is not copied, because this repository already has a different skill named `tdd`. Get it from [pstack/skills/tdd](https://github.com/cursor/plugins/tree/6e5454d3122958dd6a90e7299668a37cf2440ec3/pstack/skills/tdd). The `assets/`, `automations/` and `plugin.json` files are not copied either.

## Changed links

Only link targets changed, so that the links work in this layout:

- `../skills/poteto-help/SKILL.md`: links to `../../docs/` and `../../README.md` now point into `../../pstack/`.
- `README.md` and `docs/guide/*.md`: links to skills now point at `../skills/` and `../../../skills/`.
- Links to pstack's `tdd` skill and to `automations/benny/` now point at GitHub at the commit above.
