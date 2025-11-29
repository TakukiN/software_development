# Submodule統合ガイド

## 概要

独自Androidアプリに共通機能やライブラリをsubmoduleとして組み込む方法と、生成AIがsubmoduleを適切に扱うためのガイドラインです。

## 1. Submodule基本構成

### 1.1 プロジェクト構造
```
main-app/
├── app/                           # メインアプリ
├── submodules/                    # submodule配置ディレクトリ
│   ├── common-ui/                # 共通UIコンポーネント
│   ├── custom-sdk/               # 独自SDK
│   ├── security-module/          # セキュリティ機能
│   └── analytics-module/         # 分析機能
├── settings.gradle
└── .gitmodules
```

### 1.2 .gitmodules設定例
```ini
[submodule "submodules/common-ui"]
    path = submodules/common-ui
    url = https://github.com/company/common-ui.git
    branch = main

[submodule "submodules/custom-sdk"]
    path = submodules/custom-sdk
    url = git@github.com:company/custom-sdk.git
    branch = release/v2.0

[submodule "submodules/security-module"]
    path = submodules/security-module
    url = https://github.com/company/security-module.git
    branch = stable
```

## 2. Submodule追加手順

### 2.1 新規Submodule追加
```bash
# 基本コマンド
git submodule add [repository-url] [path]

# 具体例
git submodule add https://github.com/company/common-ui.git submodules/common-ui

# 特定ブランチを指定して追加
git submodule add -b release/v2.0 https://github.com/company/custom-sdk.git submodules/custom-sdk

# 初期化と更新
git submodule init
git submodule update --recursive
```

### 2.2 settings.gradle設定
```gradle
// settings.gradle
rootProject.name = "MainApp"

include ':app'

// Submodules
include ':common-ui'
project(':common-ui').projectDir = new File(rootDir, 'submodules/common-ui')

include ':custom-sdk'
project(':custom-sdk').projectDir = new File(rootDir, 'submodules/custom-sdk')

include ':security-module'
project(':security-module').projectDir = new File(rootDir, 'submodules/security-module')
```

### 2.3 依存関係追加
```gradle
// app/build.gradle
dependencies {
    // Submodule dependencies
    implementation project(':common-ui')
    implementation project(':custom-sdk')
    implementation project(':security-module')
    
    // その他の依存関係
    implementation 'androidx.core:core-ktx:1.9.0'
}
```

## 3. Submodule種別と設定

### 3.1 UIコンポーネントモジュール
```gradle
// submodules/common-ui/build.gradle
android {
    namespace 'com.company.common.ui'
    
    // リソースプレフィックスを設定（競合回避）
    resourcePrefix 'common_ui_'
    
    buildFeatures {
        viewBinding true
        compose true
    }
}

// 公開するコンポーネント例
// - CustomButton
// - LoadingDialog  
// - ErrorView
```

### 3.2 SDKモジュール
```gradle
// submodules/custom-sdk/build.gradle
android {
    namespace 'com.company.sdk'
    
    defaultConfig {
        minSdkVersion 21
        consumerProguardFiles "consumer-rules.pro"
    }
}

// ProGuard設定
// consumer-rules.pro
-keep class com.company.sdk.** { *; }
-keepattributes *Annotation*
```

### 3.3 セキュリティモジュール
```gradle
// submodules/security-module/build.gradle
android {
    namespace 'com.company.security'
    
    // システム署名が必要な場合
    signingConfigs {
        system {
            storeFile file(SYSTEM_KEYSTORE_PATH)
            storePassword SYSTEM_KEYSTORE_PASSWORD
            keyAlias SYSTEM_KEY_ALIAS
            keyPassword SYSTEM_KEY_PASSWORD
        }
    }
}
```

## 4. Submodule更新管理

### 4.1 更新手順
```bash
# 全submoduleを最新に更新
git submodule update --remote --merge

# 特定のsubmoduleのみ更新
git submodule update --remote submodules/common-ui

# 特定のコミットに固定
cd submodules/custom-sdk
git checkout v2.0.1
cd ../..
git add submodules/custom-sdk
git commit -m "Update custom-sdk to v2.0.1"
```

