# [プロジェクト名] デザインシステム

## 1. デザイン原則

### 1.1 コアバリュー
- **原則1**: [例：シンプルさ - 必要最小限の要素で最大の価値を]
- **原則2**: [例：一貫性 - どの画面でも同じ操作感]
- **原則3**: [例：アクセシビリティ - すべてのユーザーが使える]

### 1.2 ブランドアイデンティティ
- **ミッション**: 
- **ビジョン**: 
- **トーン&マナー**: 

## 2. カラーパレット

### 2.1 プライマリカラー
```kotlin
// Light Theme
val light_primary = Color(0xFF[HEX])
val light_onPrimary = Color(0xFF[HEX])
val light_primaryContainer = Color(0xFF[HEX])
val light_onPrimaryContainer = Color(0xFF[HEX])

// Dark Theme
val dark_primary = Color(0xFF[HEX])
val dark_onPrimary = Color(0xFF[HEX])
val dark_primaryContainer = Color(0xFF[HEX])
val dark_onPrimaryContainer = Color(0xFF[HEX])
```

### 2.2 セカンダリカラー
```kotlin
// Light Theme
val light_secondary = Color(0xFF[HEX])
val light_onSecondary = Color(0xFF[HEX])

// Dark Theme
val dark_secondary = Color(0xFF[HEX])
val dark_onSecondary = Color(0xFF[HEX])
```

### 2.3 セマンティックカラー
```kotlin
// Status Colors
val error = Color(0xFFB00020)
val warning = Color(0xFFFFA000)
val success = Color(0xFF4CAF50)
val info = Color(0xFF2196F3)
```

## 3. タイポグラフィ

### 3.1 フォントファミリー
```kotlin
val CustomFontFamily = FontFamily(
    Font(R.font.custom_regular, FontWeight.Normal),
    Font(R.font.custom_medium, FontWeight.Medium),
    Font(R.font.custom_bold, FontWeight.Bold)
)
```

### 3.2 テキストスタイル
```kotlin
val CustomTypography = Typography(
    // Display
    displayLarge = TextStyle(
        fontFamily = CustomFontFamily,
        fontWeight = FontWeight.Bold,
        fontSize = 57.sp,
        lineHeight = 64.sp
    ),
    displayMedium = TextStyle(
        fontFamily = CustomFontFamily,
        fontWeight = FontWeight.Bold,
        fontSize = 45.sp,
        lineHeight = 52.sp
    ),
    
    // Headline
    headlineLarge = TextStyle(
        fontFamily = CustomFontFamily,
        fontWeight = FontWeight.Bold,
        fontSize = 32.sp,
        lineHeight = 40.sp
    ),
    
    // Body
    bodyLarge = TextStyle(
        fontFamily = CustomFontFamily,
        fontWeight = FontWeight.Normal,
        fontSize = 16.sp,
        lineHeight = 24.sp
    ),
    
    // Label
    labelMedium = TextStyle(
        fontFamily = CustomFontFamily,
        fontWeight = FontWeight.Medium,
        fontSize = 12.sp,
        lineHeight = 16.sp
    )
)
```

## 4. スペーシングシステム

### 4.1 基本単位
```kotlin
object Spacing {
    val xs = 4.dp   // 極小
    val s = 8.dp    // 小
    val m = 16.dp   // 中
    val l = 24.dp   // 大
    val xl = 32.dp  // 特大
    val xxl = 48.dp // 超特大
}
```

### 4.2 パディング規則
```kotlin
// コンポーネント内部
val contentPadding = PaddingValues(
    horizontal = Spacing.m,
    vertical = Spacing.s
)

// 画面余白
val screenPadding = PaddingValues(
    all = Spacing.m
)
```

## 5. コンポーネントライブラリ

### 5.1 ボタン
```kotlin
// Primary Button
@Composable
fun PrimaryButton(
    text: String,
    onClick: () -> Unit,
    modifier: Modifier = Modifier,
    enabled: Boolean = true
) {
    Button(
        onClick = onClick,
        modifier = modifier
            .fillMaxWidth()
            .height(56.dp),
        enabled = enabled,
        colors = ButtonDefaults.buttonColors(
            containerColor = MaterialTheme.colorScheme.primary
        ),
        shape = RoundedCornerShape(8.dp)
    ) {
        Text(text)
    }
}

// Secondary Button
@Composable
fun SecondaryButton(
    text: String,
    onClick: () -> Unit,
    modifier: Modifier = Modifier
) {
    OutlinedButton(
        onClick = onClick,
        modifier = modifier.fillMaxWidth(),
        border = BorderStroke(
            width = 1.dp,
            color = MaterialTheme.colorScheme.primary
        )
    ) {
        Text(text)
    }
}
```

