# 生成AI向け開発環境ドキュメント体系

## 概要

生成AIが効率的にAndroidアプリを開発できるよう、必要なドキュメント群を定義します。各ドキュメントは生成AIに明確な指針を提供し、高品質なコード生成を支援します。

## 必要なドキュメント一覧

### 1. プロジェクト構造・基盤情報
- `project-structure.md` - プロジェクト構成と各ディレクトリの役割
- `naming-conventions.md` - ファイル名、変数名、クラス名の命名規則
- `dependencies.md` - 使用ライブラリとバージョン管理方針
- `gradle-config.md` - Gradle設定とビルド構成

### 2. コーディング規約
- `coding-standards.md` - 言語別コーディング規約（Kotlin/Java）
- `architecture-patterns.md` - 採用するアーキテクチャパターンと実装例
- `best-practices.md` - ベストプラクティス集
- `anti-patterns.md` - 避けるべきアンチパターン

### 3. UI/UX設計
- `ui-components.md` - 再利用可能UIコンポーネントカタログ
- `design-system.md` - デザインシステム（色、フォント、間隔）
- `navigation-patterns.md` - 画面遷移パターン
- `accessibility-guide.md` - アクセシビリティ対応方法

### 4. データ・通信
- `data-models.md` - データモデル定義と変換ルール
- `api-integration.md` - API連携方法とエラーハンドリング
- `database-schema.md` - データベース設計とマイグレーション
- `offline-strategy.md` - オフライン対応戦略

### 5. テスト・品質保証
- `testing-strategy.md` - テスト方針と自動化戦略
- `test-templates.md` - テストコードのテンプレート
- `ci-cd-pipeline.md` - CI/CDパイプライン設定
- `quality-checklist.md` - 品質チェックリスト

### 6. セキュリティ・権限
- `security-guidelines.md` - セキュリティ実装ガイドライン
- `permission-handling.md` - 権限管理とリクエスト方法
- `data-protection.md` - データ保護と暗号化
- `auth-patterns.md` - 認証・認可パターン

### 7. エラー・デバッグ
- `error-patterns.md` - よくあるエラーと解決方法
- `logging-guide.md` - ログ出力規則とデバッグ方法
- `crash-handling.md` - クラッシュ対応とレポート収集
- `debugging-tools.md` - デバッグツールの使用方法

### 8. パフォーマンス
- `performance-metrics.md` - パフォーマンス基準値
- `optimization-guide.md` - 最適化テクニック集
- `memory-management.md` - メモリ管理ガイドライン
- `battery-optimization.md` - バッテリー消費最適化

### 9. リリース・運用
- `release-process.md` - リリースプロセスとチェックリスト
- `versioning-strategy.md` - バージョニング戦略
- `update-strategy.md` - アップデート配信方法
- `monitoring-setup.md` - 監視・分析設定

### 10. 独自端末対応
- `device-specific-features.md` - 独自機能の実装方法
- `hardware-integration.md` - ハードウェア連携ガイド
- `custom-sdk-usage.md` - 独自SDK使用方法
- `system-app-guide.md` - システムアプリ開発ガイド

## ドキュメント作成優先順位

### 高優先度（必須）
1. `project-structure.md`
2. `naming-conventions.md`
3. `coding-standards.md`
4. `testing-strategy.md`
5. `error-patterns.md`

### 中優先度（推奨）
6. `api-integration.md`
7. `ui-components.md`
8. `security-guidelines.md`
9. `custom-sdk-usage.md`
10. `ci-cd-pipeline.md`

### 低優先度（オプション）
- その他のドキュメント（必要に応じて作成）

## ドキュメント管理方針

### 更新ルール
- 各ドキュメントにバージョンと最終更新日を記載
- 重要な変更はCHANGELOG.mdに記録
- 定期的なレビューと更新（四半期ごと）

### フォーマット統一
- Markdown形式で統一
- コード例は実行可能な完全なサンプル
- 図表はMermaidで記述（可能な限り）

### 生成AI向け最適化
- 明確で簡潔な説明
- 具体的なコード例
- Do/Don'tの明示
- エラーケースと対処法

## 使用方法

1. 生成AIにプロジェクトのコンテキストとして提供
2. タスクに応じて関連ドキュメントを参照
3. 生成されたコードがドキュメントに準拠しているか確認
4. フィードバックをドキュメントに反映