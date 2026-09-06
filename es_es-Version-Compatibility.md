# Matriz de compatibilidad de versiones

Este documento proporciona una descripción general completa de las versiones objetivo de Minecraft, entornos de ejecución, cadenas de herramientas y límites de compatibilidad para **Item Clumps**.

> 📌 **Aviso sobre el código fuente del repositorio**: La documentación de esta Wiki refleja el **estado actual del código fuente en el repositorio**, que puede incluir confirmaciones recientes aún no publicadas o características en desarrollo antes de las compilaciones públicas en CurseForge y Modrinth.

---

## 🧭 Matriz del ciclo de vida multiépoca

| Anclaje de Minecraft | Era de lanzamiento | Etiqueta SemVer | Versión de Java | Fabric Loader | Fabric API | DasikLibrary | Proveedor GUI Config |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **Minecraft 26.2** | Era Soberana Moderna | `1.0.23+26.2` | Java 25+ | `>=0.19.1` | `*` (Universal) | `>=1.8.2` | YetAnotherConfigLib v3 (YACL) + ModMenu |
| **Minecraft 26.1.2** | Era Soberana Moderna | `1.0.4+26.1.2` | Java 25+ | `>=0.19.1` | `>=0.145.4+26.1.2` | `>=1.6.9+build.22` | Cloth Config v2 + ModMenu |

---

## ⚙️ Especificaciones del entorno y herramientas de compilación

### Minecraft 26.2 (`Item Clumps 26.2`)
* **Ruta del proyecto Gradle**: `Item Clumps v26.2/Item Clumps 26.2`
* **Versión de Loom**: `1.15.2` (`id 'net.fabricmc.fabric-loom'`)
* **Gradle Wrapper**: `8.12` / `9.x`
* **Nivel objetivo de Java**: Java 25 (`release = 25`, `org.gradle.java.home=E:/JDK25`)
* **Límites de dependencia en `fabric.mod.json`**:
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
* **Guardia de versión en ejecución**: `ModVersionGuard.checkClass("Item Clumps", "net.minecraft.world.entity.item.ItemEntity")`

### Minecraft 26.1.2 (`Item Clumps 26.1`)
* **Ruta del proyecto Gradle**: `Item Clumps v26.1/Item Clumps 26.1`
* **Versión de Loom**: `1.15.2` (`id 'net.fabricmc.fabric-loom'`)
* **Gradle Wrapper**: `8.12` / `9.x`
* **Nivel objetivo de Java**: Java 25 (`release = 25`, `org.gradle.java.home=E:/JDK25`)
* **Límites de dependencia en `fabric.mod.json`**:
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

## 🏛️ Ley "1 Jar, 1 Versión" y estructura de archivado

De acuerdo con estrictas políticas de lanzamiento modular, cada versión compatible de Minecraft se mantiene como un subproyecto aislado y se compila en un JAR etiquetado independiente:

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

## 🔗 Centros de documentación específicos por versión

Para explorar mecánicas específicas de versión, GameRules y guías de configuración:
* [[👉 Centro de documentación de Minecraft 26.2|es_es-26.2-Home]]
* [[👉 Centro de documentación de Minecraft 26.1.2|es_es-26.1.2-Home]]
