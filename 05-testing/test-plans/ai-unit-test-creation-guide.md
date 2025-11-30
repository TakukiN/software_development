# Claude活用による効率的な単体テスト作成ガイド

## 概要

Claudeを使って高品質な単体テストを効率的に作成し、生成されたテストコードを適切にレビューするための包括的なガイドです。

## 1. 効率的な単体テスト作成手法

### 1.1 段階的アプローチ

#### Step 1: コンテキスト提供
```markdown
## 効果的なプロンプト例

「以下のKotlinクラスに対する単体テストを作成してください：

```kotlin
class UserRepository(
    private val apiService: ApiService,
    private val userDao: UserDao,
    private val logger: Logger
) {
    suspend fun getUser(userId: String): User? {
        return try {
            userDao.getUser(userId)?.let { cachedUser ->
                if (cachedUser.isExpired()) {
                    fetchAndCacheUser(userId)
                } else {
                    cachedUser
                }
            } ?: fetchAndCacheUser(userId)
        } catch (e: Exception) {
            logger.error("Failed to get user", e)
            null
        }
    }
    
    private suspend fun fetchAndCacheUser(userId: String): User? {
        return apiService.getUser(userId)?.also { user ->
            userDao.insertUser(user)
        }
    }
}
```

要件：
1. JUnit4 + Mockito を使用
2. 全ての分岐をカバー
3. エッジケースを考慮
4. 日本語でテストケース名を記述
5. AAA (Arrange-Act-Assert) パターンに従う」
```

#### Step 2: テストケース設計の依頼
```markdown
## テストケース洗い出しプロンプト

「上記のUserRepositoryクラスに対して、以下の観点でテストケースを洗い出してください：

1. 正常系
   - キャッシュヒット（有効期限内）
   - キャッシュヒット（期限切れ）
   - キャッシュミス

2. 異常系
   - API例外
   - DB例外
   - ネットワークタイムアウト

3. 境界値
   - nullの扱い
   - 空文字列
   
各テストケースについて、何を検証すべきか明確にしてください。」
```

#### Step 3: 具体的なテストコード生成
```markdown
## 詳細実装プロンプト

「以下のテストケースを実装してください：

1. キャッシュが有効期限内の場合、APIを呼ばない
2. キャッシュが期限切れの場合、APIから取得して更新
3. API例外時はnullを返し、ログを出力

追加要件：
- @Before でモックの初期化
- verify() で呼び出し回数を検証
- ArgumentCaptor でログ内容を検証」
```

### 1.2 高品質なテスト生成のためのプロンプトテクニック

#### テストデータ生成
```markdown
## データビルダーパターンの活用

「以下のデータクラスに対して、テスト用のビルダーパターンを実装してください：

```kotlin
data class User(
    val id: String,
    val name: String,
    val email: String,
    val createdAt: Long,
    val expiresAt: Long,
    val roles: List<String> = emptyList()
)
```

要件：
- デフォルト値を持つビルダー
- 連鎖可能なメソッド
- 有効期限切れユーザーを簡単に作れる便利メソッド」
```

#### パラメータ化テスト
```markdown
## 複数ケースの効率的テスト

「以下の計算ロジックに対して、JUnit4のParameterizedTestを使用した
テストを作成してください：

```kotlin
class PriceCalculator {
    fun calculateDiscount(
        originalPrice: Double,
        customerType: CustomerType,
        quantity: Int
    ): Double {
        // 複雑な割引計算ロジック
    }
}
```

テストケース：
- 一般顧客: 0%, 10個以上で5%
- 会員: 10%, 10個以上で15%
- VIP: 20%, 数量関係なし」
```

### 1.3 複雑なシナリオでの活用

#### 非同期処理のテスト
```kotlin
// Claudeへの依頼例
「以下の非同期処理を含むクラスのテストを作成してください：

class DataSyncManager(
    private val localDb: LocalDatabase,
    private val remoteApi: RemoteApi,
    private val scheduler: CoroutineScope
) {
    fun startSync() {
        scheduler.launch {
            while (isActive) {
                syncData()
                delay(SYNC_INTERVAL)
            }
        }
    }
    
    private suspend fun syncData() {
        val localData = localDb.getPendingData()
        localData.forEach { data ->
            try {
                remoteApi.upload(data)
                localDb.markAsSynced(data.id)
            } catch (e: Exception) {
                localDb.incrementRetryCount(data.id)
            }
        }
    }
}

要件：
- TestCoroutineScope を使用
- 同期の成功・失敗をテスト
- リトライカウントの増加を検証」
```

## 2. AI生成テストコードのレビューチェックリスト

### 2.1 基本的な品質チェック

