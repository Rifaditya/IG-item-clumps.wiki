# Настройка среды разработки и сборка (MC 26.2)

Этот документ содержит информацию о настройке JDK 25, конфигурации Loom Gradle, командах сборки и рабочих процессах разработки для **Minecraft 26.2**.

---

## 📊 Информационный блок инструментария и требований

| Инструмент | Требуемая версия | Примечания |
| :--- | :--- | :--- |
| **Java Development Kit (JDK)** | Java 25+ | Настройка через `org.gradle.java.home=E:/JDK25` |
| **Fabric Loom** | `1.15.2` | Нативная необфусцированная среда (без блока `mappings`) |
| **Gradle Wrapper** | `8.12` / `9.x` | На Windows всегда собирать с `--no-daemon` |
| **Fabric Loader** | `>=0.19.1` | Загрузчик современной суверенной эпохи |
| **Fabric API** | `0.149.2+local` | Универсальная зависимость API |
| **DasikLibrary** | `1.8.3` | Обязательная библиотека ядра |

---

## ⚙️ Конфигурация проекта Gradle (`build.gradle`)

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

## 🔨 Сборка и компиляция из исходного кода

### 1. Клонирование репозитория
```bash
git clone https://github.com/Rifaditya/IG-item-clumps.git
cd "IG-item-clumps/Item Clumps v26.2/Item Clumps 26.2"
```

### 2. Сборка релизного JAR
```powershell
./gradlew build --no-daemon
```
Скомпилированный артефакт будет создан по пути:
`build/libs/item-clumps-1.0.23+26.2.jar`

### 3. Публикация в локальный Maven
```powershell
./gradlew publishToMavenLocal --no-daemon
```

---

## 🔗 Связанная документация (MC 26.2)
* [[26.2 Архитектура и Mixin|ru_ru-26.2-Architecture-and-Mixins]]
* [[26.2 Защита ModVersionGuard|ru_ru-26.2-ModVersionGuard-and-Safety]]
* [[26.2 API и аддоны|ru_ru-26.2-API-and-Addon-Integration]]
