# 開発プロセス別フォルダ・ファイル命名規則ガイド

## 概要

Android端末アプリ開発の各プロセス（P1〜P8）において、一貫性のあるフォルダ構造とファイル命名規則を定義します。

## プロセス全体のディレクトリ構造

```
project-root/
├── 00-setup/                    # P1: 開発環境セットアップ
├── 01-requirements/             # P2: 要件定義・企画
├── 02-design/                   # P3: UI/UXデザイン
├── 03-architecture/             # P4: アーキテクチャ設計
├── 04-implementation/           # P5: 実装
├── 05-testing/                  # P6: テスト
├── 06-release/                  # P7: リリース準備
├── 07-operations/               # P8: 運用・保守
└── 99-common/                   # 共通リソース
```

## P1: 開発環境セットアップ (00-setup/)

### フォルダ構造
```
00-setup/
├── android-studio/              # IDE設定
│   ├── code-styles/            # コードスタイル設定
│   │   └── project-codestyle.xml
│   ├── inspections/            # インスペクション設定
│   │   └── project-inspections.xml
│   └── templates/              # ファイルテンプレート
│       ├── file-header.txt
│       └── class-template.kt
├── gradle/                      # ビルド設定
│   ├── versions.gradle         # バージョン管理
│   ├── dependencies.gradle     # 依存関係定義
│   └── signing.gradle          # 署名設定
├── scripts/                     # セットアップスクリプト
│   ├── setup-dev-env.sh        # 開発環境構築
│   ├── install-sdk.sh          # SDK インストール
│   └── configure-device.sh     # デバイス設定
└── docs/                        # セットアップドキュメント
    ├── ENV-SETUP-GUIDE.md      # 環境構築ガイド
    └── TROUBLESHOOTING.md      # トラブルシューティング
```

### 命名規則
- **設定ファイル**: `{対象}-{内容}.{拡張子}` (例: `project-codestyle.xml`)
- **スクリプト**: `{動詞}-{対象}.sh` (例: `setup-dev-env.sh`)
- **ドキュメント**: `{内容}-GUIDE.md` (大文字、ハイフン区切り)

## P2: 要件定義・企画 (01-requirements/)

### フォルダ構造
```
01-requirements/
├── business/                    # ビジネス要件
│   ├── BRD-001-overview.md    # ビジネス要件定義書
│   ├── user-stories/           # ユーザーストーリー
│   │   ├── US-001-login.md
│   │   └── US-002-data-sync.md
│   └── use-cases/              # ユースケース
│       ├── UC-001-authentication.md
│       └── UC-002-offline-mode.md
├── functional/                  # 機能要件
│   ├── FRD-001-core-features.md
│   └── feature-list.xlsx       # 機能一覧
├── non-functional/             # 非機能要件
│   ├── NFR-001-performance.md
│   ├── NFR-002-security.md
│   └── NFR-003-compatibility.md
└── analysis/                    # 分析資料
    ├── competitor-analysis.md
    ├── market-research.pdf
    └── user-personas.md
```

### 命名規則
- **要件文書**: `{種別}-{番号}-{内容}.md` (例: `BRD-001-overview.md`)
- **ユーザーストーリー**: `US-{番号}-{機能}.md`
- **ユースケース**: `UC-{番号}-{シナリオ}.md`
- **非機能要件**: `NFR-{番号}-{項目}.md`

## P3: UI/UXデザイン (02-design/)

### フォルダ構造
```
02-design/
├── wireframes/                  # ワイヤーフレーム
│   ├── WF-001-login-flow.fig
│   └── exports/
│       └── WF-001-login-flow.pdf
├── mockups/                     # デザインモックアップ
│   ├── MU-001-home-screen.fig
│   └── exports/
│       ├── MU-001-home-screen@1x.png
│       └── MU-001-home-screen@2x.png
├── prototypes/                  # インタラクティブプロトタイプ
│   ├── PT-001-user-flow.fig
│   └── PT-001-demo-link.md
├── design-system/              # デザインシステム
│   ├── DS-colors.md
│   ├── DS-typography.md
│   ├── DS-components.md
│   └── assets/
│       ├── icons/
│       └── images/
└── specs/                       # デザイン仕様
    ├── screen-specs/
    │   ├── SS-001-login.md
    │   └── SS-002-home.md
    └── navigation-flow.md
```