#### 構造・可読性
```markdown
## レビューチェックリスト - 基本構造

### テストクラスの構造
- [ ] 適切な命名規則に従っているか（対象クラス名 + Test）
- [ ] @RunWith アノテーションが適切か
- [ ] 必要な Rule（@Rule, @get:Rule）が設定されているか
- [ ] setup/teardown が適切に実装されているか

### テストメソッドの品質
- [ ] テストメソッド名が何をテストしているか明確か
- [ ] 1つのテストで1つの事象のみを検証しているか
- [ ] AAA（Arrange-Act-Assert）パターンに従っているか
- [ ] 不要なコードやコメントがないか

### 例：良いテスト名
```kotlin
@Test
fun `ユーザーIDが空文字の場合、IllegalArgumentExceptionを投げる`() {
    // 明確で具体的
}

@Test
fun testError() {
    // ❌ 曖昧すぎる
}
```
```

#### テストカバレッジ
```markdown
## レビューチェックリスト - カバレッジ

### 網羅性の確認
- [ ] 全ての public メソッドがテストされているか
- [ ] 全ての分岐（if/when/try-catch）がカバーされているか
- [ ] 境界値のテストが含まれているか
- [ ] null/empty のケースが考慮されているか

### カバレッジ不足の例
```kotlin
// 元のコード
fun processData(data: String?): Result {
    if (data.isNullOrEmpty()) {
        return Result.Error("Invalid data")
    }
    return if (data.length > MAX_LENGTH) {
        Result.Error("Data too long")
    } else {
        Result.Success(data.uppercase())
    }
}

// ❌ AIが生成した不完全なテスト
@Test
fun testProcessData() {
    val result = processData("test")
    assertEquals(Result.Success("TEST"), result)
}
// → null, empty, MAX_LENGTH超過のケースが不足
```
```

### 2.2 技術的な正確性チェック

#### モックの適切な使用
```markdown
## レビューチェックリスト - モック使用

### モック設定の確認
- [ ] 必要なモックのみが作成されているか
- [ ] モックの振る舞いが現実的か
- [ ] when/thenReturn が適切に使用されているか
- [ ] verify の使用が適切か（回数、引数）

### よくある問題
```kotlin
// ❌ 過度なモック化
@Mock lateinit var string: String  // Stringをモック化する必要はない

// ❌ 非現実的な振る舞い
whenever(userDao.getUser(any())).thenReturn(null).thenReturn(user)
// → 同じ引数で異なる結果は混乱の元

// ✅ 適切なモック使用
@Mock lateinit var apiService: ApiService
@Mock lateinit var userDao: UserDao

whenever(userDao.getUser("123")).thenReturn(cachedUser)
```
```

#### 非同期処理の扱い
```markdown
## レビューチェックリスト - 非同期処理

### Coroutineテストの確認
- [ ] runTest または runBlocking が適切に使用されているか
- [ ] TestDispatcher が設定されているか
- [ ] delay() が適切にテストされているか
- [ ] Job のキャンセルが考慮されているか

### 問題のあるパターン
```kotlin
// ❌ 実際の遅延を使用
@Test
fun testWithDelay() {
    Thread.sleep(1000)  // 実際に1秒待つ
    // ...
}

// ✅ TestDispatcher を使用
@Test
fun testWithDelay() = runTest {
    // advanceTimeBy() で時間を進める
    advanceTimeBy(1000)
    // ...
}
```
```

### 2.3 保守性・拡張性チェック

#### テストの独立性
```markdown
## レビューチェックリスト - 独立性

### テスト間の依存関係
- [ ] 各テストが独立して実行可能か
- [ ] 実行順序に依存していないか
- [ ] 共有状態を適切にリセットしているか
- [ ] テストデータが他のテストに影響しないか

### アンチパターンの例
```kotlin
// ❌ テスト間で状態を共有
companion object {
    var testUser: User? = null  // 危険！
}

// ✅ 各テストで独立したデータを使用
@Before
fun setup() {
    testUser = createTestUser()
}
```
```

#### データ生成の品質
```markdown
## レビューチェックリスト - テストデータ

### テストデータの適切性
- [ ] 現実的なデータを使用しているか
- [ ] エッジケースが考慮されているか
- [ ] テストの意図が明確なデータか
- [ ] ランダムデータの使用は適切か

### 改善が必要な例
```kotlin
// ❌ 意味のないデータ
val user = User("asdf", "qwer", "zxcv")

// ✅ 意図が明確なデータ
val expiredUser = User(
    id = "test-user-001",
    name = "期限切れテストユーザー",
    expiresAt = System.currentTimeMillis() - TimeUnit.DAYS.toMillis(1)
)
```
```

