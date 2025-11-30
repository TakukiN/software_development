# Android端末アプリ自動テストガイド

## 概要

Android端末アプリ開発における各種自動テストの種類、特徴、実装方法を体系的にまとめたガイドです。特に独自端末向けの特殊なテストケースも含みます。

## テストピラミッド構造

```mermaid
graph TD
    A[E2Eテスト<br/>10%] --> B[統合テスト<br/>20%]
    B --> C[UIテスト<br/>30%]
    C --> D[単体テスト<br/>40%]
    
    style A fill:#ff9999
    style B fill:#ffcc99
    style C fill:#ffff99
    style D fill:#99ff99
```

## 1. 単体テスト（Unit Test）

### 概要
- **対象**: 個別のクラス・メソッド
- **実行環境**: JVM（Android環境不要）
- **速度**: 最速（ミリ秒単位）
- **カバレッジ目標**: 80%以上

### 主要フレームワーク
- **JUnit 4/5**: 基本的なテストフレームワーク
- **Mockito**: モックオブジェクト生成
- **Truth**: 読みやすいアサーション
- **Robolectric**: Android framework のシミュレーション

### サンプルコード

#### 基本的な単体テスト
```kotlin
// UserRepository のテスト
class UserRepositoryTest {
    
    @Mock
    private lateinit var apiService: ApiService
    
    @Mock
    private lateinit var userDao: UserDao
    
    private lateinit var repository: UserRepository
    
    @Before
    fun setup() {
        MockitoAnnotations.openMocks(this)
        repository = UserRepository(apiService, userDao)
    }
    
    @Test
    fun `ユーザー取得時、キャッシュが存在すればAPIを呼ばない`() = runTest {
        // Given
        val userId = "123"
        val cachedUser = User(id = userId, name = "Test User")
        whenever(userDao.getUser(userId)).thenReturn(cachedUser)
        
        // When
        val result = repository.getUser(userId)
        
        // Then
        assertThat(result).isEqualTo(cachedUser)
        verify(apiService, never()).getUser(any())
    }
    
    @Test
    fun `ユーザー取得時、キャッシュがなければAPIを呼ぶ`() = runTest {
        // Given
        val userId = "123"
        val apiUser = User(id = userId, name = "API User")
        whenever(userDao.getUser(userId)).thenReturn(null)
        whenever(apiService.getUser(userId)).thenReturn(apiUser)
        
        // When
        val result = repository.getUser(userId)
        
        // Then
        assertThat(result).isEqualTo(apiUser)
        verify(apiService).getUser(userId)
        verify(userDao).insertUser(apiUser)
    }
}
```

#### ViewModelのテスト
```kotlin
class LoginViewModelTest {
    
    @get:Rule
    val instantTaskExecutorRule = InstantTaskExecutorRule()
    
    @Mock
    private lateinit var authRepository: AuthRepository
    
    private lateinit var viewModel: LoginViewModel
    
    @Before
    fun setup() {
        MockitoAnnotations.openMocks(this)
        viewModel = LoginViewModel(authRepository)
    }
    
    @Test
    fun `正しい認証情報でログイン成功`() = runTest {
        // Given
        val email = "test@example.com"
        val password = "password123"
        whenever(authRepository.login(email, password))
            .thenReturn(Result.success(AuthToken("token")))
        
        // When
        viewModel.login(email, password)
        
        // Then
        assertThat(viewModel.uiState.value).isEqualTo(
            LoginUiState.Success
        )
    }
}
```

### 独自端末向け単体テスト
```kotlin
// 独自SDKのモック化
class CustomScannerManagerTest {
    
    @Mock
    private lateinit var mockScanner: CustomScanner
    
    private lateinit var scannerManager: ScannerManager
    
    @Test
    fun `Model A でのスキャン初期化テスト`() {
        // Given
        val deviceModel = DeviceModel.MODEL_A
        
        // When
        scannerManager = ScannerManager(mockScanner, deviceModel)
        
        // Then
        verify(mockScanner).initialize(
            ScannerConfig(
                continuous = false,  // Model Aは連続スキャン非対応
                timeout = 30000
            )
        )
    }
}
```

## 2. UIテスト（Instrumented Test）

### 概要
- **対象**: UI コンポーネント、画面遷移
- **実行環境**: Android デバイス/エミュレータ
- **速度**: 中速（秒単位）
- **カバレッジ目標**: 60%以上

### 主要フレームワーク
- **Espresso**: Google公式UIテストフレームワーク
- **UI Automator**: システムUIを含むテスト
- **Compose Test**: Jetpack Compose用テスト

