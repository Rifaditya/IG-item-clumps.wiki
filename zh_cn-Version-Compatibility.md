# 跨时代版本兼容性矩阵

本文档提供 **Item Clumps** 目标 Minecraft 版本、运行时环境、构建工具链及兼容性边界的全面总览。

> 📌 **仓库源码声明**：本 Wiki 中的文档反映了**仓库中的当前源代码状态**，可能包含领先于 CurseForge 和 Modrinth 上公开发布版本的最新未发布提交或开发中功能。

---

## 🧭 跨时代生命周期矩阵

| Minecraft 基准 | 发布纪元 | SemVer 标签 | Java 版本 | Fabric Loader | Fabric API | DasikLibrary | 配置界面提供者 |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **Minecraft 26.2** | 现代主权纪元 | `1.0.23+26.2` | Java 25+ | `>=0.19.1` | `*` (Universal) | `>=1.8.2` | YetAnotherConfigLib v3 (YACL) + ModMenu |
| **Minecraft 26.1.2** | 现代主权纪元 | `1.0.4+26.1.2` | Java 25+ | `>=0.19.1` | `>=0.145.4+26.1.2` | `>=1.6.9+build.22` | Cloth Config v2 + ModMenu |

---

## ⚙️ 构建工具链与环境规范

### Minecraft 26.2 (`Item Clumps 26.2`)
* **Gradle 项目路径**: `Item Clumps v26.2/Item Clumps 26.2`
* **Loom 版本**: `1.15.2` (`id 'net.fabricmc.fabric-loom'`)
* **Gradle Wrapper**: `8.12` / `9.x`
* **Java 目标级别**: Java 25 (`release = 25`, `org.gradle.java.home=E:/JDK25`)
* **`fabric.mod.json` 中的依赖范围**: 
  ```json
  "depends": {
    "fabricloader": ">=0.19.1",
    "minecraft": ">=26.2-",
    "java": ">=25",
    "fabric-api": "*",
    "dasik-library": ">=1.8.2"
  },
  "suggests": {
    "yet-another-config-lib": "*",
    "modmenu": "*"
  }
  ```
* **运行时版本守卫**: `ModVersionGuard.checkClass("Item Clumps", "net.minecraft.world.entity.item.ItemEntity")`

### Minecraft 26.1.2 (`Item Clumps 26.1`)
* **Gradle 项目路径**: `Item Clumps v26.1/Item Clumps 26.1`
* **Loom 版本**: `1.15.2` (`id 'net.fabricmc.fabric-loom'`)
* **Gradle Wrapper**: `8.12` / `9.x`
* **Java 目标级别**: Java 25 (`release = 25`, `org.gradle.java.home=E:/JDK25`)
* **`fabric.mod.json` 中的依赖范围**: 
  ```json
  "depends": {
    "fabricloader": ">=0.19.1",
    "minecraft": ">=26.1.2",
    "java": ">=25",
    "fabric-api": ">=0.145.4+26.1.2",
    "dasik-library": ">=1.6.9+build.22"
  },
  "suggests": {
    "cloth-config": "*",
    "modmenu": "*"
  }
  ```

---

## 🏛️ “一罐一版本 (1 Jar, 1 Version)” 铁律与归档结构

遵循严格的模块化发布规范，每个目标 Minecraft 版本均作为独立的子项目维护，并编译为独立的带标签 JAR 文件：

```
Instant Gratification Collection/Item Clumps/
├── Archive Jar of all versions/
│   ├── item-clumps-1.0.4+26.1.2.jar
│   └── item-clumps-1.0.23+26.2.jar
├── Item Clumps v26.1/
│   └── Item Clumps 26.1/
│       └── build/libs/item-clumps-1.0.4+26.1.2.jar
└── Item Clumps v26.2/
    └── Item Clumps 26.2/
        └── build/libs/item-clumps-1.0.23+26.2.jar
```

---

## 🔗 各版本专属文档中心

探索特定版本的详细机制、游戏规则与配置指南：
* [[👉 进入 Minecraft 26.2 文档中心|zh_cn-26.2-Home]]
* [[👉 进入 Minecraft 26.1.2 文档中心|zh_cn-26.1.2-Home]]
