# Minecraft 26.2 文件中心

欢迎查阅由 **Dasik (Rifaditya)** 打造的 **Minecraft 26.2** (`1.0.23+26.2`) 專屬 **Item Clumps** 文件套件。

> 📌 **儲存庫源码聲明**：本 Wiki 中的文件反映了**儲存庫中的当前源程式碼状态**，可能包含领先于 CurseForge 和 Modrinth 上公开釋出版本的最新未釋出提交或開發中功能。

---

## 📊 版本資訊框

| 属性 | 数值 |
| :--- | :--- |
| **目標游戏版本** | Minecraft `26.2` (`>=26.2-`) |
| **模组版本** | `1.0.23+26.2` |
| **模组 ID** | `item_clumps` |
| **設計赛道** | 即时满足系列 (Instant Gratification, IG) |
| **运行環境** | 纯服务端 (`environment: *`) |
| **Java 版本需求** | Java 25+ (`release = 25`) |
| **必需前置相依性** | `fabricloader >=0.19.1`, `fabric-api *`, `dasik-library >=1.8.2` |
| **可选 GUI 库支援** | `yet-another-config-lib *` (YACL v3), `modmenu *` |
| **設定文件路径** | `config/item-clumps.json` |

---

## ⚡ 核心功能快速导航 (MC 26.2)

探索 26.2 版本的完整技术体系与玩法機制：

### 🎮 玩法与底层機制
* [[26.2 巨型堆疊聚合|zh_tw-26.2-Clumping-Mechanics-and-Mega-Stacks]] — 激进物品聚合、碰撞箱擴充、64位整數溢位防護与零堆分配数学演算法。
* [[26.2 智能拾取系統|zh_tw-26.2-Smart-Pickup-and-Inventory-Distribution]] — 单批次原生背包吸納、容量模擬与纯原版堆疊生成。
* [[26.2 漏斗自動化整合|zh_tw-26.2-Hopper-and-Automation-Integration]] — 单物品滴灌抽取 ($2.5\text{ 个/秒}$) 严格保證原版紅石自動化時序。
* [[26.2 消失計時與年齡繼承|zh_tw-26.2-Despawn-Timer-and-Age-Inheritance]] — 最年轻年龄繼承 ($\min(\text{age}_A, \text{age}_B)$) 全面守護高产自動化流水线。
* [[26.2 全息標籤與閾值|zh_tw-26.2-Holographic-Labels-and-Thresholds]] — 原版自定义實體名牌渲染、数量格式化与 `label_min_count` 門控閾值。
* [[26.2 模組相容性|zh_tw-26.2-Compatibility-and-Integrations]] — 磁鐵吸附飞行中状态保護、Stack Size Adjuster 動態協同与生怪塔支援。

### ⚙️ 伺服器管理与設定
* [[26.2 遊戲規則表|zh_tw-26.2-GameRules]] — 全部 5 条命名空间游戏規則完整参考表、默认值、極值範圍及本地化名称。
* [[26.2 指令與管理|zh_tw-26.2-Commands-and-Administration]] — 通过标准 `/gamerule` 指令与游戏規則介面管理（缺省架構政策驗證）。
* [[26.2 進度與統計|zh_tw-26.2-Advancements]] — 通过 `Stats.ITEM_PICKED_UP` 的原版原生統計追蹤（缺省架構政策驗證）。
* [[26.2 設定與介面|zh_tw-26.2-Configuration]] — JSON 設定文件規範、YACL v3 图形介面与新建世界基準默认值。

### 💻 開發者与技术工程
* [[26.2 模組版本守衛|zh_tw-26.2-ModVersionGuard-and-Safety]] — Knot 類別載入器运行时雙階段解析与位元組碼安全守衛。
* [[26.2 架構設計與 Mixin|zh_tw-26.2-Architecture-and-Mixins]] — 包层级架構、Mixin 注入目標 (`ItemEntityMixin`, `HopperBlockEntityMixin`) 与注入切入點。
* [[26.2 開發者設定與建置|zh_tw-26.2-Developer-Setup-and-Building]] — JDK 25 環境搭建、Loom Gradle 建置命令 (`./gradlew build --no-daemon`) 与本地 Maven 釋出。
* [[26.2 API 與附屬整合|zh_tw-26.2-API-and-Addon-Integration]] — 拓展開發模式与 DasikLibrary API 对接。
* [[26.2 常見問題與診斷|zh_tw-26.2-Troubleshooting-and-FAQ]] — 诊断排查步骤、消失疑問解答与基準性能測試。

---

## 🧭 返回中央导航中心
* [[🏠 返回中央总門戶|zh_tw-Home]]
* [[📋 查看跨時代版本矩陣|zh_tw-Version-Compatibility]]
