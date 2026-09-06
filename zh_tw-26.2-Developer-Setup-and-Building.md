# 開發者環境搭建与源码建置 (MC 26.2)

本文件详细介绍 **Minecraft 26.2** 下 **Item Clumps** 的 JDK 25 工具链搭建、Loom Gradle 設定、编译建置指令与開發環境工作流程。

---

## 📊 工具链与建置要求資訊框

| 工具 | 所需版本 | 設定說明 |
| :--- | :--- | :--- |
| **Java 開發套件 (JDK)** | Java 25+ | 通过 `org.gradle.java.home=E:/JDK25` 設定 |
| **Fabric Loom** | `1.15.2` | 原生非混淆运行时（无 `mappings` 块） |
| **Gradle Wrapper** | `8.12` / `9.x` | Windows 上务必添加 `--no-daemon` 建置 |
| **Fabric Loader** | `>=0.19.1` | 现代主權紀元加载器 |
| **Fabric API** | `0.149.2+local` | 通用 API 相依性 |
| **DasikLibrary** | `1.8.3` | 必需核心基础库 |

---

## ⚙️ Gradle 專案設定 (`build.gradle`)

```groovy
plugins {
    id 'net.fabricmc.fabric-loom' version '1.15.2'
    id 'maven-publish'
}

version = project.mod_version
group = project.maven_group
base.archivesName = project.archives_base_name

java {
    toolchain {
        languageVersion = JavaLanguageVersion.of(25)
    }
}

dependencies {
    minecraft "com.mojang:minecraft:${project.minecraft_version}"
    modImplementation "net.fabricmc:fabric-loader:${project.fabric_loader_version}"
    modImplementation "net.fabricmc.fabric-api:fabric-api:${project.fabric_version}"
    modImplementation "net.dasik:dasik-library:${project.dasik_library_version}"
}

tasks.withType(JavaCompile).configureEach {
    options.release = 25
    options.encoding = "UTF-8"
}
```

---

## 🔨 从源码编译建置

### 1. 克隆程式碼儲存庫
```bash
git clone https://github.com/Rifaditya/IG-item-clumps.git
cd "IG-item-clumps/Item Clumps v26.2/Item Clumps 26.2"
```

### 2. 编译建置釋出版 JAR
```powershell
./gradlew build --no-daemon
```
编译生成的建置产物位于：
`build/libs/item-clumps-1.0.23+26.2.jar`

### 3. 釋出至本地 Maven 儲存庫 (Maven Local)
```powershell
./gradlew publishToMavenLocal --no-daemon
```

---

## 🔗 相关文件 (MC 26.2)
* [[26.2 架構設計與 Mixin|zh_tw-26.2-Architecture-and-Mixins]]
* [[26.2 模組版本守衛|zh_tw-26.2-ModVersionGuard-and-Safety]]
* [[26.2 API 與附屬整合|zh_tw-26.2-API-and-Addon-Integration]]
