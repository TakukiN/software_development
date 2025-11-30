# ベテラン技術者の知見をAIで活用する技術継承ガイド

## 概要

ベテラン技術者の暗黙知を形式知化し、若手開発者がAIを通じて効率的に活用できる仕組みを構築します。

## 1. 技術継承ドキュメントの体系

### 1.1 知識の分類と優先度

```
veteran-knowledge/
├── 00-mindset/                    # 思考法・判断基準（最優先）
│   ├── problem-solving.md         # 問題解決アプローチ
│   ├── decision-making.md         # 意思決定の基準
│   └── quality-standards.md       # 品質の考え方
│
├── 01-patterns/                   # 頻出パターン・定石（優先度高）
│   ├── error-patterns.md          # よくあるエラーと対処
│   ├── design-patterns.md         # 実践的な設計パターン
│   └── anti-patterns.md           # やってはいけないこと
│
├── 02-experiences/                # 経験・事例（優先度中）
│   ├── project-cases/             # プロジェクト事例
│   ├── trouble-cases/             # トラブル事例
│   └── success-stories/           # 成功事例
│
├── 03-techniques/                 # 具体的な技術・テクニック
│   ├── debugging-tips.md          # デバッグのコツ
│   ├── performance-tuning.md      # パフォーマンス改善
│   └── code-review-points.md      # レビュー観点
│
├── 04-domain-knowledge/           # ドメイン固有知識
│   ├── business-logic.md          # ビジネスロジック
│   ├── industry-specific.md       # 業界特有の知識
│   └── legacy-systems.md          # レガシーシステム
│
└── 05-soft-skills/               # ソフトスキル
    ├── communication.md           # コミュニケーション
    ├── team-work.md              # チーム開発
    └── customer-handling.md       # 顧客対応
```

## 2. ドキュメント作成の順番（技術継承手順）

### Phase 1: 思考の基盤（1-2週目）
**最初に書くべき内容：判断基準と思考プロセス**

#### 1.1 問題解決アプローチ
```markdown
# 問題解決の思考プロセス

## 私の基本的なアプローチ
1. **問題の本質を見極める**
   - 表面的な症状ではなく根本原因を探る
   - 例：「アプリが遅い」→ なぜ遅い？どこが遅い？いつから遅い？

2. **仮説を立てる**
   - 経験から最も可能性の高い原因を推測
   - 例：前回のリリース後から遅い → 新機能のDBクエリが原因？

3. **検証方法を考える**
   - 最小の労力で最大の情報を得る方法
   - 例：まずログを見る → プロファイラ → 実機デバッグ

## 20年の経験から学んだこと
- 急がば回れ：きちんと調査してから着手する
- 思い込みは敵：データで確認する習慣
- 類似パターンの認識：過去の経験を活かす
```

#### 1.2 品質基準
```markdown
# 私の品質基準

## コードの品質
- **読みやすさ > 巧妙さ**
  - 6ヶ月後の自分が理解できるか？
  - 新人が読んで理解できるか？

## 設計の品質
- **変更に強い設計**
  - 要求は必ず変わる前提で設計
  - 疎結合・高凝集の原則

## テストの品質
- **壊れやすい部分を重点的に**
  - 境界値
  - エラーパス
  - 並行処理
```

### Phase 2: パターン認識（3-4週目）
**頻繁に遭遇するパターンと対処法**

#### 2.1 エラーパターン集
```markdown
# よくあるエラーパターンと対処法

## パターン1: NullPointerException
### 発生しやすい状況
- APIレスポンスの処理
- データベースからの取得値
- Intentからのデータ受け取り

### 私の対処法
```kotlin
// ❌ よくある間違い
val name = user.profile.name // profileがnullの可能性

// ✅ 安全な書き方
val name = user.profile?.name ?: "Unknown"
```

### 予防のコツ
- Nullable型を明示的に使う
- Elvis演算子を活用
- 早期returnで異常系を処理
```

#### 2.2 設計パターンの実践
```markdown
# 実際のプロジェクトで使える設計パターン

## Repository パターンの実装例

### なぜ使うのか
- データソースの切り替えが容易（開発/本番）
- テストがしやすい
- ビジネスロジックとデータアクセスの分離

### 実装のポイント
```kotlin
// インターフェースで抽象化
interface UserRepository {
    suspend fun getUser(id: String): User?
    suspend fun saveUser(user: User)
}

// 実装は用途に応じて切り替え
class RemoteUserRepository : UserRepository { /* API通信 */ }
class LocalUserRepository : UserRepository { /* ローカルDB */ }
class MockUserRepository : UserRepository { /* テスト用 */ }
```

### 落とし穴と対策
- キャッシュの不整合 → 明確な無効化ルール
- エラーハンドリング → Repository層で吸収
```

