# 命名規則クイックリファレンス

## 📁 プロセス別フォルダ構造

```
project-root/
├── 00-setup/         # P1: 開発環境セットアップ
├── 01-requirements/  # P2: 要件定義・企画
├── 02-design/        # P3: UI/UXデザイン
├── 03-architecture/  # P4: アーキテクチャ設計
├── 04-implementation/# P5: 実装
├── 05-testing/       # P6: テスト
├── 06-release/       # P7: リリース準備
├── 07-operations/    # P8: 運用・保守
└── 99-common/        # 共通リソース
```

## 📝 ファイル命名パターン一覧

### ドキュメント系
| 種類 | パターン | 例 |
|------|---------|-----|
| ビジネス要件 | `BRD-{番号}-{内容}.md` | `BRD-001-overview.md` |
| 機能要件 | `FRD-{番号}-{内容}.md` | `FRD-001-core-features.md` |
| 非機能要件 | `NFR-{番号}-{項目}.md` | `NFR-001-performance.md` |
| ユーザーストーリー | `US-{番号}-{機能}.md` | `US-001-login.md` |
| ユースケース | `UC-{番号}-{シナリオ}.md` | `UC-001-authentication.md` |

### 設計系
| 種類 | パターン | 例 |
|------|---------|-----|
| ワイヤーフレーム | `WF-{番号}-{画面/フロー}.fig` | `WF-001-login-flow.fig` |
| モックアップ | `MU-{番号}-{画面名}.fig` | `MU-001-home-screen.fig` |
| 画面仕様 | `SS-{番号}-{画面名}.md` | `SS-001-login.md` |
| 上位設計 | `HLD-{番号}-{内容}.md` | `HLD-001-system-architecture.md` |
| 詳細設計 | `DD-{番号}-{内容}.md` | `DD-001-data-layer.md` |
| ADR | `ADR-{番号}-{決定内容}.md` | `ADR-001-architecture-pattern.md` |

### テスト系
| 種類 | パターン | 例 |
|------|---------|-----|
| テスト計画 | `TP-{番号}-{種類}-plan.md` | `TP-001-unit-test-plan.md` |
| テストケース | `TC-{種別}-{番号}-{対象}.md` | `TC-U-001-user-repository.md` |
| テストレポート | `TR-{日付}-{種類}.html` | `TR-2024-01-15-unit.html` |

### ビルド・リリース系
| 種類 | パターン | 例 |
|------|---------|-----|
| ビルド成果物 | `app-{variant}-v{バージョン}.{拡張子}` | `app-release-v1.0.0.aab` |
| リリースノート | `v{バージョン}-release-notes.md` | `v1.0.0-release-notes.md` |
| SBOM | `sbom-v{バージョン}.json` | `sbom-v1.0.0.json` |

### スクリプト系
| 種類 | パターン | 例 |
|------|---------|-----|
| セットアップ | `{動詞}-{対象}.sh` | `setup-dev-env.sh` |
| ビルド | `build-{variant}.sh` | `build-debug.sh` |
| デプロイ | `deploy-{環境}.sh` | `deploy-staging.sh` |

## 🏷️ 種別コード一覧

### ドキュメント種別
- `BRD`: Business Requirements Document
- `FRD`: Functional Requirements Document
- `NFR`: Non-Functional Requirements
- `US`: User Story
- `UC`: Use Case

### 設計種別
- `WF`: Wireframe
- `MU`: Mockup
- `PT`: Prototype
- `SS`: Screen Specification
- `HLD`: High-Level Design
- `DD`: Detailed Design
- `ADR`: Architecture Decision Record

### テスト種別
- `TC-U`: Unit Test Case
- `TC-I`: Integration Test Case
- `TC-UI`: UI Test Case
- `TC-E2E`: End-to-End Test Case
- `TP`: Test Plan
- `TR`: Test Report

## 🔤 基本ルール

### 大文字・小文字の使い分け
- **大文字**: ドキュメントタイトル、定数、重要ファイル（README.md等）
- **小文字**: 通常のファイル名、フォルダ名、変数名
- **PascalCase**: クラス名、インターフェース名
- **camelCase**: 関数名、変数名、プロパティ名
- **kebab-case**: URLパス、ファイル名（複数単語）
- **snake_case**: データベース関連、Python系

### 数字の扱い
- **3桁ゼロ埋め**: `001`, `002`, `003`（ドキュメント番号）
- **セマンティックバージョニング**: `v1.2.3`（メジャー.マイナー.パッチ）
- **日付形式**: `YYYY-MM-DD`（例: `2024-01-15`）

### 言語使用
- **英語**: ファイル名、フォルダ名、コード内の識別子
- **日本語**: ドキュメント内容、コメント（許可されている場合）
- **ローマ字**: 避ける（英語または日本語を使用）

## ⚡ クイックチェックリスト

新しいファイルを作成する際の確認事項：

1. [ ] 適切なプロセスフォルダに配置したか？（00-setup〜07-operations）
2. [ ] ファイル名は命名パターンに従っているか？
3. [ ] 番号は既存ファイルと重複していないか？
4. [ ] 拡張子は適切か？（.md, .fig, .json等）
5. [ ] 検索・ソートしやすい名前か？
6. [ ] チームメンバーが理解できる名前か？

## 💡 Tips

- **検索性を重視**: `grep "TC-U-" .` で全ユニットテストケースを検索可能
- **連番で順序管理**: `001`, `002`で作成順や優先順位を表現
- **バージョン管理**: ファイル名にバージョンを含めて履歴を追跡
- **日付の活用**: レポートやログは日付を含めて時系列管理

この規則に従うことで、プロジェクトの規模が大きくなっても、整理された状態を保つことができます。