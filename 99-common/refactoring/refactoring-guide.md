# Android アプリ リファクタリングガイド

## 概要

このガイドは、Android アプリケーションの品質向上とメンテナビリティ改善のためのリファクタリング手法をまとめたものです。

## リファクタリングのタイミング

### 定期的なリファクタリング
- **スプリント終了時**: 技術的負債の確認と小規模な改善
- **機能追加前**: 既存コードの整理と拡張性の確保
- **バグ修正時**: 根本原因の解決と構造改善

### 緊急リファクタリングが必要な兆候
1. **コードの重複**: 3箇所以上で同じロジックが存在
2. **長大なメソッド**: 50行を超えるメソッド
3. **巨大なクラス**: 300行を超えるクラス
4. **複雑な条件分岐**: ネストが3階層以上
5. **パフォーマンス問題**: ANR、メモリリーク、遅延

## リファクタリング手法

### 1. コード構造の改善

#### Extract Method（メソッドの抽出）
```kotlin
// Before
fun processUserData() {
    // ユーザー検証
    if (user.name.isEmpty() || user.email.isEmpty()) {
        throw IllegalArgumentException("Invalid user data")
    }
    if (!user.email.contains("@")) {
        throw IllegalArgumentException("Invalid email format")
    }
    
    // データ保存
    database.beginTransaction()
    try {
        database.insert(user)
        database.setTransactionSuccessful()
    } finally {
        database.endTransaction()
    }
}

// After
fun processUserData() {
    validateUser(user)
    saveUserToDatabase(user)
}

private fun validateUser(user: User) {
    require(user.name.isNotEmpty() && user.email.isNotEmpty()) {
        "Invalid user data"
    }
    require(user.email.contains("@")) {
        "Invalid email format"
    }
}

private fun saveUserToDatabase(user: User) {
    database.runInTransaction {
        database.insert(user)
    }
}
```

#### Extract Class（クラスの抽出）
```kotlin
// Before
class UserActivity : AppCompatActivity() {
    // UI関連
    private lateinit var nameEditText: EditText
    private lateinit var emailEditText: EditText
    
    // ネットワーク関連
    private val apiClient = ApiClient()
    private var retryCount = 0
    
    // 検証ロジック
    private fun validateEmail(email: String): Boolean {
        return email.contains("@") && email.length > 5
    }
}

// After
class UserActivity : AppCompatActivity() {
    private lateinit var userInputView: UserInputView
    private lateinit var userRepository: UserRepository
}

class UserInputView(
    private val nameEditText: EditText,
    private val emailEditText: EditText
) {
    fun getUserInput(): UserInput {
        return UserInput(
            name = nameEditText.text.toString(),
            email = emailEditText.text.toString()
        )
    }
}

class UserValidator {
    fun validateEmail(email: String): Boolean {
        return email.contains("@") && email.length > 5
    }
}
```

### 2. パターンの適用

#### Strategy Pattern（戦略パターン）
```kotlin
// Before: 条件分岐の多いコード
class PriceCalculator {
    fun calculatePrice(product: Product, userType: String): Double {
        return when (userType) {
            "REGULAR" -> product.price
            "PREMIUM" -> product.price * 0.9
            "VIP" -> product.price * 0.8
            else -> product.price
        }
    }
}

// After: Strategy Pattern
interface PricingStrategy {
    fun calculatePrice(basePrice: Double): Double
}

class RegularPricingStrategy : PricingStrategy {
    override fun calculatePrice(basePrice: Double) = basePrice
}

class PremiumPricingStrategy : PricingStrategy {
    override fun calculatePrice(basePrice: Double) = basePrice * 0.9
}

class VipPricingStrategy : PricingStrategy {
    override fun calculatePrice(basePrice: Double) = basePrice * 0.8
}

class PriceCalculator(private val strategy: PricingStrategy) {
    fun calculatePrice(product: Product): Double {
        return strategy.calculatePrice(product.price)
    }
}
```

#### Repository Pattern（リポジトリパターン）
```kotlin
// Before: データアクセスが散在
class UserViewModel : ViewModel() {
    fun getUser(id: String) {
        // 直接APIを呼び出し
        apiClient.getUser(id).enqueue(object : Callback<User> {
            override fun onResponse(call: Call<User>, response: Response<User>) {
                // キャッシュに保存
                cache.put(id, response.body())
            }
        })
    }
}

// After: Repository Pattern
interface UserRepository {
    suspend fun getUser(id: String): User
}

class UserRepositoryImpl(
    private val apiService: ApiService,
    private val userDao: UserDao
) : UserRepository {
    override suspend fun getUser(id: String): User {
        return try {
            val user = apiService.getUser(id)
            userDao.insert(user)
            user
        } catch (e: Exception) {
            userDao.getUser(id) ?: throw e
        }
    }
}
```

