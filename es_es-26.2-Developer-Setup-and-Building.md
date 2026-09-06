# Configuración del entorno de desarrollo y compilación (MC 26.2)

Este documento detalla la configuración del conjunto de herramientas JDK 25, configuración de Loom Gradle, comandos de compilación y flujos de trabajo de desarrollo para **Item Clumps** en **Minecraft 26.2**.

---

## 📊 Ficha técnica del conjunto de herramientas y requisitos

| Herramienta | Versión requerida | Notas de configuración |
| :--- | :--- | :--- |
| **Java Development Kit (JDK)** | Java 25+ | Configurado mediante `org.gradle.java.home=E:/JDK25` |
| **Fabric Loom** | `1.15.2` | Entorno nativo no ofuscado (sin bloque `mappings`) |
| **Gradle Wrapper** | `8.12` / `9.x` | Compilar siempre con `--no-daemon` en Windows |
| **Fabric Loader** | `>=0.19.1` | Cargador de la Era Soberana Moderna |
| **Fabric API** | `0.149.2+local` | Dependencia universal de API |
| **DasikLibrary** | `1.8.3` | Biblioteca central requerida |

---

## ⚙️ Configuración del proyecto Gradle (`build.gradle`)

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

## 🔨 Construcción y compilación desde el código fuente

### 1. Clonar el repositorio
```bash
git clone https://github.com/Rifaditya/IG-item-clumps.git
cd "IG-item-clumps/Item Clumps v26.2/Item Clumps 26.2"
```

### 2. Compilar el JAR de lanzamiento
```powershell
./gradlew build --no-daemon
```
El artefacto compilado se generará en:
`build/libs/item-clumps-1.0.23+26.2.jar`

### 3. Publicar en Maven Local
```powershell
./gradlew publishToMavenLocal --no-daemon
```

---

## 🔗 Documentación relacionada (MC 26.2)
* [[26.2 Arquitectura y Mixins|es_es-26.2-Architecture-and-Mixins]]
* [[26.2 ModVersionGuard y Seguridad|es_es-26.2-ModVersionGuard-and-Safety]]
* [[26.2 API e Integración de Addons|es_es-26.2-API-and-Addon-Integration]]
