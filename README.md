# 生成AI活用ソフトウェア開発プロセス ドキュメント一覧

## 📚 プロセス別フォルダ構造

```
project-root/
├── 00-setup/                   # P1: 開発環境セットアップ
│   └── android-terms.md
├── 01-requirements/            # P2: 要件定義・企画
│   ├── android-development-process.md
│   └── existing-app-specification-template.md
├── 02-design/                  # P3: UI/UXデザイン
│   └── README.md
├── 03-architecture/            # P4: アーキテクチャ設計
│   ├── detailed/
│   │   ├── custom-configuration-management.md
│   │   └── project-structure.md
│   └── high-level/
│       ├── document-separation-criteria.md
│       └── multi-device-documentation-structure.md
├── 04-implementation/          # P5: 実装
│   └── submodule-integration-guide.md
├── 05-testing/                 # P6: テスト
│   └── test-plans/
│       ├── ai-assisted-testing-matrix.md
│       ├── ai-unit-test-creation-guide.md
│       └── android-automated-testing-guide.md
├── 06-release/                 # P7: リリース準備
│   └── compliance/
│       ├── legal-compliance-guide.md
│       └── team-compliance-workflow.md
├── 07-operations/              # P8: 運用・保守
│   └── jira-bug-management-workflow.md
├── 99-common/                  # 共通リソース
│   ├── ai-guides/
│   ├── archive/
│   ├── guidelines/
│   ├── knowledge/
│   ├── naming-conventions/
│   ├── refactoring/
│   ├── team-management/
│   └── prompt-templates-usage-guide.md
├── .claude/                    # AI活用コンテキスト
└── その他プロジェクトファイル
```

## 📂 カテゴリ別ドキュメント一覧

### 00-setup/ - 開発環境セットアップ (P1)

- [`android-terms.md`](./00-setup/android-terms.md)
  - Android開発用語集
  - 開発環境、デザイン、アーキテクチャ用語の解説
  - 公式ドキュメントへのリンク集

### 01-requirements/ - 要件定義・企画 (P2)

- [`android-development-process.md`](./01-requirements/android-development-process.md)
  - Android端末アプリ開発の標準プロセス（P1〜P8）
  - 各プロセスの前提条件と成果物
  - プロセス間の関連性

- [`existing-app-specification-template.md`](./01-requirements/existing-app-specification-template.md)
  - 既存アプリ機能仕様書テンプレート
  - アーキテクチャ、機能一覧、外部連携
  - 拡張ポイント、既知の問題

### 03-architecture/ - アーキテクチャ設計 (P4)

#### high-level/
- [`multi-device-documentation-structure.md`](./03-architecture/high-level/multi-device-documentation-structure.md)
  - 複数OS/端末対応のドキュメント階層構造
  - 互換性マトリクス管理
  - OS×端末の組み合わせ管理

- [`document-separation-criteria.md`](./03-architecture/high-level/document-separation-criteria.md)
  - 共通/個別ドキュメントの分離基準
  - 判断フローチャート
  - メンテナンス指針

#### detailed/
- [`project-structure.md`](./03-architecture/detailed/project-structure.md)
  - 標準プロジェクト構造
  - ディレクトリ構成と役割
  - マルチモジュール構成

- [`custom-configuration-management.md`](./03-architecture/detailed/custom-configuration-management.md)
  - 独自設定の階層管理システム
  - 設定ファイルフォーマット
  - マイグレーション管理

### 04-implementation/ - 実装 (P5)

- [`submodule-integration-guide.md`](./04-implementation/submodule-integration-guide.md)
  - Submodule統合ガイド
  - 追加手順、更新管理
  - CI/CD設定、トラブルシューティング

### 05-testing/ - テスト (P6)

#### test-plans/
- [`android-automated-testing-guide.md`](./05-testing/test-plans/android-automated-testing-guide.md)
  - Android自動テストの種類と特徴
  - 単体、UI、統合、E2Eテスト
  - 独自端末向け特殊テスト
  - CI/CDでの実行設定

- [`ai-unit-test-creation-guide.md`](./05-testing/test-plans/ai-unit-test-creation-guide.md)
  - Claude活用による効率的なテスト作成
  - AI生成テストのレビューチェックリスト
  - 品質保証プロセス
  - 効果測定とメトリクス

- [`ai-assisted-testing-matrix.md`](./05-testing/test-plans/ai-assisted-testing-matrix.md)
  - AI支援によるテスト活動マトリクス
  - ソースコード有無別の対応可能性
  - テスト項目別のAI活用方法
  - 具体的なプロンプト例


### 06-release/ - リリース準備 (P7)

