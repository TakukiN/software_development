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

## 命名チェックリスト

- [ ] 名前から機能が推測できるか
- [ ] プロジェクト内で一貫しているか
- [ ] 長すぎず、短すぎないか（2-4単語程度）
- [ ] 予約語や既存クラスと重複していないか
- [ ] typoがないか