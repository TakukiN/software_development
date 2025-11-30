# .claude フォルダ - Claudeコンテキスト管理

## 概要
このフォルダは、Claude AIが効率的にプロジェクトを理解し、適切な支援を提供できるよう、必要な情報を構造化して管理します。

## フォルダ構成

### 現在の構成
```
.claude/
├── CLAUDE.md                    # ⭐ プロジェクト固有ルール（最重要）
├── README.md                    # 📖 このファイル
├── QUICK_START.md              # 🚀 クイックスタートガイド
└── context-priority.yml         # 📊 読み込み優先度設定
```

### プロジェクト全体の関連フォルダ
```
project-root/
├── .claude/                     # AI活用コンテキスト（このフォルダ）
├── 00-setup/claude/            # Claude活用ガイド
├── 01-requirements/            # 要件定義
├── 02-design/                  # UI/UXデザイン
├── 03-architecture/            # アーキテクチャ設計
├── 04-implementation/          # 実装
├── 05-testing/                 # テスト
├── 06-release/                 # リリース準備
├── 07-operations/              # 運用・保守
└── 99-common/                  # 共通リソース
```

## クイックスタート

### 1. Claudeへの初回指示
```
以下のドキュメントを読み込んでください：
- .claude/CLAUDE.md
- .claude/QUICK_START.md

これらに基づいて開発支援を行います。
```

### 2. タスク別の読み込み

#### 🆕 新機能開発
```
追加コンテキスト:
- 03-architecture/detailed/project-structure.md
- 99-common/naming-conventions/naming-conventions.md

タスク: [機能説明]
```

#### 🐛 バグ修正
```
追加コンテキスト:
- 07-operations/feedback/jira-bug-management-workflow.md

問題: [バグ内容]
エラーログ: [ログ]
```

#### 🎨 UI開発
```
追加コンテキスト:
- 02-design/（該当する画面仕様）
- 03-architecture/high-level/multi-device-documentation-structure.md

要件: [UI要件]
```

#### 🧪 テスト作成
```
追加コンテキスト:
- 05-testing/test-plans/ai-assisted-testing-matrix.md
- 05-testing/test-plans/ai-testing-prompt-templates.md

対象コード: [コード]
```

#### ♻️ リファクタリング
```
追加コンテキスト:
- 99-common/refactoring/refactoring-guide.md
- 99-common/refactoring/code-smell-detection.md

対象コード: [コード]
```

## ドキュメント更新時の注意

1. **CLAUDE.md** は常に最新に保つ
2. 更新日時を必ず記載
3. 矛盾する情報がないか確認
4. 不要な情報は99-common/へ移動

## 便利なコマンド

```bash
# 最近更新されたドキュメントを確認（プロジェクト全体）
find . -type f -name "*.md" -mtime -7 | grep -v node_modules

# ドキュメントサイズを確認
du -sh *-*/

# 特定のキーワードを検索（プロジェクト全体）
grep -r "独自SDK" --include="*.md" .

# .claudeフォルダ内のファイルを確認
ls -la .claude/

# プロセス別フォルダを確認
ls -d */ | grep -E "^[0-9]{2}-"
```

## メンテナンススケジュール

- 日次: CLAUDE.mdの確認
- 週次: プロジェクト固有情報の更新確認
- 月次: 全体構成の見直し
- 四半期: アーカイブ整理

## 関連ドキュメント

### Claude活用ガイド（00-setup/claude/）
- `claude-context-management.md` - コンテキスト管理の詳細
- `claude-effective-usage-guide.md` - 効率的な活用方法
- `claude-project-setup-guide.md` - プロジェクトセットアップ

### その他の重要ドキュメント
- `01-requirements/android-development-process.md` - 開発プロセス全体
- `05-testing/test-plans/ai-assisted-testing-matrix.md` - AI支援テスト
- `99-common/refactoring/refactoring-guide.md` - リファクタリング

---
最終更新: 2025-11-30