#### compliance/
- [`legal-compliance-guide.md`](./06-release/compliance/legal-compliance-guide.md)
  - 特許調査プロセス
  - ライセンス管理フロー
  - SBOM作成・管理
  - セキュリティ脆弱性確認
  - AI生成コードの法務チェック

- [`team-compliance-workflow.md`](./06-release/compliance/team-compliance-workflow.md)
  - チームでのコンプライアンス実施
  - 開発フェーズごとの確認手順
  - エスカレーションフロー
  - 自動化ツールの設定

### 07-operations/ - 運用・保守 (P8)

- [`jira-bug-management-workflow.md`](./07-operations/jira-bug-management-workflow.md)
  - JIRA起票プロセスとテンプレート
  - 優先度判定マトリクス
  - AI活用による効率的な不具合対応
  - バグ分析とナレッジ蓄積

### 99-common/ - 共通リソース

#### ai-guides/
- [`README.md`](./99-common/ai-guides/README.md)
  - AI活用ガイド総合インデックス
  - 各ドキュメントへのナビゲーション
  - 利用シーン別の推奨ドキュメント

##### setup/
- [`ai-prerequisite-info.md`](./99-common/ai-guides/setup/ai-prerequisite-info.md)
  - 生成AI向け事前情報整備ガイド
  - デバイス情報、SDK情報、設定情報テンプレート

- [`ai-development-environment-guide.md`](./99-common/ai-guides/setup/ai-development-environment-guide.md)
  - 生成AI向け開発環境ドキュメント体系
  - 必要ドキュメント一覧と優先順位

- [`claude-context-management.md`](./99-common/ai-guides/setup/claude-context-management.md)
  - Claudeコンテキスト管理の包括的ガイド
  - ベースフォルダ構成（.claude/）

- [`claude-effective-usage-guide.md`](./99-common/ai-guides/setup/claude-effective-usage-guide.md)
  - Claude効率的活用ガイド
  - ペルソナ設定テンプレート

- [`claude-project-setup-guide.md`](./99-common/ai-guides/setup/claude-project-setup-guide.md)
  - 実ソフト開発のための読み込み戦略
  - タスク別コンテキスト設定
  - チーム連携とトラブルシューティング

- [`prompt-templates.md`](./99-common/ai-guides/prompt-templates.md)
  - AIプロンプトテンプレート集
  - 各種開発タスク用のプロンプト例

##### operations/
- [`ai-test-operations-guideline.md`](./99-common/ai-guides/operations/ai-test-operations-guideline.md)
  - AIテスト運用の基本方針と必須ルール
  - AIでできること・できないこと
  - 推奨ワークフローとテスト種別別活用法

- [`ai-test-practical-guide.md`](./99-common/ai-guides/operations/ai-test-practical-guide.md)
  - 実践的な実装例とコードサンプル
  - 環境準備からROI測定まで
  - FAQ とトラブルシューティング

- [`ai-test-security-compliance.md`](./99-common/ai-guides/operations/ai-test-security-compliance.md)
  - セキュリティ・コンプライアンス要件
  - 機密情報のマスキング方法
  - 監査とインシデント対応

- [`ai-test-raci-matrix.md`](./99-common/ai-guides/operations/ai-test-raci-matrix.md)
  - AIテスト運用における業務分担図（RACI形式）
  - 5つの役割（AI、Tester、Reviewer、Developer、DevOps）の責任分担
  - プロセスフローと実践例

- [`ai-test-workflow-visual.md`](./99-common/ai-guides/operations/ai-test-workflow-visual.md)
  - AIテスト運用のビジュアルワークフロー
  - 役割別タスクフロー図
  - タイムラインと効果測定ダッシュボード


- [`ai-test-project-guide.md`](./99-common/ai-guides/operations/ai-test-project-guide.md)
  - プロジェクト配布用AIテスト利用ガイド
  - 実践的なテンプレートとコピペ可能な例
  - トラブルシューティングとFAQ

- [`prompt-templates-usage-guide.md`](./99-common/prompt-templates-usage-guide.md)
  - プロンプトテンプレート活用ガイド
  - 導入方法、カスタマイズ、効果測定

#### team-management/
- [`ai-development-team-structure.md`](./99-common/team-management/ai-development-team-structure.md)
  - ベテラン1名・若手3名のチーム構成
  - 役割分担と成長フェーズ
  - 実践フィードバックループ

- [`meeting-formats.md`](./99-common/team-management/meeting-formats.md)
  - 週次MTG進行フォーマット
  - 計画会議・成果共有会議の詳細
  - 効果的なMTG運営のコツ

#### knowledge/
- [`veteran-knowledge-transfer-guide.md`](./99-common/knowledge/veteran-knowledge-transfer-guide.md)
  - ベテラン知見の体系化方法
  - 12週間の段階的な書き出し手順
  - AIを活用した知識継承

