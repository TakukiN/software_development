# 既存アプリ機能仕様書テンプレート

## 概要

生成AIが既存アプリの機能を理解し、適切に拡張・連携できるようにするための仕様書テンプレートです。

## 1. アプリ基本情報

```yaml
app_name: [アプリ名]
package_name: [com.example.app]
version: [1.0.0]
min_sdk_version: [21]
target_sdk_version: [33]
app_type: [通常アプリ/システムアプリ]
signature: [通常署名/システム署名]
last_updated: [2024-01-15]
```

## 2. アプリ概要

### 2.1 目的・用途
```markdown
## アプリの目的
[このアプリが解決する課題や提供する価値]

## 主要ユーザー
- ユーザータイプ1: [説明]
- ユーザータイプ2: [説明]

## 利用シーン
- シーン1: [いつ、どこで、どのように使用]
- シーン2: [いつ、どこで、どのように使用]
```

### 2.2 アーキテクチャ概要
```markdown
## 採用アーキテクチャ
- パターン: [MVVM/MVP/MVI等]
- DI: [Hilt/Dagger/Manual等]
- 非同期処理: [Coroutines/RxJava等]

## モジュール構成
- app: メインモジュール
- core: 共通機能
- feature-xxx: 機能別モジュール

## 主要ライブラリ
| ライブラリ | バージョン | 用途 |
|-----------|-----------|------|
| Retrofit | 2.9.0 | API通信 |
| Room | 2.5.0 | ローカルDB |
```

## 3. 機能一覧

### 3.1 機能マトリクス
```markdown
| 機能ID | 機能名 | 概要 | 優先度 | 状態 |
|--------|--------|------|--------|------|
| F001 | ログイン | ユーザー認証 | 高 | 実装済 |
| F002 | データ同期 | サーバーとの同期 | 高 | 実装済 |
| F003 | オフライン | オフライン動作 | 中 | 部分実装 |
```

### 3.2 機能詳細テンプレート
```markdown
## 機能ID: F001 - ログイン機能

### 概要
ユーザー認証を行い、アプリへのアクセスを制御する

### 画面構成
- LoginActivity: ログイン画面
- LoginViewModel: ログインロジック
- UserRepository: 認証処理

### API連携
- エンドポイント: POST /api/v1/auth/login
- リクエスト:
  ```json
  {
    "username": "string",
    "password": "string"
  }
  ```
- レスポンス:
  ```json
  {
    "token": "string",
    "user_id": "string",
    "expires_at": "timestamp"
  }
  ```

### データ保存
- SharedPreferences: auth_token, user_id
- Room DB: user_profileテーブル

### エラーハンドリング
- ネットワークエラー: 再試行ダイアログ表示
- 認証エラー: エラーメッセージ表示
- タイムアウト: 30秒

### セキュリティ
- パスワード: 暗号化して送信
- トークン: Encrypted SharedPreferencesに保存
```

## 4. 画面遷移

### 4.1 画面一覧
```markdown
| 画面ID | 画面名 | Activity/Fragment | 説明 |
|--------|--------|------------------|------|
| S001 | スプラッシュ | SplashActivity | 起動画面 |
| S002 | ログイン | LoginActivity | 認証画面 |
| S003 | ホーム | HomeFragment | メイン画面 |
```

### 4.2 画面遷移図
```mermaid
graph LR
    A[スプラッシュ] -->|認証済| B[ホーム]
    A -->|未認証| C[ログイン]
    C -->|成功| B
    B -->|ログアウト| C
```

## 5. データモデル

### 5.1 主要エンティティ
```kotlin
// User.kt
data class User(
    val id: String,
    val name: String,
    val email: String,
    val role: UserRole,
    val createdAt: Long
)

// UserRole.kt
enum class UserRole {
    ADMIN, USER, GUEST
}
```

### 5.2 データベーススキーマ
```sql
-- user_profile table
CREATE TABLE user_profile (
    id TEXT PRIMARY KEY,
    name TEXT NOT NULL,
    email TEXT UNIQUE NOT NULL,
    role TEXT NOT NULL,
    created_at INTEGER NOT NULL
);
```

## 6. 外部連携

