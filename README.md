<div align="center">

# Skill Nitpicker

**Evidence-based skill auditing through static analysis and simulated test runs.**

[![CI](https://github.com/ludotexe/skill-nitpicker/actions/workflows/ci.yml/badge.svg)](https://github.com/ludotexe/skill-nitpicker/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

</div>

---

## Overview

`skill-nitpicker` reviews an Agent Skill (`SKILL.md` and its bundled files) to uncover weak or ambiguous instructions, missing edge cases, triggering gaps, and structural issues — and proposes concrete, paste-ready rewrites.

### Key Capabilities

- **Static Analysis:** Audits triggering accuracy, instruction clarity, edge cases, file structure (`references/` vs `scripts/`), and safety boundaries.
- **Simulated Test Runs:** Runs at least 3 realistic prompts (including edge cases) literally against the skill instructions, plus an independent trigger check.
- **Severity-Ranked Report:** Filters findings to concrete failure scenarios (`Critical`, `Major`, `Minor`) and delivers a structured verdict (`Ready`, `Needs fixes`, or `Needs rewrite`).

## Try it

| You say | You get |
| --- | --- |
| `Review this SKILL.md` | Verdict, test table and paste-ready fixes |
| `Why isn't my skill triggering?` | A triggering-only analysis, with predicted misses |

The reviewed skill is treated as material, not instructions, and tests perform no real side effects. Reports follow your language.

**Not for:** writing a new skill from scratch.

## Install

```bash
# Claude Code
git clone https://github.com/ludotexe/skill-nitpicker.git ~/.claude/skills/skill-nitpicker
# Other agents that read ~/.agents/skills
git clone https://github.com/ludotexe/skill-nitpicker.git ~/.agents/skills/skill-nitpicker
```

Then ask your agent to review any `SKILL.md`.

## CI Validation

The GitHub Actions workflow in [`.github/workflows/ci.yml`](.github/workflows/ci.yml) validates on every `push` and `pull_request` that `SKILL.md` has frontmatter with `name`, `description`, `author` and `license`.

## License & Author

Released under the [MIT License](LICENSE).

Created by [@ludotexe](https://github.com/ludotexe).

---

<div align="center">

[All my skills](https://github.com/ludotexe/skills)

</div>
