# 開発環境の構築とビルド (MC 26.2)

本書では、**Minecraft 26.2** におけるJDK 25ツールチェーンのセットアップ、Loom Gradle設定、ビルドコマンド、開発環境ワークフローを解説します。

---

## 📊 ツールチェーンとシステム要件

| ツール | 必要バージョン | 設定に関する注意 |
| :--- | :--- | :--- |
| **Java開発キット (JDK)** | Java 25+ | `org.gradle.java.home=E:/JDK25` で設定 |
| **Fabric Loom** | `1.15.2` | 難読化なしネイティブ環境 (`mappings` ブロックなし) |
| **Gradle Wrapper** | `8.12` / `9.x` | Windows環境では常に `--no-daemon` でビルド |
| **Fabric Loader** | `>=0.19.1` | Modern Sovereign Era ローダー |
| **Fabric API** | `0.149.2+local` | ユニバーサルAPI依存関係 |
| **DasikLibrary** | `1.8.3` | 必須コアライブラリ |

---

## ⚙️ Gradleプロジェクト設定 (`build.gradle`)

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

## 🔨 ソースコードからのビルドとコンパイル

### 1. リポジトリのクローン
```bash
git clone https://github.com/Rifaditya/IG-item-clumps.git
cd "IG-item-clumps/Item Clumps v26.2/Item Clumps 26.2"
```

### 2. リリース用JARのビルド
```powershell
./gradlew build --no-daemon
```
コンパイルされた生成物は以下に出力されます:
`build/libs/item-clumps-1.0.23+26.2.jar`

### 3. ローカルMavenへの公開
```powershell
./gradlew publishToMavenLocal --no-daemon
```

---

## 🔗 関連ドキュメント (MC 26.2)
* [[26.2 アーキテクチャと Mixin|ja_jp-26.2-Architecture-and-Mixins]]
* [[26.2 ModVersionGuard と安全性|ja_jp-26.2-ModVersionGuard-and-Safety]]
* [[26.2 API とアドオン連携|ja_jp-26.2-API-and-Addon-Integration]]
