# メガスタック集約メカニズム (MC 26.1.2)

本書では、**Minecraft 26.1.2** における地上アイテムの集約、検索半径の計算、エンティティ結合の技術的・数学的解説を提供します。

---

## 📊 機能情報ボックス

| 項目 | 仕様 |
| :--- | :--- |
| **システム名** | 地上アイテム・メガスタック集約エンジン |
| **対象クラス** | `net.minecraft.world.entity.item.ItemEntity` |
| **初期結合上限** | `9,999` 個 (最大 $2,147,483,647$ 個まで設定可能) |
| **探索半径 ($r$)** | 水平 $1$ 〜 $10$ ブロック (初期値: $1$ ブロック) |
| **半径注入** | `AABB.inflate(DDD)` への `@ModifyArgs` |
| **制御ゲームルール** | `item_clumps:enable_clumping`, `item_clumps:max_clump_size`, `item_clumps:merge_radius` |

---

## ⚙️ メガスタック集約の仕組み

バニラでは各tickで `mergeWithNeighbours()` が呼ばれますが、スタック数が `itemStack.getMaxStackSize()` (通常64) を超える結合は禁止されています。

Item Clumps は `ItemEntityMixin.java` を介してこの制限を解除し、データコンポーネントの安全性を完全に維持します。

```
                  ┌──────────────────────────────┐
                  │    ItemEntity A Ticks In     │
                  └──────────────┬───────────────┘
                                 │
                                 ▼
                  ┌──────────────────────────────┐
                  │     Feasibility Check        │
                  │  - Matching player target?   │
                  │  - Identical DataComponents? │
                  └──────────────┬───────────────┘
                                 │ (Pass)
                                 ▼
                  ┌──────────────────────────────┐
                  │   Combine Stacks Math Check  │
                  └──────────────┬───────────────┘
                                 │
                 ┌───────────────┴───────────────┐
                 │                               │
    thisCount + otherCount <= maxClump    thisCount + otherCount > maxClump
                 │                               │
                 ▼                               ▼
       ┌───────────────────┐           ┌───────────────────┐
       │   Complete Merge  │           │   Partial Merge   │
       │ Larger absorbs    │           │ Fill entity A to  │
       │ smaller entity;   │           │ maxClumpSize;     │
       │ Younger age kept. │           │ B keeps remainder.│
       └───────────────────┘           └───────────────────┘
```

---

## 📐 数学公式と高精度計算

### 1. 水平バウンディングボックスの拡張 (`@ModifyArgs`)
$$\text{args.set}(0, r), \quad \text{args.set}(2, r)$$

ここで:
* $r = \text{DynamicGameRuleManager}.\text{getInt}(\text{level}, \text{MERGE\_RADIUS}) \in [1, 10]$ ブロック。
* 垂直方向のインデックス ($1$) は変更されず、階層間のアイテム分離が厳格に保たれます。

### 2. アイテム数量移動の計算式
* **完全吸収 ($S \le \text{maxClumpSize}$)**:
  $$\text{count}_{\text{merged}} = \text{thisCount} + \text{otherCount}$$
* **部分吸収 ($S > \text{maxClumpSize}$)**:
  $$\Delta = \text{maxClumpSize} - \text{thisCount}$$
  $$\text{thisCount}' = \text{maxClumpSize}, \quad \text{otherCount}' = \text{otherCount} - \Delta$$

---

## 💻 実際のJavaソースコード実装

Minecraft 26.1.2 の `ItemEntityMixin.java` より:

```java
@ModifyArgs(method = "mergeWithNeighbours", at = @At(value = "INVOKE", target = "Lnet/minecraft/world/phys/AABB;inflate(DDD)Lnet/minecraft/world/phys/AABB;"))
private void item_clumps$modifySearchRadius(Args args) {
    if (DynamicGameRuleManager.getBoolean(this.level(), ItemClumpsFabric.ENABLE_CLUMPING)) {
        double radius = DynamicGameRuleManager.getInt(this.level(), ItemClumpsFabric.MERGE_RADIUS);
        args.set(0, radius);
        args.set(2, radius);
    }
}

@Inject(method = "tryToMerge", at = @At("HEAD"), cancellable = true)
private void item_clumps$customMerge(ItemEntity other, CallbackInfo ci) {
    if (!DynamicGameRuleManager.getBoolean(this.level(), ItemClumpsFabric.ENABLE_CLUMPING)) return;

    ItemStack thisStack = this.getItem();
    ItemStack otherStack = other.getItem();

    if (!Objects.equals(this.target, ((ItemEntityMixin)(Object)other).target) || 
        !ItemStack.isSameItemSameComponents(thisStack, otherStack)) {
        return;
    }

    int thisCount = thisStack.getCount();
    int otherCount = otherStack.getCount();
    int maxClump = DynamicGameRuleManager.getInt(this.level(), ItemClumpsFabric.MAX_CLUMP_SIZE);

    if (thisCount + otherCount > maxClump) {
        int spaceLeft = maxClump - thisCount;
        if (spaceLeft > 0) {
            thisStack.setCount(maxClump);
            this.setItem(thisStack);
            otherStack.setCount(otherCount - spaceLeft);
            other.setItem(otherStack);
        }
        ci.cancel();
        return;
    }

    // Full Merge: larger stack absorbs the smaller stack
    if (otherCount < thisCount) {
        thisStack.setCount(thisCount + otherCount);
        this.setItem(thisStack);
        this.pickupDelay = Math.max(this.pickupDelay, ((ItemEntityMixin)(Object)other).pickupDelay);
        this.age = Math.min(this.age, ((ItemEntityMixin)(Object)other).age);
        other.discard();
    } else {
        otherStack.setCount(thisCount + otherCount);
        other.setItem(otherStack);
        ((ItemEntityMixin)(Object)other).pickupDelay = Math.max(((ItemEntityMixin)(Object)other).pickupDelay, this.pickupDelay);
        ((ItemEntityMixin)(Object)other).age = Math.min(((ItemEntityMixin)(Object)other).age, this.age);
        this.discard();
    }
    ci.cancel();
}
```

---

## 🔗 関連ドキュメント (MC 26.1.2)
* [[26.1.2 スマート回収システム|ja_jp-26.1.2-Smart-Pickup-and-Inventory-Distribution]]
* [[26.1.2 デスポーンタイマーと年齢継承|ja_jp-26.1.2-Despawn-Timer-and-Age-Inheritance]]
* [[26.1.2 GameRules 一覧表|ja_jp-26.1.2-GameRules]]
* [[26.1.2 アーキテクチャと Mixin|ja_jp-26.1.2-Architecture-and-Mixins]]
