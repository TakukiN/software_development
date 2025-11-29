# プロジェクト構造ガイド

## 標準プロジェクト構造

```
app-name/
├── app/                          # メインアプリケーションモジュール
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/com/company/appname/
│   │   │   │   ├── data/         # データ層
│   │   │   │   │   ├── local/   # ローカルDB、SharedPreferences
│   │   │   │   │   ├── remote/  # API通信
│   │   │   │   │   └── repository/  # リポジトリパターン実装
│   │   │   │   ├── domain/      # ビジネスロジック層
│   │   │   │   │   ├── model/   # ドメインモデル
│   │   │   │   │   └── usecase/ # ユースケース
│   │   │   │   ├── presentation/    # プレゼンテーション層
│   │   │   │   │   ├── ui/      # Activity, Fragment, Composable
│   │   │   │   │   ├── viewmodel/   # ViewModelクラス
│   │   │   │   │   └── theme/   # テーマ、スタイル
│   │   │   │   ├── di/          # 依存性注入（Hilt/Dagger）
│   │   │   │   ├── util/        # ユーティリティクラス
│   │   │   │   └── Application.kt   # Applicationクラス
│   │   │   ├── res/             # リソースファイル
│   │   │   │   ├── layout/      # XMLレイアウト
│   │   │   │   ├── values/      # 文字列、色、寸法
│   │   │   │   ├── drawable/    # 画像リソース
│   │   │   │   └── raw/         # その他のリソース
│   │   │   └── AndroidManifest.xml
│   │   ├── test/                 # ユニットテスト
│   │   └── androidTest/          # UIテスト
│   └── build.gradle              # モジュールレベルGradle
├── buildSrc/                     # ビルドロジック
│   └── src/main/kotlin/
│       └── Dependencies.kt       # 依存関係定義
├── gradle/
│   └── wrapper/                  # Gradleラッパー
├── docs/                         # プロジェクトドキュメント
├── scripts/                      # ビルド・デプロイスクリプト
├── .gitignore
├── build.gradle                  # プロジェクトレベルGradle
├── gradle.properties
├── settings.gradle
└── README.md
```

## 各ディレクトリの役割

### データ層 (`data/`)
- **local/**: データベース、キャッシュ、SharedPreferences
- **remote/**: APIクライアント、レスポンスモデル
- **repository/**: データソースの抽象化

### ドメイン層 (`domain/`)
- **model/**: ビジネスエンティティ
- **usecase/**: ビジネスロジックのカプセル化

### プレゼンテーション層 (`presentation/`)
- **ui/**: 画面コンポーネント
- **viewmodel/**: UI状態管理
- **theme/**: アプリ全体のスタイリング

## マルチモジュール構成（大規模プロジェクト）

```
app-name/
├── app/                          # メインアプリ
├── core/                         # 共通モジュール
│   ├── core-ui/                 # 共通UIコンポーネント
│   ├── core-data/               # 共通データ層
│   └── core-util/               # 共通ユーティリティ
├── features/                     # 機能別モジュール
│   ├── feature-login/           # ログイン機能
│   ├── feature-home/            # ホーム画面
│   └── feature-settings/        # 設定画面
└── build-logic/                  # ビルド設定
```

## ファイル配置ルール

### パッケージ構成
- 機能別にグループ化（feature-based）
- 各機能は独立したパッケージ
- 共通コンポーネントは`common`パッケージ

### リソース命名
- レイアウト: `activity_*`, `fragment_*`, `item_*`
- 文字列: `<feature>_<description>`
- 画像: `ic_*`（アイコン）, `img_*`（画像）

## 独自端末向け追加構造

```
app-name/
├── custom-sdk/                   # 独自SDK関連
│   ├── libs/                    # SDKライブラリファイル
│   ├── docs/                    # SDK使用方法
│   └── sample/                  # サンプルコード
├── system-app/                   # システムアプリ固有
│   ├── aidl/                    # AIDLインターフェース
│   ├── permissions/             # カスタム権限定義
│   └── signing/                 # 署名関連
└── hardware/                     # ハードウェア連携
    ├── scanner/                 # バーコードスキャナー
    └── nfc/                     # NFC関連
```

## 生成AI向け注意事項

### DO
- 標準的な構造に従う
- 各層の責任を明確に分離
- 機能ごとにパッケージを分ける
- テストコードは対応するソースと同じ構造

### DON'T
- 層をまたいだ直接参照
- 巨大なファイル（300行以上）
- 不明確なパッケージ名
- リソースの重複

## 新規ファイル作成時のチェックリスト

1. 適切なディレクトリに配置されているか
2. 命名規則に従っているか
3. パッケージ構造が正しいか
4. 必要な権限が定義されているか
5. テストファイルも作成したか