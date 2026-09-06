# 故障排除与常见问题 FAQ (MC 26.2)

本文档解答 **Minecraft 26.2** 下 **Item Clumps** 的常见疑问、典型故障排查场景及性能诊断指标。

---

## ❓ 常见问题解答 (FAQ)

### Q1: 连接我服务器的玩家需要安装这个模组吗？
**不需要。** Item Clumps 是**纯服务端模组 (100% server-side only)**。未安装任何模组的原版 Minecraft 客户端均可自由连接，无需安装任何额外模组或资源包。浮空计数标签直接使用原版实体的自定义铭牌原生渲染。

---

### Q2: 为什么我的物品在箱子或背包里不能堆叠到 9,999？
**这是有意设计的。** Item Clumps 严格定位为地面掉落物实体的性能优化模组。我们刻意避免触碰玩家背包或容器的堆叠上限，以确保零背包污染、零合成配方异常，并与原版机制保持 100% 完全兼容。

---

### Q3: 高产刷怪塔会导致聚合物品意外消失吗？
**不会。** Item Clumps 实现了**最年轻年龄继承 (Youngest Age Inheritance)** ($\min(\text{age}_A, \text{age}_B)$)。每当新掉落的物品合并进已有的巨型聚合体时，整个聚合体的消失倒计时都会被重置为 `0`。只要您的农场在持续产生掉落物，物品就绝不会意外消失。

---

### Q4: 静止闲置的聚合物品何时消失？
一旦农场停止运作且聚合体闲置、无新物品汇入，标准原版 5 分钟消失倒计时（$6,000\text{ ticks} = 300\text{秒}$）将正常递减，并自动删除该聚合体以防止长期世界存档过度膨胀。

---

### Q5: 我该如何隐藏浮空的数量标签？
在游戏内运行以下指令：
```text
/gamerule item_clumps:render_labels false
```

---

### Q6: 我可以调整物品需要靠得多近才能聚合吗？
可以！使用 `item_clumps:merge_radius` 游戏规则（有效范围 $1\text{ 至 }10\text{ 格}$）：
```text
/gamerule item_clumps:merge_radius 3
```

---

## 🛠️ 故障诊断排查矩阵

| 问题现象 | 根本原因 | 解决方案 |
| :--- | :--- | :--- |
| **物品未发生聚合** | `item_clumps:enable_clumping` 被设为了 `false` | 执行 `/gamerule item_clumps:enable_clumping true` |
| **标签未显示** | 聚合数量低于最大堆叠或低于 `label_min_count` | 调整 `/gamerule item_clumps:label_min_count -1` |
| **漏斗未抽取物品** | 漏斗容器已满 | 清空漏斗内部背包空间 |
| **物品在飞行中未聚合** | 磁铁模组正在吸附物品 | 预期正常表现，防止飞行轨迹突兀闪烁卡顿 |

---

## 🔗 相关文档 (MC 26.2)
* [[26.2 游戏规则表|zh_cn-26.2-GameRules]]
* [[26.2 消失计时与年龄继承|zh_cn-26.2-Despawn-Timer-and-Age-Inheritance]]
* [[26.2 配置与界面|zh_cn-26.2-Configuration]]
