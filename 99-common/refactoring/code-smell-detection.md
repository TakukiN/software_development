# コードスメル検出ガイド - Android アプリ開発

## 概要

コードスメルとは、より深刻な問題を示唆する可能性のあるコードの兆候です。このガイドではAndroid開発でよく見られるコードスメルとその検出方法を解説します。

## 主要なコードスメル

### 1. 長大なメソッド (Long Method)

#### 検出基準
- メソッドが30行を超える
- 複数の責任を持っている
- コメントで区切られたセクションがある

#### 例
```kotlin
// ❌ Bad: 長すぎるメソッド
fun processOrder(order: Order) {
    // 在庫確認
    val inventory = inventoryService.getInventory()
    for (item in order.items) {
        val stock = inventory.find { it.id == item.productId }
        if (stock == null || stock.quantity < item.quantity) {
            throw InsufficientStockException()
        }
    }
    
    // 価格計算
    var totalPrice = 0.0
    for (item in order.items) {
        val product = productService.getProduct(item.productId)
        totalPrice += product.price * item.quantity
    }
    
    // 割引適用
    if (order.couponCode != null) {
        val coupon = couponService.getCoupon(order.couponCode)
        if (coupon.isValid()) {
            totalPrice *= (1 - coupon.discountRate)
        }
    }
    
    // 注文保存
    order.totalPrice = totalPrice
    orderRepository.save(order)
    
    // 通知送信
    notificationService.sendOrderConfirmation(order)
    emailService.sendInvoice(order)
}
```

#### リファクタリング後
```kotlin
// ✅ Good: 責任を分割
fun processOrder(order: Order) {
    validateInventory(order)
    val totalPrice = calculateTotalPrice(order)
    val finalPrice = applyDiscounts(order, totalPrice)
    saveOrder(order, finalPrice)
    sendNotifications(order)
}

private fun validateInventory(order: Order) {
    val insufficientItems = order.items.filter { !hasEnoughStock(it) }
    if (insufficientItems.isNotEmpty()) {
        throw InsufficientStockException(insufficientItems)
    }
}

private fun calculateTotalPrice(order: Order): Double {
    return order.items.sumOf { item ->
        productService.getProduct(item.productId).price * item.quantity
    }
}
```

### 2. 巨大クラス (Large Class)

#### 検出基準
- クラスが300行を超える
- 20個以上のメソッドがある
- 10個以上のフィールドがある
- 複数の責任を持っている

#### 例
```kotlin
// ❌ Bad: 責任が多すぎるActivity
class UserProfileActivity : AppCompatActivity() {
    // UI要素
    private lateinit var nameTextView: TextView
    private lateinit var emailTextView: TextView
    private lateinit var profileImageView: ImageView
    // ... 20個以上のView
    
    // データ
    private var userId: String? = null
    private var userProfile: UserProfile? = null
    private var posts: List<Post> = emptyList()
    
    // ネットワーク
    private val apiClient = ApiClient()
    private var currentRequest: Call<*>? = null
    
    // 権限
    private val CAMERA_PERMISSION = 100
    private val STORAGE_PERMISSION = 101
    
    // Analytics
    private val analytics = FirebaseAnalytics.getInstance(this)
    
    override fun onCreate(savedInstanceState: Bundle?) {
        // 100行以上の初期化処理
    }
    
    // UI更新メソッド群
    private fun updateName() { }
    private fun updateEmail() { }
    private fun updateProfileImage() { }
    // ... 多数のメソッド
    
    // ネットワーク処理
    private fun loadUserProfile() { }
    private fun loadUserPosts() { }
    private fun updateProfile() { }
    
    // 権限処理
    private fun requestCameraPermission() { }
    private fun handlePermissionResult() { }
    
    // Analytics
    private fun trackScreenView() { }
    private fun trackButtonClick() { }
}
```

#### リファクタリング後
```kotlin
// ✅ Good: 責任を分離
@AndroidEntryPoint
class UserProfileActivity : AppCompatActivity() {
    
    private val viewModel: UserProfileViewModel by viewModels()
    private lateinit var binding: ActivityUserProfileBinding
    
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        binding = ActivityUserProfileBinding.inflate(layoutInflater)
        setContentView(binding.root)
        
        setupObservers()
        viewModel.loadUserProfile(getUserId())
    }
    
    private fun setupObservers() {
        viewModel.userProfile.observe(this) { profile ->
            binding.profile = profile
        }
    }
}

@HiltViewModel
class UserProfileViewModel @Inject constructor(
    private val userRepository: UserRepository,
    private val analyticsTracker: AnalyticsTracker
) : ViewModel() {
    // ViewModelにビジネスロジックを移動
}
```

