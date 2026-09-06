# ホログラフィックラベル (MC 26.1.2)

本書では、**Minecraft 26.1.2** における浮遊数量インジケーターシステムと、バニラクライアントでのネイティブなネームタグ描画について解説します。

---

## 📊 機能情報ボックス

| 項目 | 仕様 |
| :--- | :--- |
| **システム名** | サーバーサイド・ホログラフィックネームタグ表示 |
| **描画方式** | バニラ標準のカスタムネームタグ (`setCustomName` / `setCustomNameVisible`) |
| **クライアントMOD必要？** | **不要** (バニラクライアントで100%表示可能) |
| **ラベルの形式** | `<アイテム名> x<数量>` (例: `ダイヤモンド x128`, `オークの原木 x500`) |
| **表示ルール** | $\text{count} > \text{maxStackSize}$ で表示 (丸石なら $> 64$) |
| **表示切替GameRule** | `item_clumps:render_labels` (初期値: `true`) |

---

## 🏷️ バニラクライアントでの浮遊ラベル描画の仕組み

Item Clumps はバニラのネームタグ描画機能を活用しています:

```
                      ┌───────────────────────────────┐
                      │ Ground Item Stack Size Changes│
                      └───────────────┬───────────────┘
                                      │
                                      ▼
                      ┌───────────────────────────────┐
                      │  Is render_labels Enabled?    │
                      │  Does count > maxStackSize?   │
                      └───────────────┬───────────────┘
                                      │
                     ┌────────────────┴────────────────┐
                     │ (Yes)                           │ (No)
                     ▼                                 ▼
       ┌───────────────────────────┐     ┌───────────────────────────┐
       │ Set Entity Custom Name    │     │ Clear Entity Custom Name  │
       │ setCustomName(name xCount)│     │ setCustomName(null)       │
       │ setCustomNameVisible(true)│     │ setCustomNameVisible(false│
       └─────────────┬─────────────┘     └───────────────────────────┘
                     │
                     ▼
       ┌───────────────────────────┐
       │ SyncedEntityData Packet   │
       │ Sent to all nearby clients│
       └─────────────┬─────────────┘
                     │
                     ▼
       ┌───────────────────────────┐
       │ Vanilla Client Renders    │
       │ Clean Floating Name Tag!  │
       └───────────────────────────┘
```

---

## 💻 実際のJavaソースコード実装

Minecraft 26.1.2 の `ItemEntityMixin.java` より:

```java
private void item_clumps$updateVanillaNameTag() {
    if (this.level() == null || this.level().isClientSide()) return;
    ItemStack stack = this.getItem();
    if (stack.isEmpty()) {
        this.setCustomName(null);
        this.setCustomNameVisible(false);
        return;
    }

    int count = stack.getCount();
    int maxStack = stack.getMaxStackSize();
    if (DynamicGameRuleManager.getBoolean(this.level(), ItemClumpsFabric.RENDER_LABELS) && count > maxStack) {
        Component name = stack.getItemName().copy().append(" x" + count);
        if (!this.hasCustomName() || !this.getCustomName().getString().equals(name.getString())) {
            this.setCustomName(name);
            this.setCustomNameVisible(true);
        }
    } else {
        if (this.hasCustomName()) {
            this.setCustomName(null);
            this.setCustomNameVisible(false);
        }
    }
}

@Inject(method = "tick", at = @At("HEAD"))
private void item_clumps$onTick(CallbackInfo ci) {
    if (!this.level().isClientSide()) {
        this.item_clumps$updateVanillaNameTag();
    }
}

@Inject(method = "setItem", at = @At("TAIL"))
private void item_clumps$onSetItem(ItemStack itemStack, CallbackInfo ci) {
    if (!this.level().isClientSide()) {
        this.item_clumps$updateVanillaNameTag();
    }
}
```

---

## 🔗 関連ドキュメント (MC 26.1.2)
* [[26.1.2 メガスタック結合メカニクス|ja_jp-26.1.2-Clumping-Mechanics-and-Mega-Stacks]]
* [[26.1.2 GameRules 一覧表|ja_jp-26.1.2-GameRules]]
* [[26.1.2 アーキテクチャと Mixin|ja_jp-26.1.2-Architecture-and-Mixins]]
