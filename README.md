# AI コーディングプロジェクト ボイラープレート（Python版）

[![Python](https://img.shields.io/badge/Python-3.12%2B-blue?logo=python)](https://www.python.org/)
[![uv](https://img.shields.io/badge/uv-package%20manager-green)](https://github.com/astral-sh/uv)
[![Claude Code](https://img.shields.io/badge/Claude%20Code-Optimized-purple)](https://claude.ai/code)
[![Cursor](https://img.shields.io/badge/Cursor-Compatible-blue?logo=cursor)](https://www.cursor.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

**このボイラープレートは以下のような開発者のためのツールです**
- AIを活用して**プロダクション品質のPythonプロジェクト**を開発したい
- 長時間のAIコーディングで起きる**コンテキスト枯渇**を回避したい
- **専門AIエージェント**で開発のワークフローを標準化したい

## 目次
1. [クイックスタート](#クイックスタート)
2. [なぜサブエージェント？](#なぜサブエージェント)
3. [技術スタック](#技術スタック)
4. [スキルシステム](#スキルシステム)
5. [スラッシュコマンド](#スラッシュコマンド)
6. [開発ワークフロー](#開発ワークフロー)
7. [プロジェクト構成](#プロジェクト構成)
8. [開発コマンド](#開発コマンド)

## クイックスタート

```bash
# 1. テンプレートからリポジトリを作成
gh repo create my-project --template emuni-kyoto/ai-coding-project-boilerplate-python --clone
cd my-project

# 2. 依存関係インストール
uv sync --dev

# 3. pre-commitフックをセットアップ
uv run pre-commit install

# 4. AIエディタを起動して設定
claude                         # Claude Codeの場合
/project-inject                # プロジェクトコンテキストを設定
/implement <あなたの作りたい機能> # 開発開始！
# Cursorの場合: プロジェクトを開くだけでAGENTS.mdと.cursor/が自動読み込みされます
```

既存プロジェクトへの導入は[クイックスタートガイド](docs/guides/quickstart.md)を参照してください。

## なぜサブエージェント？

**従来のAIコーディングの問題**
- 長時間のセッションでコンテキストを失う
- 時間とともにコード品質が低下
- 大規模タスクで頻繁なセッション再起動が必要

**サブエージェントによる解決**
- 専門的な単一の役割に分割（設計、実装、レビュー）
- コンテキストを常に新鮮に保ち、品質を一定に維持
- 品質低下なしで規模感のあるタスクを処理

各サブエージェントは1つのタスクに集中します。その結果、コンテキストは枯渇せず、品質も維持されます。

[サブエージェントについて詳しく（Anthropic docs）](https://docs.anthropic.com/en/docs/claude-code/sub-agents)

## 技術スタック

| カテゴリ | ツール | 備考 |
|---------|--------|------|
| 言語 | Python 3.12+ | |
| パッケージマネージャー | uv | Astral製、高速 |
| Webフレームワーク | FastAPI + HTMX + Jinja2 | SSR + 部分更新 |
| Lint + Format | ruff | Rust製、高速 |
| 型チェック | ty + mypy | ty メイン、mypy フォールバック |
| テスト | pytest | httpx, pytest-asyncio, hypothesis |

### ty + mypy 併用方針

ty は Astral（ruff / uv の開発元）が開発する新しい型チェッカー。

| Phase | ty | mypy | 状態 |
|-------|-----|------|------|
| **Phase 1（現在）** | 必須 | 必須 | 両方のエラーを修正 |
| Phase 2 | 必須 | 警告のみ | ty conformance 向上後 |
| Phase 3 | 必須 | 廃止 | ty 一本化 |

## スキルシステム

自律的（Agentic）な実装ワークフローで用いられている原理原則を、日常のタスクにおいても必要に応じて参照できるようスキルとして提供しています。

### スキル一覧

**[Shared] 共通スキル**（Backend/Frontend共通）

| スキル | 目的 |
|--------|------|
| `coding-standards` | 汎用コーディング原則、アンチパターン、デバッグ |
| `documentation-criteria` | PRD、ADR、Design Doc基準 |
| `implementation-approach` | 戦略パターン、タスク分解 |
| `integration-e2e-testing` | 統合/E2Eテスト設計、ROIベース選択 |
| `project-context` | プロジェクト固有の設定（カスタマイズ可能） |

**[Backend] バックエンドスキル**（ビジネスロジック・データ層）

| スキル | 目的 |
|--------|------|
| `python-rules` | Python型安全性、非同期パターン、DI |
| `python-testing` | pytest、TDD、カバレッジ要件 |
| `technical-spec` | アーキテクチャ、環境設定、ビルドコマンド |

**[Frontend] フロントエンドスキル**（テンプレート・Web UI層）

| スキル | 目的 |
|--------|------|
| `frontend/python-rules` | FastAPI + HTMX/Jinja2ルーター・テンプレート設計 |
| `frontend/python-testing` | エンドポイントテスト、テンプレートテスト |
| `frontend/technical-spec` | Web UI層アーキテクチャ、データフロー |

[スキルの仕組みについて（Claude Code docs）](https://code.claude.com/docs/ja/skills)

## スラッシュコマンド

Claude Code / Cursorで利用できる主要なコマンド：

| コマンド | 目的 | 使用場面 |
|---------|------|----------|
| `/implement` | 要件から実装までの一貫した開発 | 新機能開発（Backend/Frontend両対応） |
| `/task` | ルールに基づいた単一タスクの実行 | バグ修正、小規模な変更 |
| `/design` | 設計書の作成 | アーキテクチャの計画時 |
| `/plan` | 設計書から作業計画書を作成 | 設計承認後 |
| `/build` | 既存の計画から実行 | 作業の再開時 |
| `/review` | コードの準拠性確認 | 実装完了後 |
| `/diagnose` | 根本原因分析ワークフロー | デバッグ、トラブルシューティング |
| `/reverse-engineer` | コードからPRD/Design Docを生成 | 既存システムのドキュメント化 |

[コマンドの詳細はこちら →](docs/guides/use-cases.md)

## 開発ワークフロー

```mermaid
graph LR
    A[要件] --> B[規模判定]
    B -->|小規模| C[直接実装]
    B -->|中規模| D[設計 → 実装]
    B -->|大規模| E[PRD → 設計 → 実装]

    C --> F[品質チェック → コミット]
    D --> F
    E --> F
```

### 動作の仕組み

1. **要件分析**: `/implement`コマンドがタスクの規模を判断します
2. **ドキュメント生成**: 必要に応じてドキュメント（PRD、Design Doc、Work Plan）を作成します
3. **タスク実行**: 専門のエージェントが各フェーズを担当します
4. **品質保証**: テスト、型チェック（ty + mypy）、必要に応じた修正を行います
5. **コミット**: タスクごとに整理されたコミットを作成します

## プロジェクト構成

```
ai-coding-project-boilerplate/
├── .claude/               # Claude Code用設定
│   ├── agents/           # 専門サブエージェント定義
│   ├── commands/         # スラッシュコマンド定義
│   └── skills/           # 自動コンテキスト読み込み用スキル
├── .cursor/               # Cursor用設定（.claudeと同等の内容）
│   ├── agents/           # 専門サブエージェント定義
│   ├── commands/         # スラッシュコマンド定義
│   └── skills/           # 自動コンテキスト読み込み用スキル
├── docs/
│   ├── guides/           # ユーザードキュメント
│   ├── adr/              # アーキテクチャ決定
│   ├── design/           # 設計ドキュメント
│   └── prd/              # 製品要件
├── src/                  # ソースコード
├── tests/                # テストコード
├── pyproject.toml        # プロジェクト設定
├── AGENTS.md             # Cursor用AI設定
└── CLAUDE.md             # Claude Code用AI設定
```

## 開発コマンド

| コマンド | 説明 |
|---------|------|
| `uv run python src/main.py` | アプリケーション実行 |
| `uv run pytest` | テスト実行 |
| `uv run pytest --cov=src` | カバレッジ測定 |
| `uv run ruff check src` | リントチェック |
| `uv run ruff format src` | フォーマット |
| `uv run ty check src` | 型チェック（ty） |
| `uv run mypy src` | 型チェック（mypy） |
| `uv run pre-commit run --all-files` | 全ファイルにpre-commitを実行 |

## サブエージェント一覧

| エージェント | 担当領域 | 使用されるタイミング |
|------------|---------|------------------|
| **requirement-analyzer** | タスク規模の判定 | `/implement`コマンド実行時 |
| **technical-designer** | 設計ドキュメントの作成 | 中規模・大規模機能の開発時 |
| **document-reviewer** | ドキュメント品質チェック | ドキュメント作成後 |
| **design-sync** | Design Doc間の整合性検証 | Design Doc作成後 |
| **acceptance-test-generator** | ACからテストスケルトン生成 | 設計承認後 |
| **work-planner** | タスクの分解と計画 | 設計完了後 |
| **task-executor** | 実装作業 | 開発フェーズ |
| **quality-fixer** | 品質問題の修正 | エラーや警告の検出時 |
| **code-reviewer** | コードレビュー | `/review`コマンド実行時 |
| **integration-test-reviewer** | テスト実装品質の検証 | テスト実装後 |
| **investigator** | 問題調査 | `/diagnose` ステップ1 |
| **verifier** | 調査結果の検証 | `/diagnose` ステップ3 |
| **solver** | 解決策の導出 | `/diagnose` ステップ4 |

[エージェントの詳細 →](.claude/agents/)（Cursorの場合: [.cursor/agents/](.cursor/agents/)）
