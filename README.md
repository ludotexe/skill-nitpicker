<div align="center">

# Skill Nitpicker

**Evidence-based skill auditing through static analysis and simulated test runs.**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

</div>

---

## Overview

`skill-nitpicker` reviews an Agent Skill (`SKILL.md` and its bundled files) to uncover weak or ambiguous instructions, missing edge cases, triggering gaps, and structural issues — and proposes concrete, paste-ready rewrites.

### Key Capabilities

- **Static Analysis:** Audits triggering accuracy, instruction clarity, edge cases, file structure (`references/` vs `scripts/`), and safety boundaries.
- **Simulated Test Runs:** Runs at least 3 realistic prompts (including edge cases) literally against the skill instructions, plus an independent trigger check.
- **Severity-Ranked Report:** Filters findings to concrete failure scenarios (`Critical`, `Major`, `Minor`) and delivers a structured verdict (`Ready`, `Needs fixes`, or `Needs rewrite`).

## Quickstart

Copy the skill into your agent's skills directory:

```bash
mkdir -p ~/.agents/skills/skill-nitpicker
cp SKILL.md ~/.agents/skills/skill-nitpicker/SKILL.md
```

Trigger in chat by asking your agent to review, audit, debug, or improve any `SKILL.md` file.

## CI Validation

The GitHub Actions workflow in [`.github/workflows/ci.yml`](.github/workflows/ci.yml) validates on every `push` and `pull_request` that `SKILL.md` has valid YAML frontmatter with required metadata.

## License & Author

Released under the [MIT License](LICENSE).

Created by [@ludotexe](https://github.com/ludotexe).