- [`veteran-knowledge-templates.md`](./99-common/knowledge/veteran-knowledge-templates.md)
  - 問題解決アプローチテンプレート
  - エラーパターン、設計判断基準
  - レビュー観点、トラブルシューティング

- [`knowledge-transfer-workflow.md`](./99-common/knowledge/knowledge-transfer-workflow.md)
  - 5段階の技術継承ワークフロー
  - 若手の成長測定とKPI
  - 継続的改善サイクル

#### guidelines/
- [`android-team-ai-rules-slide.md`](./99-common/guidelines/android-team-ai-rules-slide.md)
  - Androidチーム向けAI活用ルール（1枚スライド）
  - 視覚的にまとめた基本ルールと導入ステップ
  - 掲示・配布用のコンパクト版

#### naming-conventions/
- [`naming-conventions.md`](./99-common/naming-conventions/naming-conventions.md)
  - Kotlin/Java命名規則
  - XMLリソース、データベース命名
  - ファイル名、テストコード命名

- [`naming-convention-quick-reference.md`](./99-common/naming-conventions/naming-convention-quick-reference.md)
  - 命名規則クイックリファレンス
  - パターン一覧とチェックリスト

#### refactoring/
- [`refactoring-guide.md`](./99-common/refactoring/refactoring-guide.md)
  - Androidアプリリファクタリングガイド
  - リファクタリングのタイミングと手法
  - 段階的リファクタリング戦略
  - Claudeを活用したリファクタリング

- [`refactoring-patterns.md`](./99-common/refactoring/refactoring-patterns.md)
  - リファクタリングパターンカタログ
  - Activity/Fragment、非同期処理、データ層の改善
  - UI層と依存性注入のリファクタリング
  - 具体的なBefore/Afterコード例

- [`code-smell-detection.md`](./99-common/refactoring/code-smell-detection.md)
  - コードスメル検出ガイド
  - 主要なコードスメルと検出基準
  - 検出ツールの設定と活用
  - チェックリストとレビュープロセス

### 99-common/archive/ - アーカイブ済みファイル
- 移動・統合・削除されたドキュメントの保管場所
- 過去のバージョンやレガシードキュメント
- 必要に応じて参照可能

含まれるファイル:
- `ai-testing-prompt-templates.md` - テスト用プロンプトテンプレート集
- `android-ai-prompt-templates.md` - Android開発用プロンプトテンプレート集（統合版）
- `android-ai-prompt-templates-github-wiki.md` - GitHub Wiki形式版
- `android-ai-prompt-templates-notion.md` - Notion形式版
- `process-based-naming-conventions.md` - プロセス別命名規則

### .claude/ - AI活用コンテキスト
- [`.claude/README.md`](./.claude/README.md)
  - .claudeフォルダの使い方
  - フォルダ構成と更新ルール

- [`.claude/CLAUDE.md`](./.claude/CLAUDE.md)
  - プロジェクト固有指示書（最重要）
  - 必須ルール、コーディング規約
  - デバイス固有の注意事項

- [`.claude/QUICK_START.md`](./.claude/QUICK_START.md)
  - 5分で始めるClaude活用開発
  - よくあるタスクのショートカット
  - チートシートとTips

- [`.claude/context-priority.yml`](./.claude/context-priority.yml)
  - 読み込み優先度設定
  - タスク別・端末別コンテキスト定義

## 🚀 使い方ガイド

### 新規プロジェクト開始時
1. **プロジェクト基盤** カテゴリから開発プロセスを確認
2. **.claude/** フォルダをセットアップ
3. **チーム開発** カテゴリでチーム体制を構築

### 日常開発
1. **AI活用** カテゴリのガイドに従ってClaude活用
2. **品質管理** カテゴリでテスト・バグ管理
3. **法務** カテゴリで定期的なコンプライアンスチェック

### 知識継承
1. **技術継承** セクションのテンプレートを活用
2. ベテラン知見を段階的に文書化
3. 若手の成長に応じて活用範囲を拡大

## 📊 ドキュメント統計

- 総ドキュメント数: 約40ファイル
- プロセスフォルダ数: 9
- 最終更新: 2025-11-30

## 🗂️ ファイル構成の特徴

1. **プロセス指向構造**: P1〜P8の開発プロセスに対応したフォルダ構成
2. **番号付けによる順序管理**: 00〜07でプロセス順序を表現、99で共通リソース
3. **.claudeフォルダ**: AI活用の中核となる設定ファイルはルートに保持
4. **AI関連ドキュメントの集約**: AI活用ガイドを99-common/ai-guides/に統合
5. **クロスリファレンス**: 各ドキュメントは相互に参照可能な構造

---
このドキュメント群により、生成AIを活用した効率的かつ高品質なAndroid開発プロセスを実現できます。