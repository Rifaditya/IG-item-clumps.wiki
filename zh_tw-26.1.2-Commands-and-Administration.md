# 指令与管理 (MC 26.1.2)

本文件详细說明 **Minecraft 26.1.2** 上 **Item Clumps** 的伺服器管理、权限节点、指令语法以及缺省架構政策驗證。

---

## 📊 管理資訊框

| 属性 | 数值 |
| :--- | :--- |
| **指令引擎** | 原版 Minecraft 游戏規則 (`/gamerule`) |
| **所需权限等级** | 2 级 (OP / 伺服器管理员 / 單人开启作弊) |
| **自定义 Brigadier 指令** | **无**（缺省政策驗證：相依性原版 `/gamerule`） |
| **执行端** | 服务端 / 集成服务端控制台与聊天栏 |

---

## 📜 缺省架構政策与架構設計說明

> 📌 **缺省政策驗證**：Item Clumps 有意省略了自定义 Brigadier 指令子树（例如没有自定义 `/itemclumps` 根指令）。所有管理功能 100% 整合进原版 Minecraft 的 `GameRules` 引擎中。

---

## 🛠️ 指令语法与数值查询

### 1. 查询当前生效数值
```text
/gamerule item_clumps:enable_clumping
/gamerule item_clumps:max_clump_size
/gamerule item_clumps:merge_radius
/gamerule item_clumps:render_labels
```

### 2. 修改游戏規則数值
```text
/gamerule item_clumps:enable_clumping <true|false>
/gamerule item_clumps:max_clump_size <integer>
/gamerule item_clumps:merge_radius <integer (1-10)>
/gamerule item_clumps:render_labels <true|false>
```

---

## 🔗 相关文件 (MC 26.1.2)
* [[26.1.2 遊戲規則表|zh_tw-26.1.2-GameRules]]
* [[26.1.2 設定與介面|zh_tw-26.1.2-Configuration]]
* [[26.1.2 常見問題與診斷|zh_tw-26.1.2-Troubleshooting-and-FAQ]]