### 5.2 テキストフィールド
```kotlin
@Composable
fun CustomTextField(
    value: String,
    onValueChange: (String) -> Unit,
    label: String,
    modifier: Modifier = Modifier,
    errorText: String? = null
) {
    Column(modifier = modifier) {
        OutlinedTextField(
            value = value,
            onValueChange = onValueChange,
            label = { Text(label) },
            modifier = Modifier.fillMaxWidth(),
            isError = errorText != null,
            singleLine = true
        )
        errorText?.let {
            Text(
                text = it,
                color = MaterialTheme.colorScheme.error,
                style = MaterialTheme.typography.labelSmall,
                modifier = Modifier.padding(start = Spacing.xs)
            )
        }
    }
}
```

### 5.3 カード
```kotlin
@Composable
fun CustomCard(
    modifier: Modifier = Modifier,
    content: @Composable ColumnScope.() -> Unit
) {
    Card(
        modifier = modifier,
        shape = RoundedCornerShape(12.dp),
        elevation = CardDefaults.cardElevation(defaultElevation = 4.dp)
    ) {
        Column(
            modifier = Modifier.padding(Spacing.m),
            content = content
        )
    }
}
```

## 6. アイコンガイドライン

### 6.1 サイズ規定
```kotlin
object IconSize {
    val small = 18.dp
    val medium = 24.dp  // デフォルト
    val large = 32.dp
    val xlarge = 48.dp
}
```

### 6.2 使用例
```kotlin
@Composable
fun ActionIcon(
    icon: ImageVector,
    contentDescription: String,
    onClick: () -> Unit,
    size: Dp = IconSize.medium
) {
    IconButton(onClick = onClick) {
        Icon(
            imageVector = icon,
            contentDescription = contentDescription,
            modifier = Modifier.size(size)
        )
    }
}
```

## 7. アニメーション仕様

### 7.1 デュレーション
```kotlin
object AnimationDuration {
    const val FAST = 150
    const val NORMAL = 300
    const val SLOW = 500
}
```

### 7.2 イージング
```kotlin
object AnimationEasing {
    val StandardEasing = FastOutSlowInEasing
    val EnterEasing = LinearOutSlowInEasing
    val ExitEasing = FastOutLinearInEasing
}
```

## 8. レスポンシブ対応

### 8.1 ブレークポイント
```kotlin
enum class DeviceType {
    PHONE,      // < 600dp
    TABLET_SMALL, // 600-840dp
    TABLET_LARGE, // 840-1200dp
    DESKTOP     // > 1200dp
}

@Composable
fun getDeviceType(): DeviceType {
    val configuration = LocalConfiguration.current
    return when {
        configuration.screenWidthDp < 600 -> DeviceType.PHONE
        configuration.screenWidthDp < 840 -> DeviceType.TABLET_SMALL
        configuration.screenWidthDp < 1200 -> DeviceType.TABLET_LARGE
        else -> DeviceType.DESKTOP
    }
}
```

### 8.2 アダプティブレイアウト例
```kotlin
@Composable
fun AdaptiveContent() {
    when (getDeviceType()) {
        DeviceType.PHONE -> PhoneLayout()
        DeviceType.TABLET_SMALL -> TabletCompactLayout()
        DeviceType.TABLET_LARGE -> TabletExpandedLayout()
        DeviceType.DESKTOP -> DesktopLayout()
    }
}
```

## 9. アクセシビリティガイドライン

### 9.1 最小要件
- タッチターゲット: 48dp × 48dp以上
- テキストコントラスト比: 4.5:1以上（通常テキスト）
- 大きいテキストコントラスト比: 3:1以上

### 9.2 実装チェックリスト
- [ ] すべてのインタラクティブ要素にcontentDescription
- [ ] 論理的なフォーカス順序
- [ ] キーボードナビゲーション対応
- [ ] スクリーンリーダー対応テスト済み

## 10. 使用例とベストプラクティス

### 10.1 画面構成の基本パターン
```kotlin
@Composable
fun StandardScreen(
    title: String,
    onBackClick: (() -> Unit)? = null,
    floatingActionButton: @Composable (() -> Unit)? = null,
    content: @Composable (PaddingValues) -> Unit
) {
    Scaffold(
        topBar = {
            TopAppBar(
                title = { Text(title) },
                navigationIcon = onBackClick?.let {
                    {
                        IconButton(onClick = it) {
                            Icon(Icons.Default.ArrowBack, "戻る")
                        }
                    }
                }
            )
        },
        floatingActionButton = floatingActionButton,
        content = content
    )
}
```

### 10.2 Do's and Don'ts

**Do's ✅**
- 一貫したスペーシングを使用
- セマンティックカラーを適切に使用
- アクセシビリティを考慮

**Don'ts ❌**
- ハードコードされた値の使用
- カスタムカラーの乱用
- 小さすぎるタッチターゲット

---

最終更新: [日付]
バージョン: 1.0