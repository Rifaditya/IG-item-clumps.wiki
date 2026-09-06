# ホッパーと自動化システムの連携 (MC 26.1.2)

本書では、**Minecraft 26.1.2** におけるホッパー抽出メカニズム、転送速度の整合性、レッドストーン仕分け機の安定性、コンテナ連携を解説します。

---

## 📊 機能情報ボックス

| 項目 | 仕様 |
| :--- | :--- |
| **システム名** | ホッパードリップ抽出エンジン |
| **対象クラス** | `net.minecraft.world.level.block.entity.HopperBlockEntity` |
| **抽出メソッド** | `HopperBlockEntity.addItem(Container, ItemEntity)` |
| **抽出速度** | 8ティックにつき $1$ 個 ($2.5$ 個/秒) |
| **分割処理** | `baseItem.setCount(1)` |
| **自動化互換性** | バニラのレッドストーンアイテム仕分け機・フィルターと100%互換 |

---

## ⚙️ 自動化ドリップ抽出アーキテクチャ

バニラでは、スタック数が $\le 64$ で空きがあればエンティティ全体が一度にホッパーに吸い込まれます。もし5,000個のメガスタックを一度に吸い込ませてしまうと、ホッパーから溢れるか大量のアイテムが消失してしまいます。

Item Clumps は `HopperBlockEntity.addItem` に介入し、**ドリップ抽出 (1個ずつの取り出し)** を適用します:

```
                       ┌────────────────────────────┐
                       │     Hopper Tick Cycle      │
                       │     (Every 8 Game Ticks)   │
                       └─────────────┬──────────────┘
                                     │
                                     ▼
                       ┌────────────────────────────┐
                       │  Is Item Entity Count > 1? │
                       └─────────────┬──────────────┘
                                     │
                    ┌────────────────┴────────────────┐
                    │ (Yes)                           │ (No)
                    ▼                                 ▼
      ┌───────────────────────────┐     ┌───────────────────────────┐
      │ Clone Single Item Slice   │     │ Native Vanilla Extraction │
      │  baseItem = stack.copy()  │     │ (Standard 1-item / stack) │
      │  baseItem.setCount(1)     │     └───────────────────────────┘
      └─────────────┬─────────────┘
                    │
                    ▼
      ┌───────────────────────────┐
      │  Try Insert Into Hopper   │
      │ HopperBlockEntity.addItem │
      └─────────────┬─────────────┘
                    │
           ┌────────┴────────┐
           │                 │
      (Success)           (Failed / Full)
           │                 │
           ▼                 ▼
 ┌───────────────────┐ ┌───────────────┐
 │ Shrink Ground     │ │ Abort Transfer│
 │ Clump by 1;       │ │ Entity Retains│
 │ Refresh Name Tag. │ │ Full Count.   │
 └───────────────────┘ └───────────────┘
```

---

## 💻 実際のJavaソースコード実装

Minecraft 26.1.2 の `HopperBlockEntityMixin.java` より:

```java
@Inject(method = "addItem(Lnet/minecraft/world/Container;Lnet/minecraft/world/entity/item/ItemEntity;)Z", at = @At("HEAD"), cancellable = true)
private static void item_clumps$customHopperExtract(Container container, ItemEntity entity, CallbackInfoReturnable<Boolean> cir) {
    ItemStack itemStack = entity.getItem();
    int count = itemStack.getCount();
    if (count > 1) {
        // Entity is a clump. Extract exactly 1 item.
        ItemStack baseItem = itemStack.copy();
        baseItem.setCount(1);
        
        ItemStack result = HopperBlockEntity.addItem(null, container, baseItem, null);
        if (result.isEmpty()) {
            // Hopper successfully absorbed the 1 item. Shrink entity stack.
            ItemStack originalStack = entity.getItem();
            originalStack.shrink(1);
            entity.setItem(originalStack); // Updates standard item tracker and custom name
            cir.setReturnValue(true);
        } else {
            // Hopper was full or couldn't take it
            cir.setReturnValue(false);
        }
    }
}
```

---

## 🔗 関連ドキュメント (MC 26.1.2)
* [[26.1.2 メガスタック結合メカニクス|ja_jp-26.1.2-Clumping-Mechanics-and-Mega-Stacks]]
* [[26.1.2 デスポーンタイマーと年齢継承|ja_jp-26.1.2-Despawn-Timer-and-Age-Inheritance]]
* [[26.1.2 アーキテクチャと Mixin|ja_jp-26.1.2-Architecture-and-Mixins]]