### サンプルコード

#### Espresso基本テスト
```kotlin
@RunWith(AndroidJUnit4::class)
class LoginActivityTest {
    
    @get:Rule
    val activityRule = ActivityScenarioRule(LoginActivity::class.java)
    
    @Test
    fun testLoginSuccess() {
        // メールアドレス入力
        onView(withId(R.id.et_email))
            .perform(typeText("test@example.com"))
            
        // パスワード入力
        onView(withId(R.id.et_password))
            .perform(typeText("password123"), closeSoftKeyboard())
            
        // ログインボタンクリック
        onView(withId(R.id.btn_login))
            .perform(click())
            
        // プログレスバーが表示される
        onView(withId(R.id.progress_bar))
            .check(matches(isDisplayed()))
            
        // ホーム画面に遷移することを確認
        intended(hasComponent(HomeActivity::class.java.name))
    }
    
    @Test
    fun testLoginValidationError() {
        // 空のままログインボタンをクリック
        onView(withId(R.id.btn_login))
            .perform(click())
            
        // エラーメッセージが表示される
        onView(withText(R.string.error_email_required))
            .check(matches(isDisplayed()))
    }
}
```

#### Compose UIテスト
```kotlin
class ComposeScreenTest {
    
    @get:Rule
    val composeTestRule = createComposeRule()
    
    @Test
    fun testUserListDisplay() {
        // Given
        val users = listOf(
            User("1", "User 1"),
            User("2", "User 2")
        )
        
        // When
        composeTestRule.setContent {
            UserListScreen(users = users)
        }
        
        // Then
        composeTestRule
            .onNodeWithText("User 1")
            .assertIsDisplayed()
            
        composeTestRule
            .onNodeWithText("User 2")
            .assertIsDisplayed()
    }
    
    @Test
    fun testUserItemClick() {
        composeTestRule.setContent {
            UserListScreen(
                users = listOf(User("1", "Test User")),
                onUserClick = { user ->
                    assertThat(user.id).isEqualTo("1")
                }
            )
        }
        
        composeTestRule
            .onNodeWithText("Test User")
            .performClick()
    }
}
```

#### 独自端末向けUIテスト
```kotlin
@RunWith(AndroidJUnit4::class)
class CustomHardwareUITest {
    
    @Test
    fun testBarcodeScanning() {
        // スキャナー画面を開く
        onView(withId(R.id.btn_scan))
            .perform(click())
            
        // 独自端末のハードウェアボタンをシミュレート
        val device = UiDevice.getInstance(
            InstrumentationRegistry.getInstrumentation()
        )
        
        // Model A のスキャンボタン（KeyCode 301）
        device.pressKeyCode(301)
        
        // スキャン結果が表示されることを確認
        onView(withId(R.id.tv_scan_result))
            .check(matches(withText(containsString("123456789"))))
    }
}
```

## 3. 統合テスト（Integration Test）

### 概要
- **対象**: 複数コンポーネントの連携
- **実行環境**: Android デバイス/エミュレータ
- **速度**: 中速（秒〜分単位）
- **カバレッジ目標**: 40%以上

### サンプルコード

#### データベース統合テスト
```kotlin
@RunWith(AndroidJUnit4::class)
class UserDatabaseTest {
    
    private lateinit var database: AppDatabase
    private lateinit var userDao: UserDao
    
    @Before
    fun createDb() {
        val context = ApplicationProvider.getApplicationContext<Context>()
        database = Room.inMemoryDatabaseBuilder(
            context, AppDatabase::class.java
        ).build()
        userDao = database.userDao()
    }
    
    @After
    fun closeDb() {
        database.close()
    }
    
    @Test
    fun testUserInsertAndRetrieve() = runTest {
        // Given
        val user = User(
            id = "123",
            name = "Test User",
            email = "test@example.com"
        )
        
        // When
        userDao.insertUser(user)
        val retrieved = userDao.getUser("123")
        
        // Then
        assertThat(retrieved).isEqualTo(user)
    }
}
```

#### API統合テスト（MockWebServer使用）
```kotlin
class ApiIntegrationTest {
    
    @get:Rule
    val mockWebServer = MockWebServer()
    
    private lateinit var apiService: ApiService
    
    @Before
    fun setup() {
        val retrofit = Retrofit.Builder()
            .baseUrl(mockWebServer.url("/"))
            .addConverterFactory(GsonConverterFactory.create())
            .build()
            
        apiService = retrofit.create(ApiService::class.java)
    }
    
    @Test
    fun testGetUserSuccess() = runTest {
        // Given
        val mockResponse = MockResponse()
            .setResponseCode(200)
            .setBody("""
                {
                    "id": "123",
                    "name": "Test User",
                    "email": "test@example.com"
                }
            """)
        mockWebServer.enqueue(mockResponse)
        
        // When
        val user = apiService.getUser("123")
        
        // Then
        assertThat(user.id).isEqualTo("123")
        assertThat(user.name).isEqualTo("Test User")
        
        val request = mockWebServer.takeRequest()
        assertThat(request.path).isEqualTo("/users/123")
    }
}
```

