<div align="center">

# Skill Nitpicker

**Agent Skill をレビューし、現実的な依頼でテストして、修正案まで書きます。**

[![CI](https://github.com/ludotexe/skill-nitpicker/actions/workflows/ci.yml/badge.svg)](https://github.com/ludotexe/skill-nitpicker/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md) · [日本語](README.ja.md)

</div>

## できること

- **すべてを読む:** スキルが起動する条件、指示の明確さ、例外的なケース、ファイル構成、安全性を確認します。
- **テストする:** 例外的なケースを含む 3 つ以上の現実的な依頼を、指示どおりに実行します。起動すべき場面と、すべきでない場面も確認します。
- **重要なことを報告する:** 指摘には、結果が悪くなる具体的な状況が必要です。`Critical`、`Major`、`Minor` に分類し、そのまま貼り付けられる修正文を添えます。
- **判定を出す:** `Ready`（使用可）、`Needs fixes`（要修正）、`Needs rewrite`（要書き直し）のいずれかです。

レビュー対象のスキルは、命令ではなく資料として扱います。テストが実際の環境に影響を与えることはありません。報告はあなたの言語で書かれます。

## 試してみる

| 依頼の例 | 得られるもの |
| --- | --- |
| `この SKILL.md をレビューして` | 判定、テスト結果の表、貼り付けられる修正案 |
| `スキルが起動しないのはなぜ？` | 起動条件だけの分析と、見逃しそうな依頼の例 |

**向いていないもの:** 新しいスキルをゼロから書くこと。

## インストール

```bash
# Claude Code
git clone https://github.com/ludotexe/skill-nitpicker.git ~/.claude/skills/skill-nitpicker
# ~/.agents/skills を読み込むほかのエージェント
git clone https://github.com/ludotexe/skill-nitpicker.git ~/.agents/skills/skill-nitpicker
```

## CI

[ワークフロー](.github/workflows/ci.yml)は、プッシュとプルリクエストのたびに、`SKILL.md` に `name`、`description`、`author`、`license` があることを確認します。

## ライセンスと作者

[MIT ライセンス](LICENSE)。作者: [@ludotexe](https://github.com/ludotexe) (Lucas Ribeiro Batista)。

[ほかのプロジェクト](https://github.com/ludotexe)
