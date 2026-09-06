# 全息浮空标签 (MC 26.1.2)

本文档详细介绍 **Minecraft 26.1.2** 下 **Item Clumps** 的全息浮空计数指示器系统及纯原版客户端铭牌渲染机制。

---

## 📊 特性信息框

| 属性 | 技术规格 |
| :--- | :--- |
| **系统名称** | 服务端全息铭牌提供器 |
| **渲染策略** | 原版原生自定义实体铭牌 (`setCustomName` / `setCustomNameVisible`) |
| **需要客户端模组？** | **否**（100% 由原版未装模组客户端直接渲染） |
| **标签格式规范** | `<物品名称> x<数量>`（如 `钻石 x128`、`橡木原木 x500`） |
| **阈值规则** | 当 $\text{count} > \text{maxStackSize}$ 时显示（如圆石 $> 64$） |
| **显示开关游戏规则** | `item_clumps:render_labels`（默认：`true`） |

---

## 🏷️ 浮空标签在原版客户端上的渲染机制

Item Clumps 直接借用原版 Minecraft 自带的实体自定义铭牌系统：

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

## 💻 真实源码实现参考

源自 Minecraft 26.1.2 的 `ItemEntityMixin.java`：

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

## 🔗 相关文档 (MC 26.1.2)
* [[26.1.2 巨型堆叠聚合|zh_cn-26.1.2-Clumping-Mechanics-and-Mega-Stacks]]
* [[26.1.2 游戏规则表|zh_cn-26.1.2-GameRules]]
* [[26.1.2 架构设计与 Mixin|zh_cn-26.1.2-Architecture-and-Mixins]]