### 6.1 Intent連携（他アプリから呼び出し）
```xml
<!-- 受信可能なIntent -->
<intent-filter>
    <action android:name="com.example.ACTION_OPEN_DETAIL" />
    <category android:name="android.intent.category.DEFAULT" />
    <data android:scheme="myapp" android:host="detail" />
</intent-filter>
```

```kotlin
// Intent処理例
class DetailActivity : AppCompatActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        
        intent?.data?.let { uri ->
            val itemId = uri.getQueryParameter("id")
            // 詳細画面を表示
        }
    }
}
```

### 6.2 ContentProvider
```kotlin
// 公開データのURI
content://com.example.app.provider/items
content://com.example.app.provider/items/[id]

// 利用可能な操作
- query(): データ検索
- insert(): 新規追加（要権限）
- update(): 更新（要権限）
- delete(): 削除（要権限）
```

### 6.3 Broadcast
```kotlin
// 送信するBroadcast
action: "com.example.app.DATA_UPDATED"
extras: 
  - "updated_count": Int
  - "timestamp": Long

// 受信するBroadcast
action: "android.intent.action.BOOT_COMPLETED"
action: "android.net.conn.CONNECTIVITY_CHANGE"
```

## 7. 権限・セキュリティ

### 7.1 使用権限
```xml
<!-- 通常権限 -->
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />

<!-- 危険権限 -->
<uses-permission android:name="android.permission.CAMERA" />
<uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE" />

<!-- カスタム権限 -->
<uses-permission android:name="com.example.permission.ACCESS_SECURE_DATA" />
```

### 7.2 権限定義（他アプリ向け）
```xml
<permission
    android:name="com.example.app.permission.READ_DATA"
    android:label="@string/permission_read_data"
    android:protectionLevel="normal" />
```

## 8. 設定・カスタマイズ

### 8.1 アプリ設定
```kotlin
// 設定項目
object AppSettings {
    const val KEY_THEME = "app_theme" // dark/light/auto
    const val KEY_SYNC_INTERVAL = "sync_interval" // minutes
    const val KEY_CACHE_SIZE = "cache_size" // MB
    const val KEY_DEBUG_MODE = "debug_mode" // boolean
}
```

### 8.2 ビルドバリアント
```gradle
productFlavors {
    production {
        buildConfigField "String", "API_URL", '"https://api.example.com"'
    }
    development {
        buildConfigField "String", "API_URL", '"https://dev-api.example.com"'
    }
}
```

## 9. テスト情報

### 9.1 テストアカウント
```markdown
| 環境 | ユーザー名 | パスワード | 権限 |
|------|-----------|-----------|------|
| 開発 | test_user | test123 | USER |
| 開発 | test_admin | admin123 | ADMIN |
```

### 9.2 テストデータ
```markdown
- サンプルデータ: assets/sample_data.json
- モックAPI: MockWebServerで提供
- テストDB: test_database.db
```

## 10. 既知の問題・制限事項

### 10.1 既知のバグ
```markdown
| ID | 内容 | 影響範囲 | 回避策 |
|----|------|---------|--------|
| B001 | 大量データ時に遅延 | リスト表示 | ページング実装予定 |
```

### 10.2 制限事項
```markdown
- オフライン時は参照のみ可能
- 画像アップロードは10MBまで
- 同時ログインは3端末まで
```

## 11. 拡張ポイント

### 11.1 プラグイン機構
```kotlin
interface PluginInterface {
    fun getName(): String
    fun getVersion(): String
    fun execute(context: Context, params: Bundle): Bundle
}
```

### 11.2 カスタマイズ可能箇所
```markdown
- テーマ: styles.xmlでカスタマイズ可能
- メニュー: menu_config.jsonで設定
- 機能フラグ: feature_flags.jsonで制御
```

## 生成AI向け利用ガイド

### このドキュメントの使い方
1. 新機能追加時は「4.機能一覧」を更新
2. API連携時は「6.外部連携」を参照
3. 拡張開発時は「11.拡張ポイント」を確認

### 注意事項
- 既存コードとの整合性を保つ
- アーキテクチャパターンに従う
- 権限の追加は最小限に