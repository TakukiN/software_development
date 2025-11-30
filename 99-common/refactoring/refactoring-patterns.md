# Androidアプリ リファクタリングパターンカタログ

## 概要

Android アプリケーション開発でよく遭遇する問題とその解決パターンをまとめたカタログです。

## 1. Activity/Fragment のリファクタリング

### Fat Activity/Fragment の解消

#### 問題
```kotlin
class UserProfileActivity : AppCompatActivity() {
    // 1000行以上のコード
    // UI制御、ビジネスロジック、データアクセスが混在
    
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_user_profile)
        
        // 100行以上の初期化処理
        setupViews()
        loadUserData()
        setupClickListeners()
        checkPermissions()
        initializeAds()
        // ...
    }
    
    private fun loadUserData() {
        // 直接APIを呼び出し
        // UIの更新
        // エラーハンドリング
    }
}
```

#### 解決パターン
```kotlin
// 1. ViewModelへのロジック移行
class UserProfileViewModel @Inject constructor(
    private val userRepository: UserRepository,
    private val analyticsTracker: AnalyticsTracker
) : ViewModel() {
    
    private val _userProfile = MutableLiveData<UserProfile>()
    val userProfile: LiveData<UserProfile> = _userProfile
    
    fun loadUserProfile(userId: String) {
        viewModelScope.launch {
            userRepository.getUserProfile(userId)
                .onSuccess { _userProfile.value = it }
                .onFailure { handleError(it) }
        }
    }
}

// 2. Activity はUI制御のみに専念
class UserProfileActivity : AppCompatActivity() {
    
    private lateinit var binding: ActivityUserProfileBinding
    private val viewModel: UserProfileViewModel by viewModels()
    
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        binding = ActivityUserProfileBinding.inflate(layoutInflater)
        setContentView(binding.root)
        
        observeViewModel()
        viewModel.loadUserProfile(getUserId())
    }
    
    private fun observeViewModel() {
        viewModel.userProfile.observe(this) { profile ->
            updateUI(profile)
        }
    }
}
```

### Fragment 間の通信

#### 問題
```kotlin
// Fragment が直接他の Fragment を参照
class ListFragment : Fragment() {
    fun onItemClick(item: Item) {
        val detailFragment = parentFragmentManager
            .findFragmentById(R.id.detail_fragment) as? DetailFragment
        detailFragment?.showItem(item) // 直接呼び出し
    }
}
```

#### 解決パターン
```kotlin
// 1. 共有ViewModelを使用
class SharedViewModel : ViewModel() {
    private val _selectedItem = MutableLiveData<Item>()
    val selectedItem: LiveData<Item> = _selectedItem
    
    fun selectItem(item: Item) {
        _selectedItem.value = item
    }
}

class ListFragment : Fragment() {
    private val sharedViewModel: SharedViewModel by activityViewModels()
    
    fun onItemClick(item: Item) {
        sharedViewModel.selectItem(item)
    }
}

class DetailFragment : Fragment() {
    private val sharedViewModel: SharedViewModel by activityViewModels()
    
    override fun onViewCreated(view: View, savedInstanceState: Bundle?) {
        sharedViewModel.selectedItem.observe(viewLifecycleOwner) { item ->
            showItem(item)
        }
    }
}

// 2. Navigation Component の使用
class ListFragment : Fragment() {
    fun onItemClick(item: Item) {
        val action = ListFragmentDirections
            .actionListFragmentToDetailFragment(item.id)
        findNavController().navigate(action)
    }
}
```

## 2. 非同期処理のリファクタリング

### Callback Hell の解消

#### 問題
```kotlin
fun loadUserWithPosts(userId: String) {
    apiService.getUser(userId, object : Callback<User> {
        override fun onSuccess(user: User) {
            apiService.getUserPosts(userId, object : Callback<List<Post>> {
                override fun onSuccess(posts: List<Post>) {
                    apiService.getPostComments(posts, object : Callback<List<Comment>> {
                        override fun onSuccess(comments: List<Comment>) {
                            // ネストが深い
                            updateUI(user, posts, comments)
                        }
                        override fun onError(error: Throwable) {
                            showError(error)
                        }
                    })
                }
                override fun onError(error: Throwable) {
                    showError(error)
                }
            })
        }
        override fun onError(error: Throwable) {
            showError(error)
        }
    })
}
```

