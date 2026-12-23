<div align="center">

# Skill Nitpicker

**Reviews an Agent Skill, tests it with realistic requests and writes the fixes.**

[![CI](https://github.com/ludotexe/skill-nitpicker/actions/workflows/ci.yml/badge.svg)](https://github.com/ludotexe/skill-nitpicker/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md) · [日本語](README.ja.md)

</div>

## What it does

- **Reads everything:** when the skill triggers, how clear the instructions are, edge cases, file structure and safety.
- **Tests it:** at least 3 realistic requests, one of them an edge case, followed literally, plus a check of when the skill should and should not trigger.
- **Reports what matters:** every finding needs a concrete situation where it causes a worse result. Findings are ranked `Critical`, `Major` or `Minor`, with replacement text ready to paste.
- **Gives a verdict:** `Ready`, `Needs fixes` or `Needs rewrite`.

The reviewed skill is treated as material, not as orders, and the tests cause no real side effects. The report comes in your language.

## Try it

| You say | You get |
| --- | --- |
| `Review this SKILL.md` | Verdict, test table and fixes ready to paste |
| `Why isn't my skill triggering?` | An analysis of triggering only, with the requests it would miss |

**Not for:** writing a new skill from scratch.

## Install

```bash
# Claude Code
git clone https://github.com/ludotexe/skill-nitpicker.git ~/.claude/skills/skill-nitpicker
# Other agents that read ~/.agents/skills
git clone https://github.com/ludotexe/skill-nitpicker.git ~/.agents/skills/skill-nitpicker
```

## CI

[The workflow](.github/workflows/ci.yml) checks on every push and pull request that `SKILL.md` has `name`, `description`, `author` and `license`.

## License and author

[MIT License](LICENSE). Created by [@ludotexe](https://github.com/ludotexe) (Lucas Ribeiro Batista).

[More projects](https://github.com/ludotexe)
