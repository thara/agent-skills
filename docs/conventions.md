# Skill の規約

skill は [Agent Skills の仕様](https://agentskills.io/specification) に従い、特定の Agent Harness に依存しない形で書く。

## 配置

```
skills/<name>/
├── SKILL.md        # 必須
├── scripts/        # 任意: 実行するコード
├── references/     # 任意: 必要時に読む資料
└── assets/         # 任意: テンプレートやデータ
```

## SKILL.md の frontmatter

- `name`（必須）: 1-64 文字の小文字英数字とハイフン。ディレクトリ名と一致させる（一致しないと読み込まないツールがある）
- `description`（必須）: 1-1024 文字。何をするか、いつ使うかを書く
- 任意: `license`, `compatibility`, `metadata`, `allowed-tools`

Harness 固有のフィールド（例: Claude Code の `disable-model-invocation`）は仕様外であり、他のツールでは無視される。振る舞いに必要な場合に限って使う。

## 各ツールが読む場所（global）

| ツール      | 場所                                           |
| ----------- | ---------------------------------------------- |
| Codex       | `~/.agents/skills`                             |
| opencode    | `~/.agents/skills`（`~/.claude/skills` も読む） |
| Claude Code | `~/.claude/skills` のみ                        |

`skills` CLI が `~/.agents/skills` に配置し、Claude Code 向けには `~/.claude/skills` からリンクを張る。`~/.claude/skills/synced/` は claude.ai 同期用で Claude が管理するため触れない。
