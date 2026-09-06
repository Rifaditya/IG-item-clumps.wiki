# Configuration Développeur & Compilation (MC 26.2)

Ce document détaille la configuration du JDK 25, configuration de Loom Gradle, commandes de compilation et flux de travail de développement pour **Item Clumps** sur **Minecraft 26.2**.

---

## 📊 Fiche Technique d'Environnement & Prérequis

| Outil | Version Requise | Notes de Configuration |
| :--- | :--- | :--- |
| **Kit de Développement Java (JDK)** | Java 25+ | Configuré via `org.gradle.java.home=E:/JDK25` |
| **Fabric Loom** | `1.15.2` | Environnement natif non-obfusqué (pas de bloc `mappings`) |
| **Gradle Wrapper** | `8.12` / `9.x` | Toujours compiler avec `--no-daemon` sous Windows |
| **Fabric Loader** | `>=0.19.1` | Chargeur de l'ère moderne Sovereign |
| **Fabric API** | `0.149.2+local` | Dépendance d'API universelle |
| **DasikLibrary** | `1.8.3` | Bibliothèque de base requise |

---

## ⚙️ Configuration de Projet Gradle (`build.gradle`)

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

## 🔨 Construction & Compilation depuis les Sources

### 1. Clonage du Dépôt
```bash
git clone https://github.com/Rifaditya/IG-item-clumps.git
cd "IG-item-clumps/Item Clumps v26.2/Item Clumps 26.2"
```

### 2. Compilation du JAR de Version
```powershell
./gradlew build --no-daemon
```
L'artefact compilé sera généré dans :
`build/libs/item-clumps-1.0.23+26.2.jar`

### 3. Publication dans Maven Local
```powershell
./gradlew publishToMavenLocal --no-daemon
```

---

## 🔗 Documentation Associée (MC 26.2)
* [[26.2 Architecture & Mixins|fr_fr-26.2-Architecture-and-Mixins]]
* [[26.2 Sécurité ModVersionGuard|fr_fr-26.2-ModVersionGuard-and-Safety]]
* [[26.2 API & Intégration d'Addons|fr_fr-26.2-API-and-Addon-Integration]]