### Phase 3: 実体験の共有（5-6週目）
**具体的なプロジェクト経験と学び**

#### 3.1 トラブル事例
```markdown
# プロジェクトX でのメモリリーク事例

## 状況
- リリース後、特定の端末でOOM（Out of Memory）が多発
- 再現条件が不明確

## 調査プロセス
1. クラッシュレポートの分析
   - 特定のActivityで発生
   - 画像を多く扱う画面

2. メモリプロファイラでの調査
   - Bitmapが解放されていない
   - 静的変数での参照が原因

## 解決策
```kotlin
// ❌ 問題のあったコード
companion object {
    var cachedBitmap: Bitmap? = null // Activityより長生き
}

// ✅ 修正後
class ImageCache {
    private val cache = LruCache<String, Bitmap>(maxSize)
    // 適切なライフサイクル管理
}
```

## 学んだ教訓
- 静的変数でのUI要素の保持は危険
- メモリリークは累積する前に対処
- プロファイラの使い方を身につける重要性
```

### Phase 4: 実践的テクニック（7-8週目）
**日々の開発で使える具体的なテクニック**

#### 4.1 デバッグテクニック
```markdown
# 効率的なデバッグ手法

## ログ出力の技術
```kotlin
// 私のログ出力ルール
class Logger {
    companion object {
        private const val TAG = "MyApp"
        
        fun d(message: String) {
            if (BuildConfig.DEBUG) {
                Log.d(TAG, "${getLocation()} $message")
            }
        }
        
        private fun getLocation(): String {
            val element = Thread.currentThread().stackTrace[4]
            return "${element.fileName}:${element.lineNumber}"
        }
    }
}
```

## 二分探索デバッグ
- 問題箇所を半分ずつ絞り込む
- コメントアウトで範囲を特定
- 最小再現コードを作る

## ブレークポイントの活用
- 条件付きブレークポイント
- ログブレークポイント（停止しない）
- 例外ブレークポイント
```

### Phase 5: ドメイン知識（9-10週目）
**業界・プロジェクト固有の知識**

#### 5.1 ビジネスロジックの背景
```markdown
# 決済システムの設計思想

## なぜこの仕様なのか
### 二重課金防止の仕組み
- ユニークな取引IDの生成
- 冪等性の保証
- タイムアウトとリトライの設計

## 歴史的経緯
- v1.0: シンプルな同期処理 → 問題：タイムアウト多発
- v2.0: 非同期化 → 問題：状態管理が複雑
- v3.0: イベント駆動 → 現在の形

## 触ってはいけない部分
- レガシー決済API：他システムとの依存関係
- 特定の計算ロジック：法規制対応
```

### Phase 6: ソフトスキル（11-12週目）
**技術以外の重要なスキル**

#### 6.1 ステークホルダーとのコミュニケーション
```markdown
# 非技術者への説明方法

## 技術的な問題を伝える時
### アンチパターン
「APIのレスポンスが遅くてタイムアウトしています」

### 良い伝え方
「お客様がボタンを押してから画面が変わるまでに
30秒以上かかってしまい、エラーになっています。
原因はサーバーの処理能力不足で、対策として...」

## 工数見積もりの伝え方
- バッファを含める理由を説明
- リスクを明確に伝える
- 段階的リリースの提案
```

## 3. AIへの活用方法

### 3.1 コンテキストとして提供
```markdown
## Claudeへの指示例

ベテラン技術者の知見を参照してください：
- veteran-knowledge/00-mindset/problem-solving.md
- veteran-knowledge/01-patterns/error-patterns.md

この知見に基づいて、[具体的な問題] について
アドバイスしてください。
```

### 3.2 Q&A形式での活用
```markdown
Q: このエラーはどう対処すべきですか？
A: veteran-knowledge/01-patterns/error-patterns.md の
   パターン3を参照してください。類似のケースです。
```

## 4. ドキュメント作成のコツ

### 4.1 書き方のポイント
- **具体例を多く含める**：抽象論より実例
- **失敗談も含める**：なぜその方法が良いのか
- **判断基準を明確に**：どう考えて決定したか
- **更新日時を記載**：技術は変化するため

### 4.2 若手が使いやすい形式
- **問題 → 解決のパターン**で構成
- **コードサンプル**は動作するものを
- **図解**があると理解しやすい
- **チェックリスト**で確認可能に

## 5. 継続的な改善

### 5.1 フィードバックループ
```mermaid
graph LR
    A[ベテランが書く] --> B[若手が使う]
    B --> C[質問・疑問]
    C --> D[ドキュメント改善]
    D --> A
```

### 5.2 定期的な棚卸し
- 月1回：よく参照される項目の確認
- 四半期：内容の更新・追加
- 年1回：体系の見直し