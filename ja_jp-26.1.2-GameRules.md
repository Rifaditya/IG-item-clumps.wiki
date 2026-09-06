# 名前空間付きGameRulesリファレンス (MC 26.1.2)

本書では、**Minecraft 26.1.2** で **Item Clumps** が登録するすべての名前空間付きGameRulesの完全なリファレンスを提供します。

---

## 📊 GameRulesカテゴリ情報ボックス

| 項目 | 値 |
| :--- | :--- |
| **カテゴリ識別子** | `item_clumps:item_clumps` |
| **ローカライズ名** | `"Item Clumps"` (`gamerule.category.item_clumps.item_clumps`) |
| **登録メソッド** | `DynamicGameRuleManager.registerCategory(...)` (DasikLibrary API) |
| **保存先** | ワールドごとの `level.dat` (`GameRules` CompoundTag) |

---

## 📋 完全なGameRulesリファレンステーブル

| ゲームルール識別子 | 型 | 初期値 | 有効範囲 | 説明とゲームへの影響 |
| :--- | :---: | :---: | :---: | :--- |
| `item_clumps:enable_clumping` | Boolean | `true` | `true` / `false` | メイン切り替え。`true` で地上のアイテムがスタック上限を超えて結合します。 |
| `item_clumps:max_clump_size` | Integer | `9999` | `64` 〜 `2147483647` | 1エンティティあたりの最大アイテム数。 |
| `item_clumps:render_labels` | Boolean | `true` | `true` / `false` | `true` の場合、メガスタックの上に浮遊数量ラベル (例: `丸石 x500`) を表示。 |
| `item_clumps:merge_radius` | Integer | `1` | `1` 〜 `10` | 結合可能な同一アイテムを探索する水平方向の半径 (ブロック単位)。 |

---

## 💻 ゲーム内チャット管理の実行例

### 1. 結合検索半径の調整
```text
/gamerule item_clumps:merge_radius 3
```

### 2. 集約容量の設定
```text
/gamerule item_clumps:max_clump_size 50000
```

### 3. 浮遊数量ラベルの表示切替
```text
/gamerule item_clumps:render_labels false
```

---

## 🔗 関連ドキュメント (MC 26.1.2)
* [[26.1.2 コマンドと管理|ja_jp-26.1.2-Commands-and-Administration]]
* [[26.1.2 設定と GUI|ja_jp-26.1.2-Configuration]]
* [[26.1.2 メガスタック結合メカニクス|ja_jp-26.1.2-Clumping-Mechanics-and-Mega-Stacks]]
