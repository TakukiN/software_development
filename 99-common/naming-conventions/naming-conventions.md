# 命名規則ガイド

## 全般的なルール

- 英語を使用（日本語コメントは可）
- 明確で意味のある名前
- 略語は避ける（一般的なものを除く：URL、API等）
- 一貫性を保つ

## Kotlin/Java命名規則

### パッケージ名
```kotlin
// 形式: com.company.product.feature
com.example.myapp.data.repository
com.example.myapp.presentation.home
com.example.myapp.domain.usecase
```

### クラス・インターフェース
```kotlin
// クラス: PascalCase
class UserProfileActivity
class NetworkConnectionManager
data class UserEntity

// インターフェース: PascalCaseで"I"プレフィックスなし
interface UserRepository
interface ClickListener

// 実装クラス: インターフェース名 + Impl
class UserRepositoryImpl : UserRepository
```

### 関数・メソッド
```kotlin
// camelCase、動詞で始める
fun getUserData(): User
fun validateInput(text: String): Boolean
fun onClick(view: View)

// Boolean返却: is/has/canで始める
fun isValidEmail(email: String): Boolean
fun hasPermission(): Boolean
fun canProceed(): Boolean
```

### 変数・プロパティ
```kotlin
// camelCase
var userName: String
val maxRetryCount = 3
private var isLoading = false

// 定数: UPPER_SNAKE_CASE
const val API_TIMEOUT = 30
const val MAX_FILE_SIZE = 1024 * 1024

// Backing property: アンダースコアプレフィックス
private var _userData = MutableLiveData<User>()
val userData: LiveData<User> = _userData
```

### Enum
```kotlin
// PascalCase（クラス）、UPPER_SNAKE_CASE（値）
enum class OrderStatus {
    PENDING,
    PROCESSING,
    COMPLETED,
    CANCELLED
}
```

## XMLリソース命名

### レイアウトファイル
```xml
<!-- activity_機能名.xml -->
activity_login.xml
activity_user_profile.xml

<!-- fragment_機能名.xml -->
fragment_home.xml
fragment_settings.xml

<!-- item_リスト名_項目.xml -->
item_user_list.xml
item_product_card.xml

<!-- dialog_機能名.xml -->
dialog_confirm_delete.xml
```

### View ID
```xml
<!-- 種類_機能_説明 -->
<TextView android:id="@+id/tv_user_name" />
<Button android:id="@+id/btn_submit_order" />
<EditText android:id="@+id/et_email_input" />
<ImageView android:id="@+id/iv_profile_photo" />
<RecyclerView android:id="@+id/rv_product_list" />
```

### 文字列リソース
```xml
<!-- 画面名_要素_説明 -->
<string name="login_title">ログイン</string>
<string name="login_btn_submit">ログインする</string>
<string name="error_network_connection">ネットワーク接続エラー</string>
<string name="msg_loading">読み込み中...</string>
```

### 色・寸法
```xml
<!-- colors.xml -->
<color name="primary_blue">#2196F3</color>
<color name="text_primary">#212121</color>
<color name="bg_card">#FFFFFF</color>

<!-- dimens.xml -->
<dimen name="margin_small">8dp</dimen>
<dimen name="margin_medium">16dp</dimen>
<dimen name="text_size_title">20sp</dimen>
```

## ファイル名

### Kotlinファイル
```
// 単一クラス: クラス名と同じ
UserProfileActivity.kt
UserRepository.kt

// 複数クラス/拡張関数: 機能を表す名前
DateExtensions.kt
ViewUtils.kt
```

### 画像リソース
```
// ic_説明_状態.png (アイコン)
ic_menu.png
ic_close_pressed.png

// img_説明.png (画像)
img_logo.png
img_onboarding_1.png

// bg_説明.xml (背景)
bg_button_primary.xml
bg_card_shadow.xml
```

## データベース・API

### テーブル名
```sql
-- 複数形、snake_case
users
order_items
product_categories
```

### カラム名
```sql
-- snake_case
user_id
created_at
is_active
total_price
```

### APIエンドポイント
```
// RESTful、kebab-case
GET /api/users
POST /api/order-items
PUT /api/user-profiles/{id}
```

## テストコード

### テストクラス
```kotlin
// 対象クラス名 + Test
class UserRepositoryTest
class LoginViewModelTest

// UIテスト: 対象画面 + Test
class LoginActivityTest
```

