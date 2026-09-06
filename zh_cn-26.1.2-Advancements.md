# 进度与统计追踪 (MC 26.1.2)

本文档详细说明 **Minecraft 26.1.2** 上 **Item Clumps** 的进度集成、统计触发器、数据包兼容性以及缺省架构政策验证。

---

## 📊 特性信息框

| 属性 | 数值 |
| :--- | :--- |
| **自定义进度** | **无**（缺省政策验证：直接依赖原版 Minecraft 进度） |
| **统计引擎** | `net.minecraft.stats.Stats.ITEM_PICKED_UP` |
| **触发调用** | `player.awardStat(Stats.ITEM_PICKED_UP.get(item), addedCount)` |
| **数据包兼容性** | 100% 兼容准则触发器 (`minecraft:inventory_changed`) |

---

## 📜 缺省架构政策与原版依赖说明

> 📌 **缺省政策验证**：Item Clumps **未**打包自定义进度树（模组 JAR 中不存在 `data/item_clumps/advancement/*.json` 文件）。作为一个纯粹的性能与体验优化模组，它完全依赖原版 Minecraft 的进度与统计追踪系统。

---

## 📈 原版统计与判定触发分发

当玩家走过包含数百个物品的巨型聚合体时，模组会批量分发物品并派发原版统计奖励：

```java
// ItemEntityMixin.java (MC 26.1.2)
player.take(this, added);
player.awardStat(net.minecraft.stats.Stats.ITEM_PICKED_UP.get(baseItem.getItem()), added);
```

---

## 🔗 相关文档 (MC 26.1.2)
* [[26.1.2 智能拾取系统|zh_cn-26.1.2-Smart-Pickup-and-Inventory-Distribution]]
* [[26.1.2 架构设计与 Mixin|zh_cn-26.1.2-Architecture-and-Mixins]]