### 3. Android固有のリファクタリング

#### View Binding への移行
```kotlin
// Before: findViewById
class MainActivity : AppCompatActivity() {
    private lateinit var textView: TextView
    private lateinit var button: Button
    
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)
        
        textView = findViewById(R.id.text_view)
        button = findViewById(R.id.button)
    }
}

// After: View Binding
class MainActivity : AppCompatActivity() {
    private lateinit var binding: ActivityMainBinding
    
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        binding = ActivityMainBinding.inflate(layoutInflater)
        setContentView(binding.root)
        
        binding.textView.text = "Hello"
        binding.button.setOnClickListener { }
    }
}
```

#### Coroutines への移行
```kotlin
// Before: Callback
fun loadData() {
    apiService.getData(object : Callback<Data> {
        override fun onSuccess(data: Data) {
            runOnUiThread {
                updateUI(data)
            }
        }
        
        override fun onError(error: Throwable) {
            runOnUiThread {
                showError(error)
            }
        }
    })
}

// After: Coroutines
fun loadData() {
    lifecycleScope.launch {
        try {
            val data = withContext(Dispatchers.IO) {
                apiService.getData()
            }
            updateUI(data)
        } catch (e: Exception) {
            showError(e)
        }
    }
}
```

## リファクタリングチェックリスト

### 事前準備
- [ ] 現在のコードのテストカバレッジを確認
- [ ] リファクタリング対象の機能テストを作成/更新
- [ ] 現在のパフォーマンスメトリクスを記録
- [ ] バックアップブランチを作成

### 実施中
- [ ] 小さな単位で変更を実施
- [ ] 各ステップでテストを実行
- [ ] コミットメッセージにリファクタリング内容を明記
- [ ] レビュー可能な単位でPRを作成

### 実施後
- [ ] 全テストがパスすることを確認
- [ ] パフォーマンスの劣化がないことを確認
- [ ] コードレビューを受ける
- [ ] ドキュメントを更新

## Claudeを活用したリファクタリング

### 効果的なプロンプト例

#### コードレビュー依頼
```
以下のコードをレビューして、リファクタリングが必要な箇所を指摘してください：
[コード]

観点：
- SOLID原則の違反
- コードの重複
- パフォーマンス問題
- Android のベストプラクティス
```

#### リファクタリング提案依頼
```
以下のコードをリファクタリングしてください：
[コード]

要件：
- MVVM アーキテクチャに準拠
- Kotlin のイディオムを使用
- テスタビリティを向上
- 既存の機能は変更しない
```

#### パターン適用依頼
```
以下のコードに Repository Pattern を適用してください：
[現在のデータアクセスコード]

制約：
- 既存の API インターフェースは維持
- Hilt による DI を使用
- エラーハンドリングを改善
```

## メトリクス

### コード品質指標
- **循環的複雑度**: 10以下を目標
- **メソッドの行数**: 30行以下
- **クラスの行数**: 200行以下
- **継承の深さ**: 3階層以下

### 測定ツール
- Android Studio の Code Inspection
- SonarQube
- Detekt（Kotlin用）
- ktlint

## 段階的リファクタリング戦略

### Phase 1: 基礎改善（1-2週間）
1. コードフォーマットの統一
2. 命名規則の適用
3. 明らかなバグの修正
4. 基本的なテストの追加

### Phase 2: 構造改善（2-4週間）
1. 大きなクラス/メソッドの分割
2. 責任の分離
3. 依存関係の整理
4. テストカバレッジ向上

### Phase 3: アーキテクチャ改善（1-2ヶ月）
1. レイヤー分離の明確化
2. デザインパターンの適用
3. モジュール化
4. パフォーマンス最適化

## 参考資料

### 書籍
- 「リファクタリング」Martin Fowler
- 「Clean Code」Robert C. Martin
- 「Effective Kotlin」Marcin Moskala

### オンラインリソース
- [Android Developers - Best Practices](https://developer.android.com/jetpack/guide)
- [Kotlin Style Guide](https://kotlinlang.org/docs/coding-conventions.html)
- [Refactoring Guru](https://refactoring.guru/)

---
最終更新: 2025-11-30