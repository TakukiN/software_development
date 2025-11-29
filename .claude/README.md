# .claude フォルダ - Claudeコンテキスト管理

## 概要
このフォルダは、Claude AIが効率的にプロジェクトを理解し、適切な支援を提供できるよう、必要な情報を構造化して管理します。

## フォルダ構成

```
.claude/
├── CLAUDE.md                    # ⭐ プロジェクト固有ルール（最重要）
├── README.md                    # 📖 このファイル
├── context-priority.yml         # 📊 読み込み優先度設定
├── 01-project-basics/          # 🎯 プロジェクト基本情報
├── 02-device-specific/         # 📱 端末固有情報
├── 03-architecture/            # 🏗️ アーキテクチャ
├── 04-apis/                    # 🔌 API/SDK
├── 05-configurations/          # ⚙️ 設定
├── 06-testing/                 # 🧪 テスト
├── 07-troubleshooting/         # 🔧 トラブルシューティング
└── 99-archive/                 # 📦 アーカイブ
```

## クイックスタート

### 1. Claudeへの初回指示
```
以下のドキュメントを読み込んでください：
- .claude/CLAUDE.md
- .claude/01-project-basics/
- .claude/02-device-specific/current-device.md

これらに基づいて開発支援を行います。
```

### 2. タスク別の読み込み

#### 🆕 新機能開発
```
コンテキスト: .claude/03-architecture/, .claude/04-apis/
タスク: [機能説明]
```

#### 🐛 バグ修正
```
コンテキスト: .claude/07-troubleshooting/
問題: [バグ内容]
```

#### 🎨 UI開発
```
コンテキスト: .claude/02-device-specific/, .claude/03-architecture/
要件: [UI要件]
```

## ドキュメント更新時の注意

1. **CLAUDE.md** は常に最新に保つ
2. 更新日時を必ず記載
3. 矛盾する情報がないか確認
4. 不要な情報は99-archiveへ移動

## 便利なコマンド

```bash
# 最近更新されたドキュメントを確認
find .claude -type f -name "*.md" -mtime -7

# ドキュメントサイズを確認
du -sh .claude/*

# 特定のキーワードを検索
grep -r "独自SDK" .claude/
```

## メンテナンススケジュール

- 日次: CLAUDE.mdの確認
- 週次: デバイス固有情報の更新確認
- 月次: 全体構成の見直し
- 四半期: アーカイブ整理

---
最終更新: 2024-01-15