### 4.2 バージョン管理方針
```markdown
## Submoduleバージョン管理

### 開発環境
- common-ui: develop branch (最新)
- custom-sdk: develop branch
- security-module: develop branch

### ステージング環境
- common-ui: release branch
- custom-sdk: release branch
- security-module: release branch

### 本番環境
- common-ui: v1.2.0 tag
- custom-sdk: v2.0.1 tag
- security-module: v3.1.0 tag
```

## 5. CI/CD設定

### 5.1 GitHub Actions設定例
```yaml
# .github/workflows/build.yml
name: Build with Submodules

on: [push, pull_request]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v3
      with:
        submodules: recursive
        token: ${{ secrets.GITHUB_TOKEN }}
    
    - name: Update submodules
      run: |
        git submodule sync --recursive
        git submodule update --init --recursive
    
    - name: Build
      run: ./gradlew assembleDebug
```

### 5.2 Jenkins設定例
```groovy
pipeline {
    agent any
    
    options {
        // Submodule設定
        checkoutToSubdirectory('.')
    }
    
    stages {
        stage('Checkout') {
            steps {
                checkout([
                    $class: 'GitSCM',
                    branches: [[name: '*/main']],
                    extensions: [[
                        $class: 'SubmoduleOption',
                        disableSubmodules: false,
                        parentCredentials: true,
                        recursiveSubmodules: true,
                        reference: '',
                        trackingSubmodules: false
                    ]],
                    userRemoteConfigs: [[url: 'https://github.com/company/main-app.git']]
                ])
            }
        }
    }
}
```

## 6. トラブルシューティング

### 6.1 よくある問題と解決策
```markdown
## Submoduleが見つからない
原因: 初期化されていない
解決: git submodule init && git submodule update

## Permission denied
原因: アクセス権限がない
解決: 
1. SSH鍵を確認
2. Personal Access Tokenを使用
3. .gitconfigで認証情報を設定

## ビルドエラー（モジュールが見つからない）
原因: settings.gradleの設定ミス
解決: projectDirのパスを確認

## リソース競合
原因: 同じ名前のリソースが存在
解決: resourcePrefixを設定
```

### 6.2 デバッグコマンド
```bash
# Submoduleの状態確認
git submodule status

# Submoduleの詳細情報
git submodule foreach 'echo $path `git rev-parse HEAD`'

# Submoduleの差分確認
git diff --submodule

# Submoduleのログ確認
git log -p --submodule
```

## 7. 生成AI向け情報

### 7.1 Submodule情報テンプレート
```yaml
# submodule-info.yml
submodules:
  - name: common-ui
    path: submodules/common-ui
    purpose: 共通UIコンポーネント提供
    main_classes:
      - CustomButton
      - LoadingDialog
    dependencies:
      - Material Design
      - ConstraintLayout
    
  - name: custom-sdk
    path: submodules/custom-sdk
    purpose: ハードウェア制御SDK
    main_classes:
      - ScannerManager
      - NfcController
    permissions_required:
      - com.company.permission.SCANNER
      - android.permission.NFC
```

### 7.2 利用ガイドライン
```markdown
## Submodule利用時の注意

### DO
- Submoduleのバージョンを確認してから使用
- 公開APIのみを使用
- ドキュメントに従った初期化処理
- エラーハンドリングの実装

### DON'T
- 内部実装に依存したコード
- Submodule内のファイルを直接編集
- 独自のforkを作成
- バージョン指定なしでの更新
```

## 8. Submodule仕様書フォーマット

### 8.1 必須情報
```markdown
# [Submodule名] 仕様書

## 基本情報
- モジュール名: 
- バージョン: 
- 最終更新日: 
- 依存関係: 

## 提供機能
### 機能1
- クラス名: 
- 使用方法: 
- サンプルコード: 

## 初期化
```kotlin
// 初期化コード例
```

## 権限要件
- 必須権限: 
- オプション権限: 

## 制限事項
- 
```

### 8.2 統合チェックリスト
```markdown
## Submodule統合前チェックリスト

### 技術面
- [ ] 最小SDKバージョンの互換性
- [ ] 依存ライブラリの競合確認
- [ ] ProGuard設定の確認
- [ ] リソース名の競合確認

### セキュリティ面
- [ ] 必要な権限の確認
- [ ] セキュリティポリシーへの準拠
- [ ] 暗号化要件の確認

### 運用面
- [ ] 更新頻度の確認
- [ ] サポート体制の確認
- [ ] ライセンスの確認
```