# CLAUDE.md - プロジェクト固有指示書

## 🎯 プロジェクト概要
- **プロジェクト名**: 独自Android端末向けアプリ開発
- **対象端末**: Model A (詳細は02-device-specific参照)  
- **対象OS**: Android 11 (API Level 30)
- **開発言語**: Kotlin (Java は既存コードのメンテナンスのみ)
- **最終更新**: 2024-01-15

## ⚡ 最重要ルール

### ✅ 必須事項
1. **独自SDK使用時は必ず初期化処理を実装**
   ```kotlin
   // アプリ起動時に必須
   CustomSDK.initialize(context, BuildConfig.DEVICE_MODEL)
   ```

2. **システム署名が必要な機能は明示的に記載**
   ```kotlin
   // ⚠️ システム署名必須
   SystemManager.requestPrivilegedAccess()
   ```

3. **エラーハンドリングを徹底**
   ```kotlin
   try {
       // 独自機能の呼び出し
   } catch (e: CustomException) {
       Logger.e("Error: ${e.message}")
       // ユーザーへのフィードバック
   }
   ```

### ❌ 禁止事項
1. ハードコードされた設定値（必ず設定ファイルから読む）
2. メインスレッドでのネットワーク通信
3. 承認なしでの新規権限追加
4. 標準でないライブラリの無断使用

## 🏗️ アーキテクチャルール

### MVVMパターン厳守
```
View (Activity/Fragment/Composable)
  ↓↑ 監視
ViewModel (ビジネスロジック)
  ↓↑
Repository (データアクセス抽象化)
  ↓↑
DataSource (API/DB/Cache)
```

### プロジェクトディレクトリ構成
```
project-root/
├── 00-setup/         # 開発環境セットアップ
├── 01-requirements/  # 要件定義・企画
├── 02-design/        # UI/UXデザイン
├── 03-architecture/  # アーキテクチャ設計
├── 04-implementation/# 実装
├── 05-testing/       # テスト
├── 06-release/       # リリース準備
├── 07-operations/    # 運用・保守
├── 99-common/        # 共通リソース
└── .claude/          # AI活用コンテキスト
```

### アプリケーションコード構成
```
com.company.app/
├── data/           # Repository, DataSource
├── domain/         # UseCase, Model  
├── presentation/   # ViewModel, UI
└── di/            # Dependency Injection
```

## 📝 コーディング規約

### 命名規則
- クラス: PascalCase（例: `UserProfileActivity`）
- 関数: camelCase（例: `getUserData()`）
- 定数: UPPER_SNAKE_CASE（例: `MAX_RETRY_COUNT`）
- XMLリソースID: snake_case（例: `btn_submit`）

### コードスタイル
- 関数は50行以内
- クラスは300行以内  
- インデント: スペース4つ
- 日本語コメントOK（ただし関数名は英語）

### コメント規則
```kotlin
/**
 * ユーザー情報を取得する
 * @param userId ユーザーID
 * @return ユーザー情報（見つからない場合はnull）
 */
fun getUserInfo(userId: String): User?

// TODO: [TICKET-123] キャッシュ機能を追加
```

## 🔧 デバイス固有の注意事項

### スキャナー機能
```kotlin
// Model A のスキャナーは初期化が必要
Scanner.init(ScannerConfig.MODEL_A_2D)

// 連続スキャンモードの制限
Scanner.setContinuousMode(false) // Model Aは非対応
```

### NFC機能
```kotlin
// Model AのNFC制限事項
// - Felica非対応
// - Read/Writeモードのみ
```

## 🧪 テスト要件

### 必須テスト
1. 単体テスト: ViewModel, Repository, UseCase
2. UIテスト: 主要画面遷移
3. 統合テスト: API連携、DB操作

### テスト実行
```bash
# ユニットテスト
./gradlew test

# UIテスト（実機接続必要）
./gradlew connectedAndroidTest
```

## 🚀 ビルド・デプロイ

### ビルドバリアント
- **debug**: 開発環境API、ログ出力あり
- **release**: 本番環境API、ProGuard有効

### 署名設定
```gradle
// システムアプリの場合
signingConfigs {
    system {
        storeFile file("../keys/system.keystore")
        // 詳細は05-configurations参照
    }
}
```

## 📊 パフォーマンス基準

- アプリ起動: 3秒以内
- 画面遷移: 300ms以内
- API応答: タイムアウト30秒
- メモリ使用量: 200MB以下

## 🆘 困ったときは

1. **ビルドエラー**: .claude/07-troubleshooting/build-errors.md
2. **実行時エラー**: .claude/07-troubleshooting/runtime-errors.md
3. **デバイス固有問題**: .claude/02-device-specific/
4. **プロセスガイド**: 各プロセスフォルダ（00-setup/～07-operations/）を参照

## 📝 このファイルの更新履歴

- 2024-01-15: 初版作成
- 2025-11-30: プロジェクトディレクトリ構成を追加、フォルダ名を99-common/に修正
- [更新時は日付と内容を記載]

---
⚠️ **重要**: このファイルは常に最新に保ってください。プロジェクトルールの変更時は必ず更新すること。