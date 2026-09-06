# Entwickler-Setup & Kompilierung (MC 26.1.2)

Dieses Dokument beschreibt das JDK 25 Toolchain-Setup, Loom-Gradle-Konfiguration, Build-Befehle und Entwicklungs-Workflows für **Item Clumps** auf **Minecraft 26.1.2**.

---

## 📊 Toolchain- & Anforderungs-Infobox

| Werkzeug | Erforderliche Version | Konfigurationshinweise |
| :--- | :--- | :--- |
| **Java Development Kit (JDK)** | Java 25+ | Konfiguriert über `org.gradle.java.home=E:/JDK25` |
| **Fabric Loom** | `1.15.2` | Native nicht-verschleierte Laufzeit |
| **Gradle Wrapper** | `8.12` / `9.x` | Unter Windows immer mit `--no-daemon` bauen |
| **Fabric Loader** | `>=0.19.1` | Moderner Sovereign-Era-Loader |
| **Fabric API** | `0.145.4+26.1.2` | API-Build für 26.1.2 |
| **DasikLibrary** | `1.6.9+build.22` | Kernbibliotheks-Abhängigkeit |

---

## ⚙️ Gradle-Projektkonfiguration (`build.gradle`)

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

## 🔨 Bauen & Kompilieren aus dem Quellcode

### 1. Klonen des Repositories
```bash
git clone https://github.com/Rifaditya/IG-item-clumps.git
cd "IG-item-clumps/Item Clumps v26.1/Item Clumps 26.1"
```

### 2. Erstellen der Release-JAR
```powershell
./gradlew build --no-daemon
```
Das kompilierte Artefakt wird erstellt unter:
`build/libs/item-clumps-1.0.4+26.1.2.jar`

---

## 🔗 Verwandte Dokumentation (MC 26.1.2)
* [[26.1.2 Architektur & Mixins|de_de-26.1.2-Architecture-and-Mixins]]
* [[26.1.2 API & Addon-Integration|de_de-26.1.2-API-and-Addon-Integration]]
