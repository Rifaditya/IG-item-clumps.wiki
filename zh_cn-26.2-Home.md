# Minecraft 26.2 文档中心

欢迎查阅由 **Dasik (Rifaditya)** 打造的 **Minecraft 26.2** (`1.0.23+26.2`) 专属 **Item Clumps** 文档套件。

> 📌 **仓库源码声明**：本 Wiki 中的文档反映了**仓库中的当前源代码状态**，可能包含领先于 CurseForge 和 Modrinth 上公开发布版本的最新未发布提交或开发中功能。

---

## 📊 版本信息框

| 属性 | 数值 |
| :--- | :--- |
| **目标游戏版本** | Minecraft `26.2` (`>=26.2-`) |
| **模组版本** | `1.0.23+26.2` |
| **模组 ID** | `item_clumps` |
| **设计赛道** | 即时满足系列 (Instant Gratification, IG) |
| **运行环境** | 纯服务端 (`environment: *`) |
| **Java 版本需求** | Java 25+ (`release = 25`) |
| **必需前置依赖** | `fabricloader >=0.19.1`, `fabric-api *`, `dasik-library >=1.8.2` |
| **可选 GUI 库支持** | `yet-another-config-lib *` (YACL v3), `modmenu *` |
| **配置文件路径** | `config/item-clumps.json` |

---

## ⚡ 核心功能快速导航 (MC 26.2)

探索 26.2 版本的完整技术体系与玩法机制：

### 🎮 玩法与底层机制
* [[26.2 巨型堆叠聚合|zh_cn-26.2-Clumping-Mechanics-and-Mega-Stacks]] — 激进物品聚合、碰撞箱扩充、64位整数溢出防护与零堆分配数学算法。
* [[26.2 智能拾取系统|zh_cn-26.2-Smart-Pickup-and-Inventory-Distribution]] — 单批次原生背包吸纳、容量模拟与纯原版堆叠生成。
* [[26.2 漏斗自动化集成|zh_cn-26.2-Hopper-and-Automation-Integration]] — 单物品滴灌抽取 ($2.5\text{ 个/秒}$) 严格保证原版红石自动化时序。
* [[26.2 消失计时与年龄继承|zh_cn-26.2-Despawn-Timer-and-Age-Inheritance]] — 最年轻年龄继承 ($\min(\text{age}_A, \text{age}_B)$) 全面守护高产自动化流水线。
* [[26.2 全息标签与阈值|zh_cn-26.2-Holographic-Labels-and-Thresholds]] — 原版自定义实体铭牌渲染、数量格式化与 `label_min_count` 门控阈值。
* [[26.2 模组兼容性|zh_cn-26.2-Compatibility-and-Integrations]] — 磁铁吸附飞行中状态保护、Stack Size Adjuster 动态协同与刷怪塔支持。

### ⚙️ 服务器管理与配置
* [[26.2 游戏规则表|zh_cn-26.2-GameRules]] — 全部 5 条命名空间游戏规则完整参考表、默认值、极值范围及本地化名称。
* [[26.2 指令与管理|zh_cn-26.2-Commands-and-Administration]] — 通过标准 `/gamerule` 指令与游戏规则界面管理（缺省架构政策验证）。
* [[26.2 进度与统计|zh_cn-26.2-Advancements]] — 通过 `Stats.ITEM_PICKED_UP` 的原版原生统计追踪（缺省架构政策验证）。
* [[26.2 配置与界面|zh_cn-26.2-Configuration]] — JSON 配置文件规范、YACL v3 图形界面与新建世界基准默认值。

### 💻 开发者与技术工程
* [[26.2 模组版本守卫|zh_cn-26.2-ModVersionGuard-and-Safety]] — Knot 类加载器运行时双阶解析与字节码安全守卫。
* [[26.2 架构设计与 Mixin|zh_cn-26.2-Architecture-and-Mixins]] — 包层级架构、Mixin 注入目标 (`ItemEntityMixin`, `HopperBlockEntityMixin`) 与注入切入点。
* [[26.2 开发者配置与构建|zh_cn-26.2-Developer-Setup-and-Building]] — JDK 25 环境搭建、Loom Gradle 构建命令 (`./gradlew build --no-daemon`) 与本地 Maven 发布。
* [[26.2 API 与附属集成|zh_cn-26.2-API-and-Addon-Integration]] — 拓展开发模式与 DasikLibrary API 对接。
* [[26.2 常见问题与诊断|zh_cn-26.2-Troubleshooting-and-FAQ]] — 诊断排查步骤、消失疑问解答与基准性能测试。

---

## 🧭 返回中央导航中心
* [[🏠 返回中央总门户|zh_cn-Home]]
* [[📋 查看跨时代版本矩阵|zh_cn-Version-Compatibility]]
