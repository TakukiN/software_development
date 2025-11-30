# Android アプリデザインの基礎

## 1. Material Design（マテリアルデザイン）

### 概要
GoogleがAndroid 5.0 (Lollipop)から導入したデザインシステム。現在はMaterial 3（Material You）が最新。

### 主要コンセプト
- **Material Theming**: ブランドに合わせたカスタマイズ
- **Motion**: 意味のあるアニメーション
- **Elevation**: 影を使った階層表現
- **Color System**: ダイナミックカラーとカラーパレット

### リソース
- [Material Design公式](https://m3.material.io/)
- [Material Design Components](https://material.io/components)

## 2. Jetpack Compose UI

### 概要
Androidの最新UIツールキット。宣言的UIでモダンなアプリ開発が可能。

### 特徴
```kotlin
@Composable
fun MyScreen() {
    Surface(
        modifier = Modifier.fillMaxSize(),
        color = MaterialTheme.colorScheme.background
    ) {
        Column {
            Text("Hello, Compose!")
            Button(onClick = { /* Action */ }) {
                Text("Click me")
            }
        }
    }
}
```

### コンポーネント
- **Layout**: Box, Column, Row, ConstraintLayout
- **Material Components**: Button, Card, TextField, TopAppBar
- **State Management**: remember, mutableStateOf

## 3. デザインシステムの構成要素

### 3.1 カラーシステム
```kotlin
// Material 3 カラースキーム
val md_theme_light_primary = Color(0xFF6750A4)
val md_theme_light_onPrimary = Color(0xFFFFFFFF)
val md_theme_light_primaryContainer = Color(0xFFEADDFF)
val md_theme_light_onPrimaryContainer = Color(0xFF21005D)
```

### 3.2 タイポグラフィ
```kotlin
val Typography = Typography(
    displayLarge = TextStyle(
        fontFamily = FontFamily.Default,
        fontWeight = FontWeight.Normal,
        fontSize = 57.sp,
        lineHeight = 64.sp,
        letterSpacing = (-0.25).sp
    ),
    headlineMedium = TextStyle(
        fontFamily = FontFamily.Default,
        fontWeight = FontWeight.Normal,
        fontSize = 28.sp,
        lineHeight = 36.sp,
        letterSpacing = 0.sp
    )
)
```

### 3.3 シェイプ（形状）
```kotlin
val Shapes = Shapes(
    small = RoundedCornerShape(4.dp),
    medium = RoundedCornerShape(8.dp),
    large = RoundedCornerShape(16.dp)
)
```

## 4. レイアウト原則

### 4.1 レスポンシブデザイン
- **Compact** (< 600dp): スマートフォン
- **Medium** (600-840dp): 小型タブレット
- **Expanded** (> 840dp): 大型タブレット、折りたたみ端末

### 4.2 アダプティブレイアウト
```kotlin
@Composable
fun AdaptiveLayout() {
    val windowSizeClass = calculateWindowSizeClass()
    
    when (windowSizeClass.widthSizeClass) {
        WindowWidthSizeClass.Compact -> CompactLayout()
        WindowWidthSizeClass.Medium -> MediumLayout()
        WindowWidthSizeClass.Expanded -> ExpandedLayout()
    }
}
```

## 5. アイコンとイラスト

### 5.1 Material Icons
- **Filled**: 塗りつぶし
- **Outlined**: アウトライン
- **Rounded**: 角丸
- **Two-tone**: 2トーン
- **Sharp**: シャープ

### 5.2 カスタムアイコン
- SVG形式を推奨
- Vector Drawableとして実装
- 24dp × 24dpが標準サイズ

## 6. アニメーションとトランジション

### 6.1 基本的なアニメーション
```kotlin
val alpha by animateFloatAsState(
    targetValue = if (visible) 1f else 0f,
    animationSpec = tween(durationMillis = 300)
)
```

### 6.2 共有要素遷移
```kotlin
AnimatedVisibility(
    visible = expanded,
    enter = expandVertically(),
    exit = shrinkVertically()
) {
    // コンテンツ
}
```

## 7. アクセシビリティ

### 7.1 基本要件
- **コンテンツの説明**: contentDescription
- **タッチターゲット**: 最小48dp × 48dp
- **色のコントラスト比**: 最小4.5:1（通常テキスト）
- **フォーカス順序**: 論理的な順序

### 7.2 実装例
```kotlin
Button(
    onClick = { /* action */ },
    modifier = Modifier.semantics {
        contentDescription = "送信ボタン"
    }
) {
    Text("送信")
}
```

## 8. ダークテーマ

### 8.1 実装
```kotlin
@Composable
fun MyTheme(
    darkTheme: Boolean = isSystemInDarkTheme(),
    content: @Composable () -> Unit
) {
    val colorScheme = when {
        darkTheme -> DarkColorScheme
        else -> LightColorScheme
    }
    
    MaterialTheme(
        colorScheme = colorScheme,
        typography = Typography,
        content = content
    )
}
```

## 9. デザインツール

### 9.1 デザインツール
- **Figma**: Material 3 Design Kit対応
- **Sketch**: Material Theme Editor
- **Adobe XD**: Material Design plugin

### 9.2 プロトタイピング
- **Figma**: インタラクティブプロトタイプ
- **InVision**: 画面遷移プロトタイプ
- **Marvel**: 簡易プロトタイプ

## 10. 独自端末向けカスタマイズ

### 10.1 カスタムテーマ
```kotlin
// 独自端末向けカスタムカラー
object CustomColors {
    val brandPrimary = Color(0xFF123456)
    val brandSecondary = Color(0xFF789ABC)
}

// カスタムコンポーネント
@Composable
fun CustomButton(
    onClick: () -> Unit,
    modifier: Modifier = Modifier,
    content: @Composable RowScope.() -> Unit
) {
    Button(
        onClick = onClick,
        colors = ButtonDefaults.buttonColors(
            containerColor = CustomColors.brandPrimary
        ),
        modifier = modifier,
        content = content
    )
}
```

### 10.2 特殊なフォームファクター
- **折りたたみ端末**: ヒンジ位置の考慮
- **デュアルスクリーン**: 画面をまたぐレイアウト
- **車載端末**: 大きなタッチターゲット
- **ウェアラブル**: 円形画面対応

## まとめ

Androidアプリのデザインは、Material Designを基礎としながら、以下を考慮することが重要：

1. **一貫性**: システム全体での統一感
2. **使いやすさ**: 直感的な操作
3. **アクセシビリティ**: すべてのユーザーが使える
4. **パフォーマンス**: 軽快な動作
5. **ブランド**: 独自性の表現

これらの要素をバランスよく組み合わせることで、優れたユーザー体験を提供できます。