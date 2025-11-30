# Claude用コンテキスト管理ガイド

## 概要

Claudeが効率的にAndroidアプリ開発を支援できるよう、必要なドキュメントを構造化して管理する方法を定義します。

## 1. ベースフォルダ構成

### 1.1 推奨ディレクトリ構造
```
.claude/                           # Claudeコンテキスト用ベースフォルダ
├── CLAUDE.md                     # プロジェクト固有の指示・ルール
├── README.md                     # このフォルダの使い方
├── context-priority.yml          # 読み込み優先度定義
│
├── 01-project-basics/            # プロジェクト基本情報（最優先）
│   ├── project-overview.md       # プロジェクト概要
│   ├── tech-stack.md            # 技術スタック
│   └── constraints.md           # 制約事項
│
├── 02-device-specific/          # 端末固有情報
│   ├── current-device.md        # 現在の対象端末
│   ├── device-model-a/          # Model A仕様
│   ├── device-model-b/          # Model B仕様
│   └── device-matrix.md         # 端末比較表
│
├── 03-architecture/             # アーキテクチャ・設計
│   ├── app-architecture.md      # アプリ構成
│   ├── coding-standards.md      # コーディング規約
│   └── naming-conventions.md    # 命名規則
│
├── 04-apis/                     # API・SDK情報
│   ├── custom-sdk-docs/         # 独自SDK
│   ├── api-endpoints.md         # APIエンドポイント
│   └── integration-guide.md     # 統合ガイド
│
├── 05-configurations/           # 設定情報
│   ├── app-config.json         # アプリ設定
│   ├── build-config.md         # ビルド設定
│   └── feature-flags.json      # 機能フラグ
│
├── 06-testing/                  # テスト関連
│   ├── test-strategy.md        # テスト戦略
│   └── test-accounts.md        # テストアカウント
│
├── 07-troubleshooting/          # トラブルシューティング
│   ├── common-errors.md        # よくあるエラー
│   └── debug-guide.md          # デバッグガイド
│
└── 99-archive/                  # アーカイブ（通常は読み込まない）
    └── deprecated/              # 非推奨ドキュメント
```

### 1.2 context-priority.yml
```yaml
# Claude読み込み優先度設定
version: "1.0"
updated: "2024-01-15"

# 読み込み優先度（高→低）
priority_levels:
  critical:  # 常に読み込む
    - "CLAUDE.md"
    - "01-project-basics/project-overview.md"
    - "02-device-specific/current-device.md"
    
  high:      # タスクに応じて読み込む
    - "03-architecture/coding-standards.md"
    - "04-apis/custom-sdk-docs/"
    
  medium:    # 必要時に読み込む
    - "05-configurations/"
    - "06-testing/"
    
  low:       # 参照時のみ
    - "07-troubleshooting/"
    
  archive:   # 通常読み込まない
    - "99-archive/"

# タスク別読み込みセット
task_contexts:
  new_feature:
    - "01-project-basics/"
    - "03-architecture/"
    - "04-apis/"
    
  bug_fix:
    - "07-troubleshooting/"
    - "06-testing/test-strategy.md"
    
  ui_development:
    - "03-architecture/app-architecture.md"
    - "02-device-specific/current-device.md"
```

## 2. CLAUDE.md ファイル

### 2.1 CLAUDE.md テンプレート
```markdown
# CLAUDE.md - Project-Specific Instructions

## プロジェクト情報
- プロジェクト名: [Android端末アプリ]
- 対象端末: [Model A]
- 対象OS: [Android 11]
- 開発環境: [Android Studio Arctic Fox]

## 開発ルール

### 必須事項
1. Kotlin優先（Javaは既存コードのみ）
2. MVVMアーキテクチャを厳守
3. 独自SDKは必ず初期化処理を行う
4. システム署名が必要な機能は明記する

### 禁止事項
1. ハードコードされた設定値
2. 同期的なネットワーク通信
3. 権限の無断追加
4. 未承認ライブラリの使用

## コーディング規約
- 関数は50行以内
- クラスは300行以内
- 日本語コメントOK
- TODOには必ずチケット番号を記載

## 独自SDK使用時の注意
```kotlin
// 必ず初期化
CustomSDK.initialize(context, deviceModel)

// エラーハンドリング必須
try {
    scanner.startScan()
} catch (e: ScannerException) {
    // エラー処理
}
```

## デバッグ方法
1. adb logcat でログ確認
2. 独自デバッグツール: CustomDebugger.launch()

## 更新履歴
- 2024-01-15: 初版作成
```