### 3. 重複コード (Duplicated Code)

#### 検出基準
- 同じロジックが3箇所以上に存在
- コピー&ペーストの痕跡
- わずかな違いしかない類似メソッド

#### 例
```kotlin
// ❌ Bad: 重複したバリデーションロジック
class LoginActivity : AppCompatActivity() {
    private fun validateEmail(email: String): Boolean {
        if (email.isEmpty()) {
            showError("Email cannot be empty")
            return false
        }
        if (!email.contains("@")) {
            showError("Invalid email format")
            return false
        }
        return true
    }
}

class RegistrationActivity : AppCompatActivity() {
    private fun checkEmailValid(emailText: String): Boolean {
        if (emailText.isEmpty()) {
            displayErrorMessage("Please enter email")
            return false
        }
        if (!emailText.contains("@")) {
            displayErrorMessage("Email format is incorrect")
            return false
        }
        return true
    }
}

class ProfileEditActivity : AppCompatActivity() {
    private fun isEmailOk(mail: String): Boolean {
        return mail.isNotEmpty() && mail.contains("@")
    }
}
```

#### リファクタリング後
```kotlin
// ✅ Good: 共通バリデータークラス
object EmailValidator {
    fun validate(email: String): ValidationResult {
        return when {
            email.isEmpty() -> ValidationResult.Error("Email cannot be empty")
            !email.matches(EMAIL_REGEX) -> ValidationResult.Error("Invalid email format")
            else -> ValidationResult.Success
        }
    }
    
    private val EMAIL_REGEX = Regex("[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\\.[a-zA-Z]{2,}")
}

sealed class ValidationResult {
    object Success : ValidationResult()
    data class Error(val message: String) : ValidationResult()
}

// 各Activityで再利用
class LoginActivity : AppCompatActivity() {
    private fun validateEmail(email: String): Boolean {
        return when (val result = EmailValidator.validate(email)) {
            is ValidationResult.Success -> true
            is ValidationResult.Error -> {
                showError(result.message)
                false
            }
        }
    }
}
```

### 4. 長いパラメータリスト (Long Parameter List)

#### 検出基準
- メソッドのパラメータが5個を超える
- 関連するパラメータがグループ化されていない
- Boolean フラグが複数ある

#### 例
```kotlin
// ❌ Bad: パラメータが多すぎる
fun createUser(
    firstName: String,
    lastName: String,
    email: String,
    phoneNumber: String,
    address: String,
    city: String,
    zipCode: String,
    country: String,
    isEmailVerified: Boolean,
    isPhoneVerified: Boolean,
    acceptedTerms: Boolean,
    marketingOptIn: Boolean
) {
    // ...
}

// 呼び出し側も複雑
createUser(
    "John",
    "Doe",
    "john@example.com",
    "+1234567890",
    "123 Main St",
    "New York",
    "10001",
    "USA",
    false,
    false,
    true,
    false
)
```

#### リファクタリング後
```kotlin
// ✅ Good: データクラスでグループ化
data class UserRegistration(
    val personalInfo: PersonalInfo,
    val contactInfo: ContactInfo,
    val verificationStatus: VerificationStatus = VerificationStatus(),
    val preferences: UserPreferences = UserPreferences()
)

data class PersonalInfo(
    val firstName: String,
    val lastName: String
)

data class ContactInfo(
    val email: String,
    val phoneNumber: String,
    val address: Address
)

data class Address(
    val street: String,
    val city: String,
    val zipCode: String,
    val country: String
)

data class VerificationStatus(
    val isEmailVerified: Boolean = false,
    val isPhoneVerified: Boolean = false
)

data class UserPreferences(
    val acceptedTerms: Boolean = false,
    val marketingOptIn: Boolean = false
)

fun createUser(registration: UserRegistration) {
    // ...
}

// 呼び出し側も明確
createUser(
    UserRegistration(
        personalInfo = PersonalInfo("John", "Doe"),
        contactInfo = ContactInfo(
            email = "john@example.com",
            phoneNumber = "+1234567890",
            address = Address(
                street = "123 Main St",
                city = "New York",
                zipCode = "10001",
                country = "USA"
            )
        ),
        preferences = UserPreferences(acceptedTerms = true)
    )
)
```

### 5. 神オブジェクト (God Object)

#### 検出基準
- 1つのクラスがシステムの大部分を制御
- 他の多くのクラスから参照されている
- staticメソッドやシングルトンの乱用