## 4. E2E（End-to-End）テスト

### 概要
- **対象**: アプリ全体のユーザーシナリオ
- **実行環境**: 実デバイス推奨
- **速度**: 遅い（分単位）
- **カバレッジ目標**: クリティカルパスの100%

### サンプルコード

#### 完全なユーザーフローテスト
```kotlin
@RunWith(AndroidJUnit4::class)
@LargeTest
class UserJourneyE2ETest {
    
    @get:Rule
    val activityRule = ActivityScenarioRule(SplashActivity::class.java)
    
    @Test
    fun testCompleteUserRegistrationFlow() {
        // スプラッシュ画面から開始
        Thread.sleep(2000) // スプラッシュ表示待ち
        
        // 新規登録ボタンをクリック
        onView(withId(R.id.btn_register))
            .perform(click())
            
        // 登録情報入力
        onView(withId(R.id.et_name))
            .perform(typeText("新規ユーザー"))
        onView(withId(R.id.et_email))
            .perform(typeText("newuser@example.com"))
        onView(withId(R.id.et_password))
            .perform(typeText("SecurePass123!"))
            
        // 利用規約に同意
        onView(withId(R.id.cb_terms))
            .perform(click())
            
        // 登録実行
        onView(withId(R.id.btn_submit))
            .perform(click())
            
        // メール確認画面が表示される
        onView(withText("確認メールを送信しました"))
            .check(matches(isDisplayed()))
            
        // （実際のE2Eでは、ここでメール確認も自動化）
        
        // ホーム画面に遷移
        onView(withId(R.id.bottom_navigation))
            .check(matches(isDisplayed()))
    }
}
```

## 5. 特殊な自動テスト

### 5.1 パフォーマンステスト
```kotlin
@RunWith(AndroidJUnit4::class)
class PerformanceTest {
    
    @get:Rule
    val benchmarkRule = BenchmarkRule()
    
    @Test
    fun testListScrollingPerformance() {
        val scenario = launchActivity<ListActivity>()
        
        benchmarkRule.measureRepeated {
            // リストを下までスクロール
            onView(withId(R.id.recycler_view))
                .perform(swipeUp())
            
            // フレームレートを測定
            runWithTimingDisabled {
                // 測定に影響しない処理
                SystemClock.sleep(100)
            }
            
            // リストを上に戻す
            onView(withId(R.id.recycler_view))
                .perform(swipeDown())
        }
        
        // 結果の検証（60fps = 16.6ms以下）
        assertThat(benchmarkRule.getState().getMedianTime())
            .isLessThan(16_600_000) // ナノ秒
    }
}
```

### 5.2 セキュリティテスト
```kotlin
class SecurityTest {
    
    @Test
    fun testDataEncryption() {
        // SharedPreferences の暗号化確認
        val context = ApplicationProvider.getApplicationContext<Context>()
        val encryptedPrefs = EncryptedSharedPreferences.create(
            context,
            "secret_prefs",
            MasterKey.Builder(context).build(),
            EncryptedSharedPreferences.PrefKeyEncryptionScheme.AES256_SIV,
            EncryptedSharedPreferences.PrefValueEncryptionScheme.AES256_GCM
        )
        
        // 機密データを保存
        encryptedPrefs.edit()
            .putString("api_key", "secret_key_123")
            .apply()
            
        // 直接ファイルを読んでも暗号化されていることを確認
        val prefsFile = File(context.filesDir.parent, "shared_prefs/secret_prefs.xml")
        val content = prefsFile.readText()
        
        assertThat(content).doesNotContain("secret_key_123")
        assertThat(content).doesNotContain("api_key")
    }
}
```