## 3. 効率的なレビュープロセス

### 3.1 段階的レビューアプローチ

```mermaid
graph TD
    A[AI生成テスト受領] --> B[自動チェック]
    B --> C{基本品質OK?}
    C -->|No| D[AI再生成依頼]
    C -->|Yes| E[詳細レビュー]
    E --> F{技術的に正確?}
    F -->|No| G[修正指示]
    F -->|Yes| H[実行確認]
    H --> I{全テスト成功?}
    I -->|No| J[デバッグ]
    I -->|Yes| K[承認]
```

### 3.2 自動化可能なチェック

#### 静的解析ツールの活用
```groovy
// build.gradle
plugins {
    id 'org.jetbrains.kotlin.jvm'
    id 'io.gitlab.arturbosch.detekt' version '1.22.0'
}

detekt {
    config = files("detekt-test-config.yml")
    buildUponDefaultConfig = true
}

// detekt-test-config.yml
test-rules:
  active: true
  IgnoredTest:
    active: true
  TestCaseNaming:
    active: true
    functionPattern: '^`.*`$|^test.*$'
```

#### カバレッジ自動チェック
```kotlin
// テストカバレッジ確認スクリプト
task checkTestCoverage {
    doLast {
        def coverageFile = file("$buildDir/reports/jacoco/test/jacocoTestReport.xml")
        def coverage = new XmlSlurper().parse(coverageFile)
        def lineRate = coverage.@'line-rate'.toDouble()
        
        if (lineRate < 0.8) {
            throw new GradleException("Line coverage ${lineRate * 100}% is below 80%")
        }
    }
}
```

### 3.3 レビューコメントのテンプレート

```markdown
## 建設的なフィードバック例

### 問題指摘の例
```
❌「このテストは間違っています」

✅「このテストケースでは、APIがnullを返す場合の検証が不足しているようです。
   以下のようなケースを追加することを提案します：

   ```kotlin
   @Test
   fun `APIがnullを返す場合、ローカルDBからも削除される`() {
       // Given
       whenever(apiService.getUser("123")).thenReturn(null)
       
       // When
       val result = repository.getUser("123")
       
       // Then
       assertNull(result)
       verify(userDao).deleteUser("123")
   }
   ```
   
   これにより、データの整合性が保たれることを確認できます。」
```

### 改善提案の例
```
「現在のテストは正しく動作していますが、可読性を向上させるため
 以下のようなヘルパーメソッドの追加を提案します：

 ```kotlin
 private fun createExpiredUser(id: String = "test-id") = User(
     id = id,
     name = "Test User",
     expiresAt = System.currentTimeMillis() - TimeUnit.HOURS.toMillis(1)
 )
 ```

 これにより、テストの意図がより明確になります。」
```
```

## 4. チームでの実践フロー

### 4.1 週次テスト作成サイクル

```markdown
## 月曜: テスト作成計画
- 今週テストを追加する機能の確認
- 優先順位付け（リスクの高い機能から）

## 火-木: AI活用テスト作成
### 個人作業
1. 実装コードをClaudeに提供
2. テストケース設計を依頼
3. テストコード生成
4. セルフレビュー実施

### 日次スタンドアップで共有
- 生成されたテストの数
- 遭遇した問題
- 有用だったプロンプト

## 金曜: テストレビュー会
- 生成されたテストの相互レビュー
- 共通の問題パターンの議論
- プロンプト改善の共有
```

### 4.2 品質メトリクスの追跡

```kotlin
// テスト品質ダッシュボード項目
data class TestQualityMetrics(
    val totalTests: Int,
    val aiGeneratedTests: Int,
    val averageGenerationTime: Duration,
    val firstTimePassRate: Double,  // AIテストが修正なしで通る率
    val coverageIncrease: Double,
    val defectsFoundByAiTests: Int
)

// 週次レポート
fun generateWeeklyReport() {
    """
    ## AI活用テスト作成レポート
    
    - 生成されたテスト: ${metrics.aiGeneratedTests}個
    - 初回成功率: ${metrics.firstTimePassRate * 100}%
    - カバレッジ向上: +${metrics.coverageIncrease}%
    - 発見された不具合: ${metrics.defectsFoundByAiTests}件
    
    ### 効率化効果
    - 従来の作成時間: ${traditionalTime}
    - AI活用時の時間: ${aiAssistedTime}
    - 短縮率: ${(1 - aiAssistedTime / traditionalTime) * 100}%
    """.trimIndent()
}
```

このガイドラインに従うことで、Claudeを活用した効率的な単体テスト作成と、適切な品質管理を実現できます。