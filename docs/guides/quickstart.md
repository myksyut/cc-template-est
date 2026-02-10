# クイックスタートガイド

このガイドでは、AI Coding Project Boilerplate（Python版）のセットアップと基本的な使い方を説明します。

## 前提条件

- Python 3.12以上
- [uv](https://github.com/astral-sh/uv) パッケージマネージャー
- [Claude Code](https://claude.ai/code) CLI または [Cursor](https://www.cursor.com/)（どちらか一方でOK）

## A. テンプレートから新規プロジェクトを作成

### 1. テンプレートからリポジトリを作成

GitHubの「Use this template」ボタンから新しいリポジトリを作成します。

[![Use this template](https://img.shields.io/badge/Use%20this%20template-green?style=for-the-badge&logo=github)](https://github.com/emuni-kyoto/ai-coding-project-boilerplate-python/generate)

または CLI で作成：

```bash
gh repo create my-project --template emuni-kyoto/ai-coding-project-boilerplate-python --clone
cd my-project
```

### 2. 依存関係のインストール

```bash
uv sync --dev
```

### 3. pre-commitフックのセットアップ

```bash
uv run pre-commit install
```

### 4. 動作確認

```bash
# アプリケーション実行
uv run python src/main.py

# テスト実行
uv run pytest

# リント + 型チェック
uv run ruff check src
uv run ty check src
uv run mypy src
```

## B. 既存プロジェクトへの導入

以下をコピーしてClaude Code or Cursorに作業を依頼
```
既存のPythonプロジェクトにボイラープレートのAIワークフローを導入する手順です。

### 1. ボイラープレートの取得

```bash
# 別ディレクトリにクローン
git clone https://github.com/emuni-kyoto/ai-coding-project-boilerplate-python /tmp/boilerplate
```

### 2. 設定ディレクトリをコピー

```bash
# Claude Code用
cp -r /tmp/boilerplate/.claude your-project/.claude

# Cursor用
cp -r /tmp/boilerplate/.cursor your-project/.cursor

# ドキュメントテンプレートをコピー（任意）
cp -r /tmp/boilerplate/docs/guides your-project/docs/guides
```

### 3. AI設定ファイルをマージ

既存プロジェクトに設定ファイルがある場合はマージ、なければコピーします。

```bash
# Claude Code用（CLAUDE.md）
cp /tmp/boilerplate/CLAUDE.md your-project/CLAUDE.md

# Cursor用（AGENTS.md）
cp /tmp/boilerplate/AGENTS.md your-project/AGENTS.md
```

**CLAUDE.md / AGENTS.mdで必ず更新すべき箇所**:
- `## プロジェクト概要` - プロジェクト名と説明
- `### 技術スタック` - 実際に使用する技術に合わせる
- `### 品質チェックコマンド` - プロジェクトのコマンドに合わせる

> **注意**: `CLAUDE.md`はClaude Codeが、`AGENTS.md`はCursorが参照します。内容を変更する場合は両方のファイルを同期してください。

### 4. 開発ツールの追加

pyproject.tomlに開発依存関係を追加します。

```bash
# 品質ツール
uv add --dev ruff pytest pytest-cov pytest-asyncio hypothesis pre-commit

# 型チェック
uv add --dev ty mypy

# FastAPI + HTMX開発の場合
uv add fastapi uvicorn jinja2
uv add --dev httpx
```

### 5. ruff設定の追加（未設定の場合）

pyproject.tomlに以下を追加:

```toml
[tool.ruff]
target-version = "py312"
line-length = 100
src = ["src", "tests"]

[tool.ruff.lint]
select = ["E", "W", "F", "I", "B", "C4", "UP", "ARG", "SIM", "TCH", "PTH", "ERA", "PL", "RUF", "PERF"]

[tool.ruff.format]
quote-style = "double"
```

### 6. pre-commitフックのセットアップ

```bash
# .pre-commit-config.yamlがない場合はコピー
cp /tmp/boilerplate/.pre-commit-config.yaml your-project/

# フックをインストール
uv run pre-commit install
```

### 7. project-contextをカスタマイズ

```bash
cd your-project
claude
/project-inject  # 対話形式でプロジェクト情報を設定
```

または直接編集してプロジェクト固有の情報を記入します：
- Claude Code: `.claude/skills/project-context/SKILL.md`
- Cursor: `.cursor/skills/project-context/SKILL.md`

### 8. スキルのカスタマイズ（任意）

プロジェクトの技術スタックに合わせてスキルを調整します。

- **FastAPI + HTMXを使わない場合**: `frontend/` ディレクトリ内のスキルを削除または書き換え
- **別のテストフレームワークを使う場合**: `python-testing/SKILL.md` を編集
- **別のWebフレームワークを使う場合**: `frontend/python-rules/SKILL.md` を書き換え

詳細は[ルール編集ガイド](rule-editing-guide.md)を参照してください。

### 導入チェックリスト

- [ ] `.claude/` ディレクトリがコピーされた（Claude Code用）
- [ ] `.cursor/` ディレクトリがコピーされた（Cursor用）
- [ ] `CLAUDE.md` がプロジェクトルートにある（Claude Code用）
- [ ] `AGENTS.md` がプロジェクトルートにある（Cursor用）
- [ ] 設定ファイルの技術スタックがプロジェクトに合っている
- [ ] 開発ツール（ruff, ty, mypy, pytest）がインストールされた
- [ ] `uv run ruff check src` が動作する
- [ ] `uv run pytest` が動作する
- [ ] `/project-inject` を実行した
```

## AIエディタでの開発

### Claude Codeの場合

1. Claude Codeを起動
   ```bash
   claude
   ```

2. プロジェクトコンテキストを設定
   ```
   /project-inject
   ```

3. スラッシュコマンドで開発
   ```
   /implement ユーザー認証機能を追加
   ```

### Cursorの場合

1. Cursorでプロジェクトを開く（`AGENTS.md`と`.cursor/`が自動で読み込まれます）
2. Agentモードでスラッシュコマンドを使用
   ```
   /implement ユーザー認証機能を追加
   ```

### 機能開発の流れ

1. 機能の実装
   ```
   /implement ユーザー認証機能を追加
   ```

2. 設計のみ作成（大規模機能の場合）
   ```
   /design REST APIエンドポイントの設計
   ```

3. コードレビュー
   ```
   /review
   ```

## 次のステップ

- [ユースケース＆コマンド](use-cases.md) - 日常ワークフローのリファレンス
- [ルール編集ガイド](rule-editing-guide.md) - プロジェクトに合わせてカスタマイズ
