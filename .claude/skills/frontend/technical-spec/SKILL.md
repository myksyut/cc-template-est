---
name: frontend/technical-spec
description: "[Frontend] FastAPI+HTMX+Jinja2のWeb層アーキテクチャ、環境設定、ビルド・テストコマンドを定義。Web UI実装時に使用。"
---

# 技術設計ルール（Frontend - Web UI層）

> **スコープ**: Frontend専用 - `templates/*.html` + `static/` + HTMLを返却するFastAPIルーターに適用。ビジネスロジック・データ層は `technical-spec`（Backend）を参照。

## 技術スタックの基本方針

Python + FastAPIベースのサーバーサイドレンダリング。HTMXによるSPA的なインタラクションをJinja2テンプレートで実現する。

| 技術 | 役割 |
|------|------|
| FastAPI | HTMLレスポンスを返すルーター |
| Jinja2 | テンプレートエンジン（サーバーサイドレンダリング） |
| HTMX | クライアントサイドインタラクション（部分更新） |
| Tailwind CSS | スタイリング（推奨） |

## 環境変数管理とセキュリティ

### 環境変数管理
- `pydantic-settings`で一元管理し、型安全性を確保
- テンプレートに渡す設定値はルーターの依存性注入で取得
- デフォルト値設定と必須チェックを適切に実装

```python
from pydantic_settings import BaseSettings

class AppSettings(BaseSettings):
    app_name: str = "My App"
    debug: bool = False

    model_config = {"env_file": ".env"}
```

### セキュリティ（Web UI固有）
- Jinja2の自動エスケープを有効化（XSS防止、デフォルト有効）
- CSRF対策を実装（フォーム送信時）
- テンプレートに機密情報を直接埋め込まない
- `.env`ファイルはGitに含めない
- 静的ファイルのキャッシュ制御を適切に設定

## アーキテクチャ設計

### Web UI層のアーキテクチャ

**テンプレート階層**:
```
templates/
├── base.html              # ベーステンプレート（共通レイアウト）
├── components/            # 再利用可能なマクロ/コンポーネント
│   ├── card.html
│   ├── form.html
│   └── navigation.html
├── partials/              # HTMXパーシャルレスポンス用
│   └── item_list.html
└── pages/                 # フルページテンプレート
    ├── index.html
    └── detail.html
```

**ルーター設計パターン**:
- ページルーター（HTML返却）: `routers/pages.py`
- パーシャルルーター（HTMX部分更新）: `routers/partials.py`
- APIルーター（JSON返却）: Backend側の責務

**コンポーネント化**:
- Jinja2マクロで再利用可能なUIコンポーネントを定義
- コンポーネントは`templates/components/`に配置
- 引数はシンプルに保ち、ビジネスロジックを含めない

## データフロー統一原則

### サーバーサイドレンダリングのデータフロー
```
リクエスト → FastAPIルーター → ビジネス層呼び出し → テンプレートコンテキスト構築 → Jinja2レンダリング → HTMLレスポンス
```

### HTMXパーシャル更新のデータフロー
```
HTMXリクエスト(HX-Request: true) → パーシャルルーター → データ取得 → パーシャルテンプレート → HTML断片レスポンス
```

### テンプレートコンテキストの型安全性
- テンプレートに渡すデータはTypedDictまたはPydanticモデルで型定義
- ルーターの戻り値でコンテキスト構造を明示

```python
from typing import TypedDict

class PageContext(TypedDict):
    request: Request
    title: str
    items: list[Item]

@router.get("/", response_class=HTMLResponse)
async def index(request: Request) -> HTMLResponse:
    items = await item_service.get_all()
    context: PageContext = {"request": request, "title": "一覧", "items": items}
    return templates.TemplateResponse("pages/index.html", context)
```

## ビルドとテスト

### 開発コマンド
- `uv run uvicorn src.main:app --reload` - 開発サーバー起動
- `uv run ruff check src/routers src/templates` - Web層リントチェック
- `uv run ruff format src/routers` - Web層フォーマット

### テストコマンド
- `uv run pytest tests/integration/test_pages.py` - ページテスト
- `uv run pytest tests/unit/test_templates.py` - テンプレート単体テスト

### 品質チェック要件（Web UI層）

**Phase 1-3: 基本チェック**
- `uv run ruff check src/routers` - ルーターのリントチェック
- `uv run ruff format --check src/routers` - フォーマットチェック

**Phase 4-5: テストと最終確認**
- `uv run pytest tests/ -k "page or template or htmx"` - Web UI関連テスト
- HTMLバリデーション（テンプレートの構文確認）

### カバレッジ要件
- **ルーター**: 70%以上
- **テンプレートレンダリング**: 主要ページの表示確認テスト必須
- **HTMXインタラクション**: 主要な部分更新フローのテスト必須
