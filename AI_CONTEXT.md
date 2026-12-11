---
description: AI ツール向けの共通コンテキスト。python-astropy-extension（astropy のカスタム単位・単位フォーマット・可視化・データ入出力を拡張するライブラリ）の概要、憲章の適用、uv による開発コマンド、AI ツールの担当、禁止事項を定める。
read_when: セッション開始時、およびプロジェクト固有のルールを確認・追記するとき。
---

# AI_CONTEXT.md

## Project Overview

astropy を拡張する Python ライブラリ。天文データ解析向けのカスタム単位・単位フォーマット・可視化・データ入出力ユーティリティを提供する。

**技術スタック:**
- 主要依存: astropy >= 5.1, numpy >= 1.23.3, matplotlib >= 3.6.1, pylightxl >= 1.61
- バージョン管理・パッケージ管理・Lint/Format・型チェック・テストの一般方針は
  [docs/dev-charter/topics/python/PYTHON_DEV_ENV.md](docs/dev-charter/topics/python/PYTHON_DEV_ENV.md)
  を参照

**主要ディレクトリ:**

```
astropy_extension/   # ライブラリ本体
  io/                # データ入出力
  units.py           # カスタム単位定義 (sccm, uohm_cm, A__m2 等)
  units_format.py    # 単位フォーマット
  visualization.py   # 可視化ユーティリティ
  utils_misc.py      # 汎用ユーティリティ
tests/               # pytest テスト
docs/dev-charter/    # 開発憲章（git subtree）
```

## Applied Charter Principles

憲章参照: `docs/dev-charter/CHARTER_INDEX.md` でトピックを特定してから該当ファイルのみ読む

- **コード設計**: YAGNI 原則・最小限の依存・既存パターンへの準拠（[PRINCIPLES.md](docs/dev-charter/PRINCIPLES.md)）
- **ドキュメント構成**: DEVELOPING.md（開発者向け）・CONTRIBUTING.md（外部向け）・docs/ の責務分離（[DOCS_STRUCTURE.md](docs/dev-charter/DOCS_STRUCTURE.md)）
- **ドキュメント同期**: 仕様・ルール・構成の変更時、同じ作業内で関連ドキュメント（docs/・AI_CONTEXT.md・README.md 等）を更新する（[AI_TOOL_SETUP.md](docs/dev-charter/AI_TOOL_SETUP.md)）
- **コミットメッセージ**: Conventional Commits（feat/fix/chore/docs/refactor）
- **セキュリティ**: pre-commit フック（gitleaks・detect-dotenv・detect-private-key・no-hardcoded-local-paths）必須
- **CI**: GitHub Actions で security / lint（ruff + mypy） / test → build → gate（`Required Checks`）の順で実行。docs-only の変更では lint/test/build は自動スキップされる。`gate` job が Branch Protection 必須チェック
- **コメント**: 「なぜそうするか」のみ書く。自明な処理には書かない
- **pre-commit**: `pre-commit run --all-files` で全フック通過が必須
- **憲章参照手順**: 不明点は `CHARTER_INDEX.md` → 該当ファイル（1〜2 件）の順で参照（[AI_COLLABORATION_RULES.md](docs/dev-charter/AI_COLLABORATION_RULES.md)）

### Charter Lookup

不明点が憲章に関係する場合は**全ファイルを検索せず**、以下の手順で参照する:

1. `docs/dev-charter/CHARTER_INDEX.md` を読み、該当トピックのファイルを特定する
2. 特定したファイル（原則 1〜2 件）のみを読む
3. 参照後にユーザーへ提案・確認を行う

推測で断定せず、憲章を参照してからユーザーに提案・質問する。

## Project-Specific Rules

- パッケージ管理は **uv** を使用する（`uv sync --extra dev`）
- lint: `uv run ruff check .` / format: `uv run ruff format .`
- 型チェック: `uv run mypy astropy_extension`
- テスト実行: `uv run pytest`

## AI Tool Assignments

- **使用ツール**：Claude Code、Codex、GitHub Copilot、ローカル LLM（Ollama）
- **標準担当の正本**：`docs/dev-charter/AI_COLLABORATION_RULES.md` の「AI Tool Responsibilities」と「Rules for Multi-AI Usage」
- **プロジェクト固有の上書き**：なし

## Prohibited Actions

- シークレット・認証情報のコードへの埋め込み
- `.env` ファイルのコミット（`.env.example` は可）
- ローカル絶対パス（`/Users/xxx/`）のコードへのハードコード
- `docs/dev-charter/` 配下の直接編集（subtree 経由で管理）
