# 生成AI活用ソフトウェア開発プロセス ドキュメント一覧

## 📚 カテゴリ別ドキュメント構成

### 1. 🎯 プロジェクト基盤・開発プロセス

#### 1.1 開発プロセス定義
- [`android-development-process.md`](./android-development-process.md)
  - Android端末アプリ開発の標準プロセス（P1〜P8）
  - 各プロセスの前提条件と成果物
  - プロセス間の関連性

- [`android-terms.md`](./android-terms.md)
  - Android開発用語集
  - 開発環境、デザイン、アーキテクチャ用語の解説
  - 公式ドキュメントへのリンク集

#### 1.2 マルチデバイス対応
- [`multi-device-documentation-structure.md`](./multi-device-documentation-structure.md)
  - 複数OS/端末対応のドキュメント階層構造
  - 互換性マトリクス管理
  - OS×端末の組み合わせ管理

- [`document-separation-criteria.md`](./document-separation-criteria.md)
  - 共通/個別ドキュメントの分離基準
  - 判断フローチャート
  - メンテナンス指針

### 2. 🤖 AI活用・Claude連携

#### 2.1 AI開発環境
- [`ai-prerequisite-info.md`](./ai-prerequisite-info.md)
  - 生成AI向け事前情報整備ガイド
  - デバイス情報、SDK情報、設定情報テンプレート
  - ビジネスドメイン情報、端末設定情報

- [`ai-development-environment-guide.md`](./ai-development-environment-guide.md)
  - 生成AI向け開発環境ドキュメント体系
  - 必要ドキュメント一覧と優先順位
  - ドキュメント管理方針

#### 2.2 Claude活用ガイド
- [`claude-context-management.md`](./claude-context-management.md)
  - Claudeコンテキスト管理の包括的ガイド
  - ベースフォルダ構成（.claude/）
  - 読み込み優先度とタスク別コンテキスト

- [`claude-effective-usage-guide.md`](./claude-effective-usage-guide.md)
  - Claude効率的活用ガイド
  - ペルソナ設定テンプレート
  - テストから始める段階的導入戦略
  - 効果的な質問テクニック

#### 2.3 .claudeフォルダ
- [`.claude/README.md`](./.claude/README.md)
  - .claudeフォルダの使い方
  - クイックスタートガイド

- [`.claude/CLAUDE.md`](./.claude/CLAUDE.md)
  - プロジェクト固有指示書（最重要）
  - 必須ルール、コーディング規約
  - デバイス固有の注意事項

- [`.claude/context-priority.yml`](./.claude/context-priority.yml)
  - 読み込み優先度設定
  - タスク別・端末別コンテキスト定義

### 3. 👥 チーム開発・知識継承

#### 3.1 チーム運営
- [`ai-development-team-structure.md`](./ai-development-team-structure.md)
  - ベテラン1名・若手3名のチーム構成
  - 役割分担と成長フェーズ
  - 実践フィードバックループ

- [`meeting-formats.md`](./meeting-formats.md)
  - 週次MTG進行フォーマット
  - 計画会議・成果共有会議の詳細
  - 効果的なMTG運営のコツ

#### 3.2 技術継承
- [`veteran-knowledge-transfer-guide.md`](./veteran-knowledge-transfer-guide.md)
  - ベテラン知見の体系化方法
  - 12週間の段階的な書き出し手順
  - AIを活用した知識継承

- [`veteran-knowledge-templates.md`](./veteran-knowledge-templates.md)
  - 問題解決アプローチテンプレート
  - エラーパターン、設計判断基準
  - レビュー観点、トラブルシューティング

- [`knowledge-transfer-workflow.md`](./knowledge-transfer-workflow.md)
  - 5段階の技術継承ワークフロー
  - 若手の成長測定とKPI
  - 継続的改善サイクル

### 4. 📋 プロジェクト管理

#### 4.1 構成管理
- [`project-structure.md`](./project-structure.md)
  - 標準プロジェクト構造
  - ディレクトリ構成と役割
  - マルチモジュール構成

- [`naming-conventions.md`](./naming-conventions.md)
  - Kotlin/Java命名規則
  - XMLリソース、データベース命名
  - ファイル名、テストコード命名

- [`custom-configuration-management.md`](./custom-configuration-management.md)
  - 独自設定の階層管理システム
  - 設定ファイルフォーマット
  - マイグレーション管理

#### 4.2 既存資産管理
- [`existing-app-specification-template.md`](./existing-app-specification-template.md)
  - 既存アプリ機能仕様書テンプレート
  - アーキテクチャ、機能一覧、外部連携
  - 拡張ポイント、既知の問題

- [`submodule-integration-guide.md`](./submodule-integration-guide.md)
  - Submodule統合ガイド
  - 追加手順、更新管理
  - CI/CD設定、トラブルシューティング

### 5. ⚖️ 法務・コンプライアンス

- [`legal-compliance-guide.md`](./legal-compliance-guide.md)
  - 特許調査プロセス
  - ライセンス管理フロー
  - SBOM作成・管理
  - セキュリティ脆弱性確認
  - AI生成コードの法務チェック

- [`team-compliance-workflow.md`](./team-compliance-workflow.md)
  - チームでのコンプライアンス実施
  - 開発フェーズごとの確認手順
  - エスカレーションフロー
  - 自動化ツールの設定

### 6. 🐛 品質管理・テスト

#### 6.1 不具合管理
- [`jira-bug-management-workflow.md`](./jira-bug-management-workflow.md)
  - JIRA起票プロセスとテンプレート
  - 優先度判定マトリクス
  - AI活用による効率的な不具合対応
  - バグ分析とナレッジ蓄積

#### 6.2 テスト戦略
- [`android-automated-testing-guide.md`](./android-automated-testing-guide.md)
  - Android自動テストの種類と特徴
  - 単体、UI、統合、E2Eテスト
  - 独自端末向け特殊テスト
  - CI/CDでの実行設定

- [`ai-unit-test-creation-guide.md`](./ai-unit-test-creation-guide.md)
  - Claude活用による効率的なテスト作成
  - AI生成テストのレビューチェックリスト
  - 品質保証プロセス
  - 効果測定とメトリクス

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

- 総ドキュメント数: 26ファイル
- カテゴリ数: 6
- 総文字数: 約20万字（推定）
- 最終更新: 2024-01-15

---
このドキュメント群により、生成AIを活用した効率的かつ高品質なAndroid開発プロセスを実現できます。