### 命名規則
- **ワイヤーフレーム**: `WF-{番号}-{画面/フロー}.{拡張子}`
- **モックアップ**: `MU-{番号}-{画面名}.{拡張子}`
- **プロトタイプ**: `PT-{番号}-{内容}.{拡張子}`
- **デザイン仕様**: `SS-{番号}-{画面名}.md`
- **アセット**: `{種類}-{名前}-{サイズ}.{拡張子}` (例: `icon-menu-24dp.svg`)

## P4: アーキテクチャ設計 (03-architecture/)

### フォルダ構造
```
03-architecture/
├── high-level/                  # 上位設計
│   ├── HLD-001-system-architecture.md
│   ├── HLD-002-component-diagram.puml
│   └── exports/
│       └── HLD-002-component-diagram.png
├── detailed/                    # 詳細設計
│   ├── DD-001-data-layer.md
│   ├── DD-002-presentation-layer.md
│   └── DD-003-domain-layer.md
├── database/                    # データベース設計
│   ├── ER-diagram.puml
│   ├── DB-schema-v1.0.sql
│   └── migration-scripts/
│       └── v1.0-to-v1.1.sql
├── api/                         # API設計
│   ├── api-spec-v1.0.yaml     # OpenAPI仕様
│   ├── postman-collection.json
│   └── sample-responses/
│       └── user-api-response.json
└── decisions/                   # アーキテクチャ決定記録
    ├── ADR-001-architecture-pattern.md
    ├── ADR-002-database-selection.md
    └── ADR-003-di-framework.md
```

### 命名規則
- **設計文書**: `{レベル}-{番号}-{内容}.md` (例: `HLD-001-system-architecture.md`)
- **データベース**: `DB-{内容}-v{バージョン}.sql`
- **API仕様**: `api-spec-v{バージョン}.yaml`
- **ADR**: `ADR-{番号}-{決定内容}.md`

## P5: 実装 (04-implementation/)

### フォルダ構造
```
04-implementation/
├── app/                         # アプリケーションコード
│   └── src/
│       ├── main/
│       │   └── java/com/example/app/
│       ├── test/               # ユニットテスト
│       └── androidTest/        # UIテスト
├── modules/                     # 機能モジュール
│   ├── core/                   # コア機能
│   ├── feature-auth/           # 認証機能
│   └── feature-sync/           # 同期機能
├── scripts/                     # ビルド・デプロイスクリプト
│   ├── build-debug.sh
│   └── deploy-staging.sh
└── docs/                        # 実装ドキュメント
    ├── CODING-STANDARDS.md
    ├── API-INTEGRATION.md
    └── MODULE-STRUCTURE.md
```

### 命名規則
- **ソースコード**: 標準のAndroid命名規則に従う
- **モジュール**: `feature-{機能名}` または `lib-{ライブラリ名}`
- **スクリプト**: `{動詞}-{対象}.sh`
- **ドキュメント**: `{内容}-{種類}.md` (大文字、ハイフン区切り)

## P6: テスト (05-testing/)

### フォルダ構造
```
05-testing/
├── test-plans/                  # テスト計画
│   ├── TP-001-unit-test-plan.md
│   ├── TP-002-integration-test-plan.md
│   └── TP-003-uat-plan.md
├── test-cases/                  # テストケース
│   ├── unit/
│   │   └── TC-U-001-user-repository.md
│   ├── integration/
│   │   └── TC-I-001-api-sync.md
│   └── ui/
│       └── TC-UI-001-login-flow.md
├── test-data/                   # テストデータ
│   ├── mock-users.json
│   └── test-credentials.enc
├── reports/                     # テスト結果
│   ├── TR-2024-01-15-unit.html
│   └── coverage/
│       └── coverage-report.html
└── automation/                  # 自動化スクリプト
    ├── run-unit-tests.sh
    └── generate-coverage.sh
```

### 命名規則
- **テスト計画**: `TP-{番号}-{種類}-plan.md`
- **テストケース**: `TC-{種別}-{番号}-{対象}.md`
  - U: Unit, I: Integration, UI: User Interface, E2E: End-to-End
- **テストレポート**: `TR-{日付}-{種類}.{拡張子}`
- **カバレッジ**: `coverage-report-{日付}.html`

## P7: リリース準備 (06-release/)

