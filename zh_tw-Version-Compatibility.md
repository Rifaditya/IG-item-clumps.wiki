# 跨時代版本相容性矩陣

本文件提供 **Item Clumps** 目標 Minecraft 版本、运行时環境、建置工具链及相容性边界的全面总览。

> 📌 **儲存庫源码聲明**：本 Wiki 中的文件反映了**儲存庫中的当前源程式碼状态**，可能包含领先于 CurseForge 和 Modrinth 上公开釋出版本的最新未釋出提交或開發中功能。

---

## 🧭 跨時代生命週期矩陣

| Minecraft 基準 | 釋出紀元 | SemVer 標籤 | Java 版本 | Fabric Loader | Fabric API | DasikLibrary | 設定介面提供者 |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **Minecraft 26.2** | 现代主權紀元 | `1.0.23+26.2` | Java 25+ | `>=0.19.1` | `*` (Universal) | `>=1.8.2` | YetAnotherConfigLib v3 (YACL) + ModMenu |
| **Minecraft 26.1.2** | 现代主權紀元 | `1.0.4+26.1.2` | Java 25+ | `>=0.19.1` | `>=0.145.4+26.1.2` | `>=1.6.9+build.22` | Cloth Config v2 + ModMenu |

---

## ⚙️ 建置工具链与環境規範

### Minecraft 26.2 (`Item Clumps 26.2`)
* **Gradle 專案路径**: `Item Clumps v26.2/Item Clumps 26.2`
* **Loom 版本**: `1.15.2` (`id 'net.fabricmc.fabric-loom'`)
* **Gradle Wrapper**: `8.12` / `9.x`
* **Java 目標级别**: Java 25 (`release = 25`, `org.gradle.java.home=E:/JDK25`)
* **`fabric.mod.json` 中的相依性範圍**: 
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
* **运行时版本守衛**: `ModVersionGuard.checkClass("Item Clumps", "net.minecraft.world.entity.item.ItemEntity")`

### Minecraft 26.1.2 (`Item Clumps 26.1`)
* **Gradle 專案路径**: `Item Clumps v26.1/Item Clumps 26.1`
* **Loom 版本**: `1.15.2` (`id 'net.fabricmc.fabric-loom'`)
* **Gradle Wrapper**: `8.12` / `9.x`
* **Java 目標级别**: Java 25 (`release = 25`, `org.gradle.java.home=E:/JDK25`)
* **`fabric.mod.json` 中的相依性範圍**: 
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

## 🏛️ “一罐一版本 (1 Jar, 1 Version)” 鐵律与歸檔結構

遵循严格的模块化釋出規範，每个目標 Minecraft 版本均作为独立的子專案維護，并编译为独立的带標籤 JAR 文件：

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

## 🔗 各版本專屬文件中心

探索特定版本的详细機制、游戏規則与設定指南：
* [[👉 进入 Minecraft 26.2 文件中心|zh_tw-26.2-Home]]
* [[👉 进入 Minecraft 26.1.2 文件中心|zh_tw-26.1.2-Home]]