## 3. Claude への読み込ませ方

### 3.1 初回セットアップ時
```markdown
## Claudeへの指示例

以下のドキュメントを読み込んでプロジェクトコンテキストを理解してください：

1. 必須ドキュメント:
   - .claude/CLAUDE.md
   - .claude/01-project-basics/
   - .claude/02-device-specific/current-device.md

2. アーキテクチャ関連:
   - .claude/03-architecture/

3. API/SDK情報:
   - .claude/04-apis/custom-sdk-docs/

これらの内容に基づいて、Android端末アプリの開発を支援します。
```

### 3.2 タスク別の読み込み指示

#### 新機能開発時
```markdown
## 新機能開発のコンテキスト

以下を参照してください：
- .claude/CLAUDE.md（必須）
- .claude/03-architecture/（設計パターン）
- .claude/04-apis/（利用可能API）
- .claude/05-configurations/feature-flags.json（機能フラグ）

タスク: [具体的な機能要件をここに記載]
```

#### バグ修正時
```markdown
## バグ修正のコンテキスト

以下を参照してください：
- .claude/07-troubleshooting/common-errors.md
- .claude/06-testing/test-strategy.md
- .claude/04-apis/（該当API）

問題: [具体的なバグ内容]
```

### 3.3 効率的な読み込みのためのタグシステム

```markdown
## ドキュメント内のタグ例

<!-- @claude-priority: critical -->
# 重要な設定情報

<!-- @claude-context: scanner-feature -->
## スキャナー機能仕様

<!-- @claude-skip -->
## 詳細な実装メモ（Claudeは読み飛ばし可）
```

## 4. ドキュメント管理ルール

### 4.1 更新フロー
```mermaid
graph LR
    A[ドキュメント更新] --> B{影響範囲確認}
    B -->|Critical| C[CLAUDE.md更新]
    B -->|Feature| D[機能別ドキュメント更新]
    B -->|Config| E[設定ファイル更新]
    C --> F[context-priority.yml確認]
    D --> F
    E --> F
    F --> G[更新履歴記載]
```

### 4.2 ドキュメント品質チェックリスト
```markdown
## ドキュメント作成時の確認事項

- [ ] 明確で簡潔な記述
- [ ] コード例は実行可能
- [ ] 更新日時を記載
- [ ] 関連ドキュメントへのリンク
- [ ] Claudeが理解しやすい構造
- [ ] 不要な詳細は省略またはタグで制御
```

## 5. 実践的な使用例

### 5.1 プロジェクト開始時のテンプレート
```bash
# .claude フォルダの初期化スクリプト
#!/bin/bash

# ディレクトリ作成
mkdir -p .claude/{01-project-basics,02-device-specific,03-architecture,04-apis,05-configurations,06-testing,07-troubleshooting,99-archive}

# 必須ファイルのコピー
cp templates/CLAUDE.md .claude/
cp templates/context-priority.yml .claude/

# プロジェクト固有の設定
echo "current_device: model-a" > .claude/02-device-specific/current-device.md
```

### 5.2 VS Code / IDE 設定
```json
// .vscode/settings.json
{
  "files.exclude": {
    ".claude/99-archive": true
  },
  "files.associations": {
    "*.claude.md": "markdown"
  },
  "claude.contextFolders": [
    ".claude/01-project-basics",
    ".claude/02-device-specific",
    ".claude/03-architecture"
  ]
}
```

## 6. メンテナンス指針

### 6.1 定期レビュー
- 週次: CLAUDE.md の内容確認
- 月次: 全ドキュメントの整合性チェック
- 四半期: アーカイブ整理

### 6.2 バージョン管理
```bash
# .claudeフォルダもGit管理に含める
git add .claude/
git commit -m "Update Claude context: [更新内容]"

# タグ付け
git tag -a "claude-context-v1.0" -m "Initial Claude context setup"
```

## 7. トラブルシューティング

### 7.1 Claudeが正しく理解できない場合
1. CLAUDE.md が最新か確認
2. context-priority.yml の設定を確認
3. ドキュメント間の矛盾をチェック
4. 必要に応じて明示的に指示

### 7.2 コンテキストが大きすぎる場合
1. 優先度の見直し
2. アーカイブへの移動
3. タスク別セットの活用
4. 要約版の作成