#### 解決パターン
```kotlin
// Coroutines を使用
suspend fun loadUserWithPosts(userId: String): UserWithPosts {
    return coroutineScope {
        val user = async { apiService.getUser(userId) }
        val posts = async { apiService.getUserPosts(userId) }
        
        val userResult = user.await()
        val postsResult = posts.await()
        
        val comments = apiService.getPostComments(postsResult)
        
        UserWithPosts(userResult, postsResult, comments)
    }
}

// ViewModelでの使用
fun loadData(userId: String) {
    viewModelScope.launch {
        _uiState.value = UiState.Loading
        try {
            val data = loadUserWithPosts(userId)
            _uiState.value = UiState.Success(data)
        } catch (e: Exception) {
            _uiState.value = UiState.Error(e)
        }
    }
}
```

### AsyncTask から Coroutines への移行

#### 問題
```kotlin
class LoadDataTask : AsyncTask<String, Int, Result>() {
    override fun doInBackground(vararg params: String?): Result {
        // バックグラウンド処理
        return loadDataFromNetwork(params[0])
    }
    
    override fun onPostExecute(result: Result?) {
        // UI更新
        updateUI(result)
    }
}
```

#### 解決パターン
```kotlin
// Coroutines を使用
fun loadData(param: String) {
    lifecycleScope.launch {
        val result = withContext(Dispatchers.IO) {
            loadDataFromNetwork(param)
        }
        updateUI(result)
    }
}
```

## 3. データ層のリファクタリング

### 直接的なデータアクセスの抽象化

#### 問題
```kotlin
class UserViewModel : ViewModel() {
    fun saveUser(user: User) {
        // 直接SharedPreferencesを操作
        val prefs = context.getSharedPreferences("user_prefs", Context.MODE_PRIVATE)
        prefs.edit().putString("user_id", user.id).apply()
        
        // 直接データベースを操作
        val db = AppDatabase.getInstance(context)
        db.userDao().insert(user)
        
        // 直接APIを呼び出し
        apiClient.updateUser(user)
    }
}
```

#### 解決パターン
```kotlin
// Repository パターンの適用
interface UserRepository {
    suspend fun saveUser(user: User)
    suspend fun getUser(id: String): User?
    fun observeUser(id: String): Flow<User?>
}

class UserRepositoryImpl @Inject constructor(
    private val localDataSource: UserLocalDataSource,
    private val remoteDataSource: UserRemoteDataSource,
    private val userPreferences: UserPreferences
) : UserRepository {
    
    override suspend fun saveUser(user: User) {
        // ローカルに保存
        localDataSource.saveUser(user)
        userPreferences.saveUserId(user.id)
        
        // リモートに同期
        try {
            remoteDataSource.updateUser(user)
        } catch (e: Exception) {
            // オフライン時の処理
            scheduleSync(user)
        }
    }
}

// ViewModel は Repository のみに依存
class UserViewModel @Inject constructor(
    private val userRepository: UserRepository
) : ViewModel() {
    fun saveUser(user: User) {
        viewModelScope.launch {
            userRepository.saveUser(user)
        }
    }
}
```

### キャッシュ戦略の実装

#### 問題
```kotlin
class DataManager {
    private var cachedData: Data? = null
    
    fun getData(): Data {
        // キャッシュロジックが散在
        if (cachedData != null && !isExpired()) {
            return cachedData!!
        }
        
        val newData = fetchFromNetwork()
        cachedData = newData
        return newData
    }
}
```

#### 解決パターン
```kotlin
// Single Source of Truth パターン
class UserRepository @Inject constructor(
    private val userDao: UserDao,
    private val userApi: UserApi
) {
    fun getUser(userId: String): Flow<Resource<User>> = flow {
        emit(Resource.Loading())
        
        // まずローカルDBから取得
        val cachedUser = userDao.getUser(userId)
        if (cachedUser != null) {
            emit(Resource.Success(cachedUser))
        }
        
        // ネットワークから最新データを取得
        try {
            val networkUser = userApi.getUser(userId)
            userDao.insertUser(networkUser)
            emit(Resource.Success(networkUser))
        } catch (e: Exception) {
            if (cachedUser == null) {
                emit(Resource.Error(e))
            }
            // キャッシュがあればエラーは無視
        }
    }
}
```

## 4. UI層のリファクタリング

### RecyclerView Adapter の最適化

#### 問題
```kotlin
class UserAdapter(private var users: List<User>) : RecyclerView.Adapter<UserViewHolder>() {
    
    fun updateData(newUsers: List<User>) {
        users = newUsers
        notifyDataSetChanged() // 全体を更新
    }
    
    override fun onBindViewHolder(holder: UserViewHolder, position: Int) {
        val user = users[position]
        // ViewHolderで直接クリック処理
        holder.itemView.setOnClickListener {
            val intent = Intent(context, DetailActivity::class.java)
            intent.putExtra("user_id", user.id)
            context.startActivity(intent)
        }
    }
}
```

