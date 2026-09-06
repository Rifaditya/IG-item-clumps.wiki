# コマンドとサーバー管理 (MC 26.1.2)

本書では、**Minecraft 26.1.2** におけるサーバー管理、権限ノード、コマンド構文、および不在ポリシーの検証について解説します。

---

## 📊 管理情報ボックス

| 項目 | 値 |
| :--- | :--- |
| **コマンドエンジン** | バニラのゲームルール (`/gamerule`) |
| **必要な権限レベル** | レベル2 (OP / サーバー管理者 / チート許可) |
| **独自コマンドツリー** | **なし** (不在ポリシー確認済み: `/gamerule` に統合) |
| **実行サイド** | サーバー側 / 統合サーバーコンソールおよびチャット |

---

## 📜 不在ポリシーとアーキテクチャ通知

> 📌 **不在ポリシーの確認**: Item Clumpsは独自のBrigadierコマンドサブツリー (`/itemclumps` など) を意図的に排除しています。すべての管理機能はバニラの `GameRules` エンジンに完全に統合されています。

---

## 🛠️ コマンド構文とクエリ

### 1. 現在値の確認
```text
/gamerule item_clumps:enable_clumping
/gamerule item_clumps:max_clump_size
/gamerule item_clumps:merge_radius
/gamerule item_clumps:render_labels
```

### 2. 値の変更
```text
/gamerule item_clumps:enable_clumping <true|false>
/gamerule item_clumps:max_clump_size <integer>
/gamerule item_clumps:merge_radius <integer (1-10)>
/gamerule item_clumps:render_labels <true|false>
```

---

## 🔗 関連ドキュメント (MC 26.1.2)
* [[26.1.2 GameRules 一覧表|ja_jp-26.1.2-GameRules]]
* [[26.1.2 設定と GUI|ja_jp-26.1.2-Configuration]]
* [[26.1.2 FAQ と診断|ja_jp-26.1.2-Troubleshooting-and-FAQ]]