### フォルダ構造
```
06-release/
├── builds/                      # ビルド成果物
│   ├── v1.0.0/
│   │   ├── app-release-v1.0.0.aab
│   │   ├── app-release-v1.0.0.apk
│   │   └── mapping.txt         # ProGuardマッピング
│   └── latest/                  # 最新ビルドへのシンボリックリンク
├── signing/                     # 署名関連（.gitignore推奨）
│   ├── keystore/
│   └── certificates/
├── metadata/                    # ストアメタデータ
│   ├── play-store/
│   │   ├── title.txt
│   │   ├── description.txt
│   │   └── screenshots/
│   └── release-notes/
│       └── v1.0.0-release-notes.md
├── compliance/                  # コンプライアンス
│   ├── licenses/
│   │   └── third-party-licenses.txt
│   ├── sbom/
│   │   └── sbom-v1.0.0.json
│   └── security-scan-v1.0.0.pdf
└── checklists/                  # チェックリスト
    ├── pre-release-checklist.md
    └── post-release-checklist.md
```

### 命名規則
- **ビルド**: `app-{variant}-v{バージョン}.{拡張子}`
- **リリースノート**: `v{バージョン}-release-notes.md`
- **SBOM**: `sbom-v{バージョン}.json`
- **チェックリスト**: `{フェーズ}-checklist.md`

## P8: 運用・保守 (07-operations/)

### フォルダ構造
```
07-operations/
├── monitoring/                  # 監視設定
│   ├── dashboards/
│   │   └── app-performance.json
│   ├── alerts/
│   │   └── crash-rate-alert.yaml
│   └── scripts/
│       └── check-app-health.sh
├── analytics/                   # 分析レポート
│   ├── monthly/
│   │   └── 2024-01-analytics.pdf
│   └── crash-reports/
│       └── CR-2024-01-15.md
├── maintenance/                 # 保守作業
│   ├── patches/
│   │   └── v1.0.1-hotfix.md
│   ├── updates/
│   │   └── v1.1.0-update-plan.md
│   └── database-maintenance/
│       └── cleanup-old-data.sql
├── feedback/                    # フィードバック管理
│   ├── user-reviews/
│   └── bug-reports/
└── documentation/              # 運用ドキュメント
    ├── RUNBOOK.md
    ├── INCIDENT-RESPONSE.md
    └── BACKUP-RESTORE.md
```

### 命名規則
- **分析レポート**: `{年}-{月}-{種類}.{拡張子}`
- **クラッシュレポート**: `CR-{日付}.md`
- **パッチ**: `v{バージョン}-hotfix.md`
- **運用文書**: `{内容}.md` (大文字、ハイフン区切り)

## 99: 共通リソース (99-common/)

### フォルダ構造
```
99-common/
├── .claude/                     # AI活用コンテキスト
│   ├── CLAUDE.md
│   └── context-priority.yml
├── templates/                   # 各種テンプレート
│   ├── documents/
│   │   ├── requirement-template.md
│   │   └── test-case-template.md
│   └── code/
│       └── activity-template.kt
├── guidelines/                  # ガイドライン
│   ├── coding-standards.md
│   ├── git-workflow.md
│   └── review-guidelines.md
├── tools/                       # 共通ツール
│   ├── linters/
│   └── formatters/
└── knowledge/                   # ナレッジベース
    ├── troubleshooting/
    ├── best-practices/
    └── lessons-learned/
```

## 全体的な命名ルール

### 基本原則
1. **一貫性**: 同じ種類のファイルは同じパターンで命名
2. **検索性**: グレップしやすい命名規則
3. **ソート性**: 番号付けで時系列・順序を表現
4. **可読性**: 略語を最小限に抑える

### ファイル命名パターン
- **ドキュメント**: `{種別}-{番号}-{内容}.md`
- **設定ファイル**: `{対象}-{内容}.{拡張子}`
- **スクリプト**: `{動詞}-{対象}.sh`
- **成果物**: `{プロダクト}-{バリアント}-v{バージョン}.{拡張子}`

### バージョニング
- **メジャー.マイナー.パッチ**: `v1.2.3`
- **日付ベース**: `2024-01-15`
- **連番**: `001`, `002`, `003`

### 言語規則
- **英語**: ファイル名、フォルダ名、コード
- **日本語**: ドキュメント内容、コメント（許可）
- **大文字**: 定数、重要なドキュメント（README.md等）
- **小文字**: 通常のファイル名、フォルダ名

このガイドラインに従うことで、プロジェクト全体で一貫性のある構造を維持できます。