### テストメソッド
```kotlin
// test + 条件 + 期待結果
@Test
fun testValidEmail_returnsTrue()

@Test
fun testEmptyPassword_showsError()

// Given-When-Then形式も可
@Test
fun givenValidCredentials_whenLogin_thenNavigateToHome()
```

## 独自端末向け追加規則

### カスタムSDK関連
```kotlin
// SDK: プレフィックスを統一
class CustomScannerManager
interface CustomScannerCallback

// 権限: CUSTOM_プレフィックス
<uses-permission android:name="com.company.permission.CUSTOM_SCANNER" />
```

### ハードウェア連携
```kotlin
// HW: ハードウェア種別を含める
class BarcodeReaderService
class NfcTagHandler
interface RfidReaderListener
```

## 開発プロセス別命名規則

### プロジェクト全体のディレクトリ構造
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

### P1: 開発環境セットアップ (00-setup/)
- **設定ファイル**: `{対象}-{内容}.{拡張子}` (例: `project-codestyle.xml`)
- **スクリプト**: `{動詞}-{対象}.sh` (例: `setup-dev-env.sh`)
- **ドキュメント**: `{内容}-GUIDE.md` (大文字、ハイフン区切り)

### P2: 要件定義・企画 (01-requirements/)
- **要件文書**: `{種別}-{番号}-{内容}.md` (例: `BRD-001-overview.md`)
- **ユーザーストーリー**: `US-{番号}-{機能}.md`
- **ユースケース**: `UC-{番号}-{シナリオ}.md`
- **非機能要件**: `NFR-{番号}-{項目}.md`

### P3: UI/UXデザイン (02-design/)
- **ワイヤーフレーム**: `WF-{番号}-{画面/フロー}.{拡張子}`
- **モックアップ**: `MU-{番号}-{画面名}.{拡張子}`
- **プロトタイプ**: `PT-{番号}-{内容}.{拡張子}`
- **デザイン仕様**: `SS-{番号}-{画面名}.md`
- **アセット**: `{種類}-{名前}-{サイズ}.{拡張子}` (例: `icon-menu-24dp.svg`)

### P4: アーキテクチャ設計 (03-architecture/)
- **設計文書**: `{レベル}-{番号}-{内容}.md` (例: `HLD-001-system-architecture.md`)
- **データベース**: `DB-{内容}-v{バージョン}.sql`
- **API仕様**: `api-spec-v{バージョン}.yaml`
- **ADR**: `ADR-{番号}-{決定内容}.md`

### P5: 実装 (04-implementation/)
- **ソースコード**: 標準のAndroid命名規則に従う
- **モジュール**: `feature-{機能名}` または `lib-{ライブラリ名}`
- **スクリプト**: `{動詞}-{対象}.sh`
- **ドキュメント**: `{内容}-{種類}.md` (大文字、ハイフン区切り)

### P6: テスト (05-testing/)
- **テスト計画**: `TP-{番号}-{種類}-plan.md`
- **テストケース**: `TC-{種別}-{番号}-{対象}.md`
  - U: Unit, I: Integration, UI: User Interface, E2E: End-to-End
- **テストレポート**: `TR-{日付}-{種類}.{拡張子}`
- **カバレッジ**: `coverage-report-{日付}.html`

### P7: リリース準備 (06-release/)
- **ビルド**: `app-{variant}-v{バージョン}.{拡張子}`
- **リリースノート**: `v{バージョン}-release-notes.md`
- **SBOM**: `sbom-v{バージョン}.json`
- **チェックリスト**: `{フェーズ}-checklist.md`

### P8: 運用・保守 (07-operations/)
- **分析レポート**: `{年}-{月}-{種類}.{拡張子}`
- **クラッシュレポート**: `CR-{日付}.md`
- **パッチ**: `v{バージョン}-hotfix.md`
- **運用文書**: `{内容}.md` (大文字、ハイフン区切り)

### 99: 共通リソース (99-common/)
- **テンプレート**: `{種類}-template.{拡張子}`
- **ガイドライン**: `{内容}-guidelines.md`
- **ナレッジ**: 内容に応じて柔軟に命名

## プロセス全体の命名原則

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

## 命名チェックリスト

- [ ] 名前から機能が推測できるか
- [ ] プロジェクト内で一貫しているか
- [ ] 長すぎず、短すぎないか（2-4単語程度）
- [ ] 予約語や既存クラスと重複していないか
- [ ] typoがないか
- [ ] プロセス別の命名規則に従っているか