# 消失计时与年龄继承 (MC 26.2)

本文档深入解析 **Minecraft 26.2** 下 **Item Clumps** 的掉落物消失生命周期、Tick换算数学、最年轻年龄继承规则与自动化农场保护机制。

---

## 📊 特性信息框

| 属性 | 技术规格 |
| :--- | :--- |
| **系统名称** | 最年轻寿命消失保护器 |
| **原版消失阈值** | $6,000\text{ ticks}$（$300\text{ 秒} = 5.0\text{ 分钟}$） |
| **年龄继承规则** | $\text{age}_{\text{merged}} = \min(\text{age}_A, \text{age}_B)$（保留最年轻年龄） |
| **拾取延迟规则** | $\text{pickupDelay}_{\text{merged}} = \max(\text{pickupDelay}_A, \text{pickupDelay}_B)$（保留最长冷却时间） |
| **目标字段** | `ItemEntity.age` 与 `ItemEntity.pickupDelay` |
| **闲置消失行为** | 无新物品合并时，标准 5 分钟倒计时递减 |

---

## ⏳ Tick 与秒数换算数学

在 Minecraft 中，实体计时器以每秒 20 个 tick 运行：

$$1\text{ second} = 20\text{ ticks}$$
$$1\text{ minute} = 60\text{ seconds} = 1,200\text{ ticks}$$
$$5\text{ minutes} = 300\text{ seconds} = 6,000\text{ ticks}$$

在原版 Minecraft 中，`ItemEntity` 每个游戏 tick 会将内部 `age` 字段加 1。当 $\text{age} \ge 6000$ 时，该物品会从世界上被永久清除。

---

## 🛡️ 最年轻掉落物安全继承保护

在 Item Clumps 中两个物品合并时，留存的实体会执行：

$$\text{age}_{\text{merged}} = \min(\text{age}_{\text{this}}, \text{age}_{\text{other}})$$

```
  Existing Ground Clump                           Newly Dropped Item
  - Count: 500 Cobblestone                       - Count: 1 Cobblestone
  - Age: 5,800 ticks (4m 50s old)                - Age: 0 ticks (Brand new)
                 │                                              │
                 └──────────────────────┬───────────────────────┘
                                        │ (Item Clumps Merging)
                                        ▼
                           Merged Mega-Stack Entity
                           - Count: 501 Cobblestone
                           - Age: min(5800, 0) = 0 ticks (Fresh 5-minute timer)
```

### 为什么这能保护高产农场
* **原版寿命机制的缺陷**：在原版中，若您的收集装置较慢，当新掉落的物品合并进较旧的物品时，如果宿主实体已经存在了 4 分 50 秒，新物品将在 10 秒后一起被清除。
* **Item Clumps 的解决方案**：在活跃的刷怪塔、自动树场或采石场钻机流水线中，源源不断的物品流会不断将聚合实体的年龄刷新为 `0`。只要农场在持续产出，**物品就绝不会意外消失**。
* **静止清理机制**：一旦农场停止产出且聚合堆静止在地面，年龄计时器会不受阻碍地从 $0$ 递增到 $6000$，在静止 5 分钟后安全清除未收集的物品，防止世界存档无限膨胀。

---

## 🛑 拾取延迟冷却安全机制

为防止玩家误按 Q 键丢出物品后瞬间又被自己吸回背包，Minecraft 为掉落物设定了 `pickupDelay`（通常为 40 ticks = 2 秒）。

当物品合并时：

$$\text{pickupDelay}_{\text{merged}} = \max(\text{pickupDelay}_{\text{this}}, \text{pickupDelay}_{\text{other}})$$

这确保了当玩家特意把手持物品扔到已有聚合体上时，整个聚合体不会立即吸回背包，直到拾取冷却完全结束。

---

## 💻 真实源码实现参考

源自 Minecraft 26.2 的 `ItemEntityMixin.java`：

```java
// During Complete or Partial Merging:
this.pickupDelay = Math.max(this.pickupDelay, ((ItemEntityMixin)(Object)other).pickupDelay);
this.age = Math.min(this.age, ((ItemEntityMixin)(Object)other).age);
```

---

## 🔗 相关文档 (MC 26.2)
* [[26.2 巨型堆叠聚合|zh_cn-26.2-Clumping-Mechanics-and-Mega-Stacks]]
* [[26.2 漏斗自动化集成|zh_cn-26.2-Hopper-and-Automation-Integration]]
* [[26.2 架构设计与 Mixin|zh_cn-26.2-Architecture-and-Mixins]]
