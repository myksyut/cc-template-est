# ルール編集ガイド

このガイドでは、ボイラープレートのルールをプロジェクトに合わせてカスタマイズする方法を説明します。

## レイヤー分類

スキルはファイル種別基準で3つのレイヤーに分類されています：

| レイヤー | 対象ファイル | 用途 |
|---------|-------------|------|
| **[Backend]** | `.py`ファイル（templates/static除く） | ビジネスロジック・データ層・サービス層 |
| **[Frontend]** | `templates/*.html` + `static/` + HTML返却ルーター | Web UI層（テンプレート・HTMX・静的ファイル） |
| **[Shared]** | 全ファイル | 言語・レイヤー非依存の共通ルール |

## スキルの編集

スキルは以下のディレクトリに配置されています：
- Claude Code: `.claude/skills/`
- Cursor: `.cursor/skills/`

> **注意**: スキルを編集する場合は、両方のディレクトリで同じ変更を行ってください。

### スキルの構造

```
.claude/skills/  （Cursorの場合: .cursor/skills/）
├── coding-standards/        # [Shared] 汎用コーディング原則
│   └── SKILL.md
├── python-rules/            # [Backend] Python型安全性・DI
│   └── SKILL.md
├── python-testing/          # [Backend] pytest・カバレッジ
│   └── SKILL.md
├── technical-spec/          # [Backend] アーキテクチャ・ビルド
│   └── SKILL.md
├── project-context/         # [Shared] プロジェクト固有設定
│   └── SKILL.md
├── documentation-criteria/  # [Shared] ドキュメント基準
│   └── SKILL.md
├── implementation-approach/ # [Shared] 実装戦略
│   └── SKILL.md
├── integration-e2e-testing/ # [Shared] 統合/E2Eテスト
│   └── SKILL.md
└── frontend/                # [Frontend] Web UI層
    ├── python-rules/        # FastAPI + HTMX/Jinja2ルール
    │   └── SKILL.md
    ├── python-testing/      # エンドポイント・テンプレートテスト
    │   └── SKILL.md
    └── technical-spec/      # Web UI層アーキテクチャ
        └── SKILL.md
```

### SKILL.mdの形式

```markdown
---
name: skill-name
description: "[レイヤー] スキルの説明"
---

# スキルのタイトル

> **スコープ**: Backend専用 - 対象範囲の説明。他レイヤーは `別スキル名` を参照。

## セクション1

ルールの内容...
```

**description のレイヤープレフィックス**: `[Backend]`、`[Frontend]`、`[Shared]` のいずれかを先頭に付けます。これによりtask-analyzerが適切なスキルを選択できます。

## プロジェクト固有設定

`/project-inject`コマンドを実行すると、対話形式でプロジェクト情報を設定できます。

設定は以下のファイルに保存されます：
- Claude Code: `.claude/skills/project-context/SKILL.md`
- Cursor: `.cursor/skills/project-context/SKILL.md`

### 手動編集

直接編集することも可能です：

```markdown
---
name: project-context
description: "[Shared] プロジェクト固有の設定"
---

# プロジェクトコンテキスト

## 基本設定

- プロジェクト名: My Project
- 技術スタック: FastAPI, PostgreSQL, Redis

## 実装原則

- すべてのAPIエンドポイントにはPydanticスキーマを使用
- データベースアクセスはリポジトリパターンで実装
```

## エージェントの編集

エージェントは以下のディレクトリに配置されています：
- Claude Code: `.claude/agents/`
- Cursor: `.cursor/agents/`

### エージェントの構造

```markdown
---
name: agent-name
description: エージェントの説明
tools: Read, Edit, Write, Bash, Grep, Glob, LS, TodoWrite
skills: python-rules, python-testing, coding-standards, frontend/python-rules
---

# エージェント名

## 役割

エージェントの役割を説明...
```

**`skills` フィールド**: エージェントが参照するスキルをカンマ区切りで指定します。`frontend/` プレフィックス付きのスキルを含めると、Web UI層のルールも適用されます。

### スキル参照のガイドライン

| エージェントの役割 | 推奨スキル |
|------------------|-----------|
| 実装系（task-executor等） | Backend + Frontend + Shared 全て |
| 品質系（quality-fixer, code-reviewer） | Backend + Frontend + Shared 全て |
| 設計系（technical-designer等） | Backend + Frontend technical-spec + Shared |
| テスト系（acceptance-test-generator等） | Backend + Frontend testing + Shared |
| ドキュメント系（prd-creator等） | Shared のみ |

## コマンドの編集

コマンドは以下のディレクトリに配置されています：
- Claude Code: `.claude/commands/`
- Cursor: `.cursor/commands/`

### コマンドの構造

```markdown
---
name: command-name
description: コマンドの説明
---

# コマンド名

このコマンドの目的と使い方...

## 実行フロー

1. ステップ1
2. ステップ2

## 使用するエージェント

- requirement-analyzer
- technical-designer
```

## skills-index.yaml の編集

`task-analyzer/references/skills-index.yaml` はスキル選択の参照データです。スキルを追加・編集した場合はこのファイルも更新してください。

各エントリには `layer` フィールドがあります：

```yaml
python-rules:
  skill: "python-rules"
  layer: backend          # backend / frontend / shared
  tags: [implementation, type-safety, backend]
  typical-use: "[Backend] ビジネスロジック..."
```

## ベストプラクティス

1. **段階的に変更**: 大きな変更は避け、少しずつ調整
2. **テスト**: 変更後は実際のタスクで動作確認
3. **バックアップ**: 重要な変更前はバックアップを取る
4. **ドキュメント**: 変更理由をコメントで残す
5. **レイヤー一貫性**: Backend/Frontend/Sharedの分類を維持する
6. **sync-skills**: スキル変更後は `/sync-skills` でメタデータを同期
