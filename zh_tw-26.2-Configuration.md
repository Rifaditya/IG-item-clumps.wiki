# 設定与 GUI 介面集成 (MC 26.2)

本文件详细介绍 **Minecraft 26.2** 下 **Item Clumps** 的設定文件結構、YACL v3 介面集成、ModMenu 入口点及世界优先级規則。

---

## 📊 設定資訊框

| 属性 | 数值 |
| :--- | :--- |
| **設定文件路径** | `config/item-clumps.json` |
| **文件格式** | JSON（由 DasikLibrary `ConfigHelper` 管理） |
| **当前結構版本** | `configVersion: 1` |
| **图形設定介面支援** | YetAnotherConfigLib v3 (YACL) 通过 ModMenu |
| **類別載入隔離** | 延迟反射隔離 (`GuiHelper.getOptionalYaclFactory`) |
| **优先级準則** | 設定文件定义**新建世界默认值**；现有世界以 **GameRules** 为准 |

---

## ⚠️ 全局設定与活跃世界优先级規則

> ⚠️ **重要提示**：修改 `config/item-clumps.json` 或在 ModMenu 介面中调整設定，仅会定义**新建世界**的基线默认值。若要调整现有活跃世界的設定，请在游戏内使用 `/gamerule` 指令或原版游戏規則编辑介面。

---

## 📄 JSON 文件格式規範 (`config/item-clumps.json`)

```json
{
  "configVersion": 1,
  "enableClumping": true,
  "maxClumpSize": 9999,
  "renderLabels": true,
  "mergeRadius": 1,
  "labelMinCount": -1
}
```

### 字段定义說明

| JSON 键 | 类型 | 默认值 | 描述說明 |
| :--- | :---: | :---: | :--- |
| `configVersion` | 整數 | `1` | 内部結構版本迁移追蹤标识。 |
| `enableClumping` | 布尔值 | `true` | 开启或关闭掉落物巨型堆疊聚合功能。 |
| `maxClumpSize` | 整數 | `9999` | 单个聚合實體的物品数量硬上限 ($64\text{ 至 }2,147,483,647$)。 |
| `renderLabels` | 布尔值 | `true` | 在聚合体上方渲染原版浮空自定义名牌数量。 |
| `mergeRadius` | 整數 | `1` | 水平方块搜索聚合半径 ($1\text{ 至 }10\text{ 格}$)。 |
| `labelMinCount` | 整數 | `-1` | 数量標籤显示门槛閾值 (`-1` = 原版最大堆疊数)。 |

---

## 🖥️ 图形設定介面 (YACL v3 & ModMenu)

Item Clumps 通过 **YetAnotherConfigLib (YACL v3)** 和 **ModMenu** 提供了可选的客户端設定屏幕：

```
+-------------------------------------------------------------------------+
|                       ITEM CLUMPS CONFIGURATION                         |
|                                                                         |
|  [ General Settings ]                                                   |
|                                                                         |
|  Enable Clumping ............................................ [ ON ]    |
|  When true, ground items aggressively merge into mega-stacks.          |
|                                                                         |
|  Max Clump Size ............................................. [ 9999 ]  |
|  The hard cap on items per entity. (Hidden if Stack Size Adjuster on)   |
|                                                                         |
|  Render Labels .............................................. [ ON ]    |
|  Renders holographic count above item clumps.                           |
|                                                                         |
|  Merge Radius ................................... [───●──────────] (1)  |
|  Horizontal block search radius (1-10 blocks).                          |
|                                                                         |
|  Label Min Count ............................................ [ -1 ]    |
|  Minimum item count before label displays (-1 for vanilla max stack).   |
|                                                                         |
|  [ Cancel ]                                            [ Save & Quit ]  |
+-------------------------------------------------------------------------+
```

### 安全的延迟類別載入保障
为确保模组絕不會在专用服务端或未安装 YACL/ModMenu 的客户端上发生類別載入崩溃，介面实例化被完全隔離在 `GuiHelper.getOptionalYaclFactory` 之后：

```java
// ModMenuIntegration.java (MC 26.2)
public class ModMenuIntegration implements ModMenuApi {
    @Override
    public ConfigScreenFactory<?> getModConfigScreenFactory() {
        return GuiHelper.getOptionalYaclFactory(
            "item_clumps",
            "net.instantgratification.item_clumps.config.YaclScreenHelper",
            "createScreen"
        );
    }
}
```

---

## 🔗 相关文件 (MC 26.2)
* [[26.2 遊戲規則表|zh_tw-26.2-GameRules]]
* [[26.2 模組相容性|zh_tw-26.2-Compatibility-and-Integrations]]
* [[26.2 架構設計與 Mixin|zh_tw-26.2-Architecture-and-Mixins]]