#### 例
```kotlin
// ❌ Bad: すべてを管理する神オブジェクト
object AppManager {
    private var currentUser: User? = null
    private val preferences = mutableMapOf<String, Any>()
    private val cache = mutableMapOf<String, Any>()
    private var apiClient: ApiClient? = null
    private var database: AppDatabase? = null
    
    fun initializeApp(context: Context) {
        // すべての初期化
    }
    
    fun login(username: String, password: String) {
        // 認証処理
    }
    
    fun logout() {
        // ログアウト処理
    }
    
    fun savePreference(key: String, value: Any) {
        preferences[key] = value
    }
    
    fun getPreference(key: String): Any? = preferences[key]
    
    fun cacheData(key: String, data: Any) {
        cache[key] = data
    }
    
    fun getCachedData(key: String): Any? = cache[key]
    
    fun makeApiCall(endpoint: String): Any {
        // API呼び出し
    }
    
    fun queryDatabase(query: String): List<Any> {
        // DB クエリ
    }
    
    // ... 他にも多数のメソッド
}
```

#### リファクタリング後
```kotlin
// ✅ Good: 責任を分離した設計
@Singleton
class UserManager @Inject constructor(
    private val authService: AuthService,
    private val userRepository: UserRepository
) {
    private val _currentUser = MutableStateFlow<User?>(null)
    val currentUser: StateFlow<User?> = _currentUser.asStateFlow()
    
    suspend fun login(credentials: Credentials): Result<User> {
        return authService.authenticate(credentials)
            .onSuccess { user ->
                _currentUser.value = user
                userRepository.saveUser(user)
            }
    }
}

@Singleton
class PreferenceManager @Inject constructor(
    @ApplicationContext private val context: Context
) {
    private val prefs = context.getSharedPreferences("app_prefs", Context.MODE_PRIVATE)
    
    fun saveString(key: String, value: String) {
        prefs.edit().putString(key, value).apply()
    }
    
    fun getString(key: String, default: String? = null): String? {
        return prefs.getString(key, default)
    }
}

@Singleton
class CacheManager @Inject constructor() {
    private val cache = LruCache<String, Any>(100)
    
    fun put(key: String, value: Any) {
        cache.put(key, value)
    }
    
    fun get(key: String): Any? {
        return cache.get(key)
    }
}
```

## コードスメル検出ツール

### Android Studio の活用
```xml
<!-- .idea/inspectionProfiles/Project_Default.xml -->
<component name="InspectionProjectProfileManager">
  <profile version="1.0">
    <option name="myName" value="Project Default" />
    <inspection_tool class="FunctionWithMultipleLoops" enabled="true" level="WARNING" />
    <inspection_tool class="MethodWithMoreThanThreeNegations" enabled="true" level="WARNING" />
    <inspection_tool class="MethodWithMultipleReturnPoints" enabled="true" level="WARNING" />
    <inspection_tool class="OverlyComplexMethod" enabled="true" level="WARNING" />
    <inspection_tool class="OverlyLongMethod" enabled="true" level="WARNING" />
  </profile>
</component>
```

### Detekt 設定
```yaml
# detekt.yml
complexity:
  active: true
  ComplexMethod:
    threshold: 15
  LongMethod:
    threshold: 30
  LongParameterList:
    functionThreshold: 5
  TooManyFunctions:
    thresholdInClasses: 20

style:
  active: true
  FunctionOnlyReturningConstant:
    active: true
  LoopWithTooManyJumpStatements:
    active: true
  UnnecessaryAbstractClass:
    active: true
```

### SonarQube ルール
- **Cyclomatic Complexity**: 10以下
- **Cognitive Complexity**: 15以下
- **Lines of Code**: メソッド30行、クラス300行
- **Duplicated Lines**: 5%以下

## Claude を使った検出

### プロンプト例
```
以下のコードでコードスメルを検出してください：
[コード]

確認項目：
1. SOLID原則の違反
2. 重複コード
3. 複雑すぎるロジック
4. 不適切な責任の配置
5. テスタビリティの問題

各問題について、具体的な改善案も提示してください。
```

## チェックリスト

### 日次レビュー
- [ ] 新規追加メソッドが30行以内か
- [ ] パラメータ数が5個以内か
- [ ] 重複コードがないか
- [ ] 適切な名前付けがされているか

### 週次レビュー
- [ ] クラスのサイズが適切か
- [ ] 循環的複雑度が基準値以内か
- [ ] 依存関係が適切か
- [ ] テストカバレッジが維持されているか

### スプリント終了時
- [ ] 技術的負債の棚卸し
- [ ] リファクタリング候補の特定
- [ ] コード品質メトリクスの確認
- [ ] 改善計画の立案

---
最終更新: 2025-11-30