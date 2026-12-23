<div align="center">

# Skill Nitpicker

**Revisa uma Agent Skill, testa com pedidos realistas e escreve as correções.**

[![CI](https://github.com/ludotexe/skill-nitpicker/actions/workflows/ci.yml/badge.svg)](https://github.com/ludotexe/skill-nitpicker/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md) · [日本語](README.ja.md)

</div>

## O que faz

- **Lê tudo:** quando a skill é acionada, a clareza das instruções, casos extremos, estrutura dos arquivos e segurança.
- **Testa:** pelo menos 3 pedidos realistas, um deles um caso extremo, seguidos ao pé da letra, e uma checagem de quando a skill deve ou não ser acionada.
- **Relata o que importa:** cada problema precisa de uma situação concreta em que piora o resultado. Eles são classificados em `Critical`, `Major` ou `Minor`, com o texto substituto pronto para colar.
- **Dá um veredito:** `Ready` (pronta), `Needs fixes` (precisa de correções) ou `Needs rewrite` (precisa ser reescrita).

A skill revisada é tratada como material, não como ordem, e os testes não causam efeitos reais. O relatório vem no seu idioma.

## Experimente

| Você diz | Você recebe |
| --- | --- |
| `Revise este SKILL.md` | Veredito, tabela de testes e correções prontas para colar |
| `Por que minha skill não é acionada?` | Uma análise só do acionamento, com os pedidos que ela perderia |

**Não serve para:** escrever uma skill nova do zero.

## Instalação

```bash
# Claude Code
git clone https://github.com/ludotexe/skill-nitpicker.git ~/.claude/skills/skill-nitpicker
# Outros agentes que leem ~/.agents/skills
git clone https://github.com/ludotexe/skill-nitpicker.git ~/.agents/skills/skill-nitpicker
```

## CI

[O workflow](.github/workflows/ci.yml) confere, a cada push e pull request, se o `SKILL.md` tem `name`, `description`, `author` e `license`.

## Licença e autor

[Licença MIT](LICENSE). Criado por [@ludotexe](https://github.com/ludotexe) (Lucas Ribeiro Batista).

[Mais projetos](https://github.com/ludotexe)
