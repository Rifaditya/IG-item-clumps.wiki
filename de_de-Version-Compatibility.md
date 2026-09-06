# Versionskompatibilitätsmatrix

Dieses Dokument bietet einen umfassenden Überblick über Minecraft-Zielversionen, Laufzeitumgebungen, Toolchains und Kompatibilitätsgrenzen für **Item Clumps**.

> 📌 **Repository-Quellcode-Hinweis**: Die Dokumentation in diesem Wiki spiegelt den **aktuellen Stand des Quellcodes im Repository** wider, welcher kürzliche unveröffentlichte Commits oder Entwicklungsfunktionen vor den offiziellen Releases auf CurseForge und Modrinth enthalten kann.

---

## 🧭 Multi-Ären-Lebenszyklusmatrix

| Minecraft-Anker | Release-Ära | SemVer-Tag | Java-Version | Fabric Loader | Fabric API | DasikLibrary | Config-GUI-Provider |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **Minecraft 26.2** | Moderne Sovereign-Ära | `1.0.23+26.2` | Java 25+ | `>=0.19.1` | `*` (Universal) | `>=1.8.2` | YetAnotherConfigLib v3 (YACL) + ModMenu |
| **Minecraft 26.1.2** | Moderne Sovereign-Ära | `1.0.4+26.1.2` | Java 25+ | `>=0.19.1` | `>=0.145.4+26.1.2` | `>=1.6.9+build.22` | Cloth Config v2 + ModMenu |

---

## ⚙️ Build-Toolchain- & Umgebungsspezifikationen

### Minecraft 26.2 (`Item Clumps 26.2`)
* **Gradle-Projektpfad**: `Item Clumps v26.2/Item Clumps 26.2`
* **Loom-Version**: `1.15.2` (`id 'net.fabricmc.fabric-loom'`)
* **Gradle Wrapper**: `8.12` / `9.x`
* **Java-Zielstufe**: Java 25 (`release = 25`, `org.gradle.java.home=E:/JDK25`)
* **Abhängigkeitsgrenzen in `fabric.mod.json`**:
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
* **Laufzeit-Versionswächter**: `ModVersionGuard.checkClass("Item Clumps", "net.minecraft.world.entity.item.ItemEntity")`

### Minecraft 26.1.2 (`Item Clumps 26.1`)
* **Gradle-Projektpfad**: `Item Clumps v26.1/Item Clumps 26.1`
* **Loom-Version**: `1.15.2` (`id 'net.fabricmc.fabric-loom'`)
* **Gradle Wrapper**: `8.12` / `9.x`
* **Java-Zielstufe**: Java 25 (`release = 25`, `org.gradle.java.home=E:/JDK25`)
* **Abhängigkeitsgrenzen in `fabric.mod.json`**:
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

## 🏛️ „1 Jar, 1 Version“-Gesetz & Archivstruktur

Gemäß strikter modularer Release-Richtlinien wird jede Minecraft-Version als isoliertes Teilprojekt geführt und als eigenständige JAR gebaut:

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

## 🔗 Versionsspezifische Dokumentations-Hubs

So erkunden Sie versionsspezifische Mechaniken, GameRules und Konfigurationsanleitungen:
* [[👉 Minecraft 26.2 Dokumentations-Hub|de_de-26.2-Home]]
* [[👉 Minecraft 26.1.2 Dokumentations-Hub|de_de-26.1.2-Home]]
