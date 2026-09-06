# 开发者环境搭建与源码构建 (MC 26.2)

本文档详细介绍 **Minecraft 26.2** 下 **Item Clumps** 的 JDK 25 工具链搭建、Loom Gradle 配置、编译构建指令与开发环境工作流。

---

## 📊 工具链与构建要求信息框

| 工具 | 所需版本 | 配置说明 |
| :--- | :--- | :--- |
| **Java 开发套件 (JDK)** | Java 25+ | 通过 `org.gradle.java.home=E:/JDK25` 配置 |
| **Fabric Loom** | `1.15.2` | 原生非混淆运行时（无 `mappings` 块） |
| **Gradle Wrapper** | `8.12` / `9.x` | Windows 上务必添加 `--no-daemon` 构建 |
| **Fabric Loader** | `>=0.19.1` | 现代主权纪元加载器 |
| **Fabric API** | `0.149.2+local` | 通用 API 依赖 |
| **DasikLibrary** | `1.8.3` | 必需核心基础库 |

---

## ⚙️ Gradle 项目配置 (`build.gradle`)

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

## 🔨 从源码编译构建

### 1. 克隆代码仓库
```bash
git clone https://github.com/Rifaditya/IG-item-clumps.git
cd "IG-item-clumps/Item Clumps v26.2/Item Clumps 26.2"
```

### 2. 编译构建发布版 JAR
```powershell
./gradlew build --no-daemon
```
编译生成的构建产物位于：
`build/libs/item-clumps-1.0.23+26.2.jar`

### 3. 发布至本地 Maven 仓库 (Maven Local)
```powershell
./gradlew publishToMavenLocal --no-daemon
```

---

## 🔗 相关文档 (MC 26.2)
* [[26.2 架构设计与 Mixin|zh_cn-26.2-Architecture-and-Mixins]]
* [[26.2 模组版本守卫|zh_cn-26.2-ModVersionGuard-and-Safety]]
* [[26.2 API 与附属集成|zh_cn-26.2-API-and-Addon-Integration]]
