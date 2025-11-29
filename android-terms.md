# Android開発用語集

## 開発環境

### Android Studio
Googleが提供するAndroidアプリ開発用の公式IDE（統合開発環境）。
[公式サイト](https://developer.android.com/studio)

### SDK-NDK
- **SDK (Software Development Kit)**: Androidアプリ開発に必要なツールセット
- **NDK (Native Development Kit)**: C/C++でネイティブコード開発するためのツール
[詳細情報](https://developer.android.com/studio/projects/install-ndk)

### Emulator
実機なしでアプリをテストできるAndroid仮想デバイス。
[使い方ガイド](https://developer.android.com/studio/run/emulator)

### Git
分散型バージョン管理システム。ソースコードの変更履歴を管理。
[公式サイト](https://git-scm.com/)

### API Level
AndroidのAPIバージョンを示す番号。各Androidバージョンに対応。
[APIレベル一覧](https://developer.android.com/studio/releases/platforms)

## デザイン

### Persona
ターゲットユーザーの典型的な人物像を具体化したもの。

### Material Design
Googleが提唱するデザインガイドライン。
[公式ガイド](https://material.io/design)

### Figma
UIデザイン・プロトタイピングツール。
[公式サイト](https://www.figma.com/)

## アーキテクチャ

### MVVM
Model-View-ViewModelの略。UIとビジネスロジックを分離するアーキテクチャパターン。

**構成要素：**
- **Model**: データとビジネスロジックを担当（データベース、API通信、データ処理）
- **View**: UI表示を担当（Activity、Fragment、Composable）
- **ViewModel**: ViewとModelの仲介役。UIに必要なデータを保持・加工

**特徴：**
- データバインディングによりViewとViewModelを疎結合に
- ViewModelは画面回転などの構成変更でも生き残る
- テストがしやすい（ViewModelは純粋なKotlin/Javaクラス）

**実装例：**
```kotlin
// ViewModel
class UserViewModel : ViewModel() {
    private val _userData = MutableLiveData<User>()
    val userData: LiveData<User> = _userData
    
    fun loadUser(id: String) {
        // Modelからデータ取得
    }
}

// View (Activity)
class UserActivity : AppCompatActivity() {
    private val viewModel: UserViewModel by viewModels()
    
    override fun onCreate(savedInstanceState: Bundle?) {
        // ViewModelのデータを監視
        viewModel.userData.observe(this) { user ->
            // UI更新
        }
    }
}
```

[詳細説明](https://developer.android.com/jetpack/guide)

### Activity-Fragment
- **Activity**: アプリの画面を表す基本コンポーネント
- **Fragment**: 画面の一部を構成する再利用可能なコンポーネント
[公式ドキュメント](https://developer.android.com/guide/components/activities/intro-activities)

### Jetpack Compose
宣言的UIツールキット。従来のXMLレイアウトの代替。
[公式ガイド](https://developer.android.com/jetpack/compose)

### ViewModel
UIに関連するデータを保持・管理するクラス。画面回転でもデータを保持。
[使い方](https://developer.android.com/topic/libraries/architecture/viewmodel)

### Repository
データソースを抽象化し、データアクセスを一元管理するパターン。

## データ管理

### Room
SQLiteデータベースの抽象化レイヤー。ORMライブラリ。
[公式ドキュメント](https://developer.android.com/training/data-storage/room)

### SharedPreferences
キー・バリュー形式で簡単なデータを保存する仕組み。
[使い方](https://developer.android.com/training/data-storage/shared-preferences)

## ビルド・依存関係

### Gradle
Androidプロジェクトのビルド自動化ツール。依存関係も管理。
[公式サイト](https://gradle.org/)

### ProGuard-R8
- **ProGuard**: コード難読化・最適化ツール
- **R8**: ProGuardの後継。より高速で効率的
[詳細情報](https://developer.android.com/studio/build/shrink-code)

## テスト

### JUnit
Javaの単体テストフレームワーク。
[公式サイト](https://junit.org/junit5/)

### Mockito
モックオブジェクトを作成するフレームワーク。
[公式サイト](https://site.mockito.org/)

### Espresso
Android UIテスト自動化フレームワーク。
[公式ガイド](https://developer.android.com/training/testing/espresso)

## リリース

### APK-AAB
- **APK (Android Package Kit)**: Androidアプリの配布形式
- **AAB (Android App Bundle)**: Google Play推奨の新しい配布形式
[詳細説明](https://developer.android.com/guide/app-bundle)

### Play Console
Google Play Storeでアプリを公開・管理するための開発者向けツール。
[公式サイト](https://play.google.com/console)

## 監視・分析

### Firebase Performance
アプリのパフォーマンスを監視・分析するサービス。
[公式ドキュメント](https://firebase.google.com/docs/perf-mon)