### 5.3 独自端末専用テスト
```kotlin
@RunWith(AndroidJUnit4::class)
class CustomDeviceTest {
    
    @Test
    fun testNFCFunctionality() {
        // Model A の NFC 機能テスト
        val device = UiDevice.getInstance(
            InstrumentationRegistry.getInstrumentation()
        )
        
        // NFC画面を開く
        onView(withId(R.id.btn_nfc))
            .perform(click())
            
        // NFCタグのシミュレート（独自実装）
        CustomTestHelper.simulateNfcTag(
            tagId = "04:0B:7C:3A:EC:26:80",
            tagData = "Sample NFC Data"
        )
        
        // 読み取り結果の確認
        onView(withId(R.id.tv_nfc_result))
            .check(matches(withText(containsString("Sample NFC Data"))))
    }
    
    @Test
    fun testSystemAppIntegration() {
        // プリインストールアプリとの連携テスト
        val intent = Intent("com.customdevice.ACTION_SYSTEM_FUNCTION")
        intent.putExtra("param", "test_value")
        
        // システムアプリを起動
        InstrumentationRegistry.getInstrumentation()
            .targetContext
            .startActivity(intent)
            
        // 結果の確認（ブロードキャスト受信）
        val latch = CountDownLatch(1)
        var receivedResult: String? = null
        
        val receiver = object : BroadcastReceiver() {
            override fun onReceive(context: Context?, intent: Intent?) {
                receivedResult = intent?.getStringExtra("result")
                latch.countDown()
            }
        }
        
        LocalBroadcastManager.getInstance(context)
            .registerReceiver(receiver, IntentFilter("SYSTEM_RESULT"))
            
        // 結果を待つ（最大5秒）
        assertThat(latch.await(5, TimeUnit.SECONDS)).isTrue()
        assertThat(receivedResult).isEqualTo("expected_result")
    }
}
```

## 6. テスト自動化のベストプラクティス

### 6.1 テストの構成
```groovy
// app/build.gradle
android {
    testOptions {
        unitTests {
            includeAndroidResources = true
            returnDefaultValues = true
        }
        
        animationsDisabled = true // UIテストでアニメーション無効化
    }
}

dependencies {
    // 単体テスト
    testImplementation 'junit:junit:4.13.2'
    testImplementation 'org.mockito:mockito-core:4.8.0'
    testImplementation 'org.mockito.kotlin:mockito-kotlin:4.0.0'
    testImplementation 'com.google.truth:truth:1.1.3'
    testImplementation 'org.robolectric:robolectric:4.9'
    testImplementation 'androidx.test:core:1.5.0'
    testImplementation 'org.jetbrains.kotlinx:kotlinx-coroutines-test:1.6.4'
    
    // UIテスト
    androidTestImplementation 'androidx.test.espresso:espresso-core:3.5.0'
    androidTestImplementation 'androidx.test.espresso:espresso-intents:3.5.0'
    androidTestImplementation 'androidx.test.ext:junit:1.1.4'
    androidTestImplementation 'androidx.test:runner:1.5.0'
    androidTestImplementation 'androidx.test:rules:1.5.0'
    androidTestImplementation 'androidx.test.uiautomator:uiautomator:2.2.0'
    
    // Compose テスト
    androidTestImplementation 'androidx.compose.ui:ui-test-junit4'
    debugImplementation 'androidx.compose.ui:ui-test-manifest'
}
```

### 6.2 CI/CDでの実行
```yaml
# .github/workflows/test.yml
name: Android Test

on: [push, pull_request]

jobs:
  unit-test:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v3
    - name: Run Unit Tests
      run: ./gradlew test
    - name: Upload Test Results
      uses: actions/upload-artifact@v3
      with:
        name: unit-test-results
        path: app/build/reports/tests/
        
  ui-test:
    runs-on: macOS-latest
    steps:
    - uses: actions/checkout@v3
    - name: Run UI Tests
      uses: reactivecircus/android-emulator-runner@v2
      with:
        api-level: 30
        script: ./gradlew connectedAndroidTest
```

### 6.3 テストカバレッジ
```groovy
// JaCoCo設定
apply plugin: 'jacoco'

android {
    buildTypes {
        debug {
            testCoverageEnabled true
        }
    }
}

task jacocoTestReport(type: JacocoReport, dependsOn: ['testDebugUnitTest']) {
    reports {
        xml.enabled = true
        html.enabled = true
    }
    
    def fileFilter = ['**/R.class', '**/R$*.class', '**/BuildConfig.*']
    def debugTree = fileTree(dir: "$buildDir/intermediates/javac/debug", excludes: fileFilter)
    def mainSrc = "${project.projectDir}/src/main/java"
    
    sourceDirectories.setFrom(files([mainSrc]))
    classDirectories.setFrom(files([debugTree]))
    executionData.setFrom(fileTree(dir: "$buildDir", includes: ["**/*.exec", "**/*.ec"]))
}
```

このガイドにより、Android端末アプリの品質を保証する包括的な自動テスト戦略を実装できます。