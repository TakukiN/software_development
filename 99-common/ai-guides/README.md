# AI活用ガイド集

生成AI（Claude/ChatGPT等）を活用したAndroid開発のための包括的なガイドライン集です。

## 📁 フォルダ構成

```
ai-guides/
├── setup/              # AI環境セットアップ関連
├── operations/         # AI運用ガイドライン
├── prompt-templates.md # 統合版プロンプトテンプレート
└── README.md          # このファイル
```

## 📚 ドキュメント一覧

### 🔧 setup/ - AI環境セットアップ

1. **[ai-prerequisite-info.md](./setup/ai-prerequisite-info.md)**
   - AIに提供すべき事前情報の整備ガイド
   - デバイス情報、SDK情報、設定情報テンプレート

2. **[ai-development-environment-guide.md](./setup/ai-development-environment-guide.md)**
   - AI向け開発環境ドキュメント体系
   - 必要ドキュメント一覧と優先順位

3. **[claude-context-management.md](./setup/claude-context-management.md)**
   - Claudeコンテキスト管理ガイド
   - .claudeフォルダの活用方法

4. **[claude-effective-usage-guide.md](./setup/claude-effective-usage-guide.md)**
   - Claude効率的活用ガイド
   - ペルソナ設定テンプレート

5. **[claude-project-setup-guide.md](./setup/claude-project-setup-guide.md)**
   - 実プロジェクトでの読み込み戦略
   - タスク別コンテキスト設定

### 📋 operations/ - AI運用ガイドライン

1. **[ai-test-operations-guideline.md](./operations/ai-test-operations-guideline.md)**
   - AIテスト運用の基本方針
   - 必須ルールとワークフロー

2. **[ai-test-practical-guide.md](./operations/ai-test-practical-guide.md)**
   - 実践的な実装例とコードサンプル
   - 環境準備からROI測定まで

3. **[ai-test-security-compliance.md](./operations/ai-test-security-compliance.md)**
   - セキュリティ・コンプライアンス要件
   - 機密情報のマスキング方法

4. **[ai-test-raci-matrix.md](./operations/ai-test-raci-matrix.md)**
   - 業務分担図（RACI形式）
   - 5つの役割の責任分担

5. **[ai-test-workflow-visual.md](./operations/ai-test-workflow-visual.md)**
   - ビジュアルワークフロー
   - タイムラインと効果測定

6. **[ai-test-project-guide.md](./operations/ai-test-project-guide.md)**
   - プロジェクト配布用ガイド
   - トラブルシューティングとFAQ

7. **[android-team-ai-rules-slide.md](./operations/android-team-ai-rules-slide.md)**
   - 1枚スライドまとめ
   - 掲示・配布用

### 📝 [prompt-templates.md](./prompt-templates.md)
- **統合版プロンプトテンプレート集**
- 13カテゴリの実用的なテンプレート
- フォーマット別（通常/Notion/GitHub Wiki）の注記付き

## 🚀 使い方ガイド

### 初めてAIを使う方
1. `setup/` フォルダのドキュメントから開始
2. 特に `claude-effective-usage-guide.md` で基本を学習
3. `prompt-templates.md` でテンプレートを活用

### チームで導入する方
1. `operations/ai-test-operations-guideline.md` で基本方針を確認
2. `operations/ai-test-raci-matrix.md` で役割分担を明確化
3. `operations/android-team-ai-rules-slide.md` をチームに配布

### セキュリティが気になる方
1. `operations/ai-test-security-compliance.md` を必読
2. データ分類とマスキング方法を理解
3. 承認済みAIサービスのみ使用

## 📊 効果測定の目安

| 指標 | 期待効果 |
|------|---------|
| テスト作成時間 | 75%削減 |
| テストカバレッジ | +25pt向上 |
| バグ発見率 | +20pt向上 |

## 🔄 更新履歴

- 2025-11-30: フォルダ構造を再編成、ドキュメント統合
- 2025-11-30: 初版作成

---
**管理**: AIテスト推進チーム