#### 解決パターン
```kotlin
// ListAdapter と DiffUtil を使用
class UserAdapter(
    private val onItemClick: (User) -> Unit
) : ListAdapter<User, UserAdapter.UserViewHolder>(UserDiffCallback()) {
    
    override fun onCreateViewHolder(parent: ViewGroup, viewType: Int): UserViewHolder {
        val binding = ItemUserBinding.inflate(
            LayoutInflater.from(parent.context),
            parent,
            false
        )
        return UserViewHolder(binding, onItemClick)
    }
    
    override fun onBindViewHolder(holder: UserViewHolder, position: Int) {
        holder.bind(getItem(position))
    }
    
    class UserViewHolder(
        private val binding: ItemUserBinding,
        private val onItemClick: (User) -> Unit
    ) : RecyclerView.ViewHolder(binding.root) {
        
        fun bind(user: User) {
            binding.user = user
            binding.root.setOnClickListener { onItemClick(user) }
            binding.executePendingBindings()
        }
    }
}

class UserDiffCallback : DiffUtil.ItemCallback<User>() {
    override fun areItemsTheSame(oldItem: User, newItem: User): Boolean {
        return oldItem.id == newItem.id
    }
    
    override fun areContentsTheSame(oldItem: User, newItem: User): Boolean {
        return oldItem == newItem
    }
}
```

### Custom View の改善

#### 問題
```kotlin
class CustomButton : Button {
    
    constructor(context: Context) : super(context) {
        init()
    }
    
    constructor(context: Context, attrs: AttributeSet) : super(context, attrs) {
        init()
        // 属性の処理が複雑
    }
    
    private fun init() {
        // 直接スタイルを設定
        setBackgroundColor(Color.BLUE)
        setTextColor(Color.WHITE)
        setPadding(16, 16, 16, 16)
    }
}
```

#### 解決パターン
```kotlin
// @JvmOverloads と styles.xml を活用
class CustomButton @JvmOverloads constructor(
    context: Context,
    attrs: AttributeSet? = null,
    defStyleAttr: Int = R.attr.customButtonStyle,
    defStyleRes: Int = R.style.Widget_App_CustomButton
) : MaterialButton(context, attrs, defStyleAttr) {
    
    init {
        // カスタム属性の処理
        attrs?.let {
            val typedArray = context.obtainStyledAttributes(
                it,
                R.styleable.CustomButton,
                defStyleAttr,
                defStyleRes
            )
            
            try {
                val customText = typedArray.getString(R.styleable.CustomButton_customText)
                customText?.let { text = it }
            } finally {
                typedArray.recycle()
            }
        }
    }
}
```

## 5. 依存性注入のリファクタリング

### Manual DI から Hilt への移行

#### 問題
```kotlin
class MyApplication : Application() {
    // 手動での依存性管理
    val apiService by lazy { ApiService() }
    val database by lazy { AppDatabase.getInstance(this) }
    val userRepository by lazy { UserRepository(apiService, database) }
}

class MainActivity : AppCompatActivity() {
    private lateinit var userRepository: UserRepository
    
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        userRepository = (application as MyApplication).userRepository
    }
}
```

#### 解決パターン
```kotlin
// Hilt を使用
@HiltAndroidApp
class MyApplication : Application()

@Module
@InstallIn(SingletonComponent::class)
object AppModule {
    
    @Provides
    @Singleton
    fun provideApiService(): ApiService {
        return Retrofit.Builder()
            .baseUrl(BuildConfig.API_BASE_URL)
            .build()
            .create(ApiService::class.java)
    }
    
    @Provides
    @Singleton
    fun provideDatabase(@ApplicationContext context: Context): AppDatabase {
        return Room.databaseBuilder(
            context,
            AppDatabase::class.java,
            "app_database"
        ).build()
    }
}

@Module
@InstallIn(SingletonComponent::class)
abstract class RepositoryModule {
    
    @Binds
    abstract fun bindUserRepository(
        userRepositoryImpl: UserRepositoryImpl
    ): UserRepository
}

@AndroidEntryPoint
class MainActivity : AppCompatActivity() {
    
    @Inject
    lateinit var userRepository: UserRepository
    
    // 自動的に注入される
}
```

## Claude 活用のヒント

### リファクタリング候補の特定
```
以下のコードでリファクタリングが必要な箇所を特定してください：
[コード]

特に以下の観点で確認：
1. コードの重複
2. 責任の分離が不適切な箇所
3. テストが困難な構造
4. パフォーマンスボトルネック
```

### パターン適用の提案
```
以下のコードに適切なデザインパターンを提案してください：
[問題のあるコード]

現在の問題点：
- [具体的な問題]

制約条件：
- 既存のAPIは変更不可
- Kotlin/Android のベストプラクティスに準拠
```

---
最終更新: 2025-11-30