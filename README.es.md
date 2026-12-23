<div align="center">

# Skill Nitpicker

**Revisa una Agent Skill, la prueba con peticiones realistas y escribe las correcciones.**

[![CI](https://github.com/ludotexe/skill-nitpicker/actions/workflows/ci.yml/badge.svg)](https://github.com/ludotexe/skill-nitpicker/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md) · [日本語](README.ja.md)

</div>

## Qué hace

- **Lo lee todo:** cuándo se activa la skill, la claridad de las instrucciones, los casos límite, la estructura de archivos y la seguridad.
- **La prueba:** al menos 3 peticiones realistas, una de ellas un caso límite, seguidas al pie de la letra, y una comprobación de cuándo debe activarse y cuándo no.
- **Informa de lo importante:** cada hallazgo necesita una situación concreta en la que empeora el resultado. Se clasifican en `Critical`, `Major` o `Minor`, con el texto de reemplazo listo para pegar.
- **Da un veredicto:** `Ready` (lista), `Needs fixes` (necesita correcciones) o `Needs rewrite` (hay que reescribirla).

La skill revisada se trata como material, no como órdenes, y las pruebas no causan efectos reales. El informe llega en tu idioma.

## Pruébalo

| Tú dices | Tú recibes |
| --- | --- |
| `Revisa este SKILL.md` | Veredicto, tabla de pruebas y correcciones listas para pegar |
| `¿Por qué no se activa mi skill?` | Un análisis solo de la activación, con las peticiones que se le escaparían |

**No sirve para:** escribir una skill nueva desde cero.

## Instalación

```bash
# Claude Code
git clone https://github.com/ludotexe/skill-nitpicker.git ~/.claude/skills/skill-nitpicker
# Otros agentes que leen ~/.agents/skills
git clone https://github.com/ludotexe/skill-nitpicker.git ~/.agents/skills/skill-nitpicker
```

## CI

[El workflow](.github/workflows/ci.yml) comprueba, en cada push y pull request, que `SKILL.md` tenga `name`, `description`, `author` y `license`.

## Licencia y autor

[Licencia MIT](LICENSE). Creado por [@ludotexe](https://github.com/ludotexe) (Lucas Ribeiro Batista).

[Más proyectos](https://github.com/ludotexe)
