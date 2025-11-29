# マルチデバイス・マルチOS対応ドキュメント管理体系

## 概要

複数のAndroid OSバージョンと独自端末モデルに対応するため、共通化できる部分と個別管理が必要な部分を明確に分離したドキュメント構成を定義します。

## ドキュメント階層構造

```
documentation/
├── common/                          # 全端末・全OS共通
│   ├── coding-standards/           # コーディング規約
│   ├── architecture/               # アーキテクチャパターン
│   ├── ui-design/                  # UIデザインガイド
│   ├── testing/                    # テスト戦略
│   └── best-practices/             # ベストプラクティス
│
├── android-version-specific/        # Android OSバージョン別
│   ├── android-10/                 # API 29
│   ├── android-11/                 # API 30
│   ├── android-12/                 # API 31
│   └── android-13/                 # API 33
│
├── device-specific/                 # 端末モデル別
│   ├── model-a/                    # 端末モデルA
│   ├── model-b/                    # 端末モデルB
│   └── model-c/                    # 端末モデルC
│
└── matrix/                          # OS×端末の組み合わせ
    ├── compatibility-matrix.md      # 互換性マトリクス
    └── feature-availability.md      # 機能利用可能性一覧
```

## 共通ドキュメント（common/）

### 1. 開発規約・標準
```markdown
common/
├── coding-standards/
│   ├── kotlin-style-guide.md       # Kotlinコーディング規約
│   ├── java-style-guide.md         # Javaコーディング規約
│   ├── naming-conventions.md       # 命名規則
│   └── code-review-checklist.md    # レビューチェックリスト
│
├── architecture/
│   ├── mvvm-pattern.md            # MVVMパターン実装
│   ├── clean-architecture.md      # クリーンアーキテクチャ
│   ├── dependency-injection.md    # DI（Hilt/Dagger）
│   └── modularization.md          # モジュール分割指針
│
└── ui-design/
    ├── design-system.md            # デザインシステム
    ├── common-components.md        # 共通UIコンポーネント
    ├── navigation-patterns.md      # 画面遷移パターン
    └── accessibility.md            # アクセシビリティ
```

### 2. 開発プロセス
```markdown
common/
├── development-process/
│   ├── git-workflow.md             # Gitワークフロー
│   ├── ci-cd-pipeline.md          # CI/CDパイプライン
│   ├── release-process.md         # リリースプロセス
│   └── documentation-guide.md      # ドキュメント作成ガイド
│
└── testing/
    ├── testing-strategy.md         # テスト戦略
    ├── unit-test-guide.md         # ユニットテスト
    ├── ui-test-guide.md           # UIテスト
    └── test-templates/            # テストテンプレート集
```

### 3. 基本API・ライブラリ使用法
```markdown
common/
└── libraries/
    ├── retrofit-guide.md          # Retrofit（通信）
    ├── room-database.md           # Room（DB）
    ├── coroutines-flow.md         # Kotlin Coroutines
    └── jetpack-compose.md         # Compose基礎
```

## Android OSバージョン別ドキュメント

### 構成例（android-12/）
```markdown
android-version-specific/android-12/
├── api-changes.md                  # API変更点
├── new-features.md                 # 新機能
├── deprecated-apis.md              # 非推奨API
├── permission-changes.md           # 権限変更
├── migration-guide.md              # 移行ガイド
└── compatibility-notes.md          # 互換性注意事項
```

### 含むべき内容
- バージョン固有の権限モデル
- 新しいAPIの使用方法
- 非推奨APIの代替方法
- UI/UXの変更点
- セキュリティ強化項目
- パフォーマンス最適化

## 端末モデル別ドキュメント

### 構成例（model-a/）
```markdown
device-specific/model-a/
├── hardware-specs.md               # ハードウェア仕様
├── custom-features/                # 独自機能
│   ├── barcode-scanner.md         # バーコードスキャナー
│   ├── nfc-reader.md              # NFCリーダー
│   └── custom-buttons.md          # カスタムボタン
├── sdk-documentation/              # 独自SDK
│   ├── sdk-overview.md            # SDK概要
│   ├── api-reference.md           # APIリファレンス
│   ├── sample-code/               # サンプルコード
│   └── troubleshooting.md         # トラブルシューティング
├── system-apps/                    # プリインストールアプリ
│   ├── app-list.md                # アプリ一覧
│   └── integration-guide.md       # 連携方法
└── limitations.md                  # 制限事項
```

### 含むべき内容
- ハードウェア固有機能のAPI
- カスタムSDKの使用方法
- システム署名要件
- プリインストールアプリとの連携
- デバイス固有の制限事項
- パフォーマンス特性

## OS×端末マトリクス管理

### 互換性マトリクス（compatibility-matrix.md）
```markdown
| 機能/API | Model A + OS10 | Model A + OS11 | Model B + OS10 | Model B + OS11 |
|----------|----------------|----------------|----------------|----------------|
| Scanner  | SDK v1.0       | SDK v1.1       | SDK v2.0       | SDK v2.1       |
| NFC      | ✓              | ✓              | ✓ (制限あり)    | ✓              |
| Camera2  | ✓              | ✓              | ×              | ✓              |
```

### 機能利用可能性（feature-availability.md）
```markdown
## バーコードスキャン機能
- Model A: 全OSバージョンで利用可能
- Model B: OS11以降で高速スキャンモード対応
- Model C: 利用不可（ハードウェアなし）

## NFC機能
- Model A + OS10: 基本機能のみ
- Model A + OS11: Felica対応追加
- Model B: 全バージョンで制限付き
```

## ドキュメント管理ルール

### 1. バージョン管理
```yaml
# 各ドキュメントのヘッダー
---
title: "バーコードスキャナーAPI"
version: "2.1.0"
os_versions: ["10", "11", "12"]
device_models: ["model-a", "model-b"]
last_updated: "2024-01-15"
author: "開発チーム"
---
```

### 2. 更新ポリシー
- **共通ドキュメント**: 四半期ごとにレビュー
- **OSバージョン別**: 新OS対応時に作成
- **端末モデル別**: 新端末リリース時に作成
- **マトリクス**: 月次で更新確認

### 3. 参照ルール
```markdown
<!-- 共通ドキュメントから個別への参照 -->
詳細は[端末別実装](../device-specific/model-a/scanner.md)を参照

<!-- 個別から共通への参照 -->
基本的な実装は[共通ガイド](../common/scanner-basics.md)に従う
```

## 生成AI向け使用方法

### プロンプト例
```markdown
以下のドキュメントを参照してください：
- 共通: common/coding-standards/kotlin-style-guide.md
- OS固有: android-version-specific/android-11/api-changes.md
- 端末固有: device-specific/model-a/sdk-documentation/
- 互換性: matrix/compatibility-matrix.md

Model AのAndroid 11端末向けに、バーコードスキャン機能を実装してください。
```

### コンテキスト提供順序
1. 共通ドキュメント（基本）
2. 対象OSバージョンのドキュメント
3. 対象端末モデルのドキュメント
4. OS×端末の組み合わせ固有情報

## チェックリスト

### 新規端末追加時
- [ ] device-specific/に端末フォルダ作成
- [ ] ハードウェア仕様書作成
- [ ] 独自SDK文書化
- [ ] サンプルコード追加
- [ ] 互換性マトリクス更新

### 新OSバージョン対応時
- [ ] android-version-specific/にOSフォルダ作成
- [ ] API変更点文書化
- [ ] 移行ガイド作成
- [ ] 各端末での動作確認
- [ ] 互換性マトリクス更新