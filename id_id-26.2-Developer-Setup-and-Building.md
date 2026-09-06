# Pengaturan Pengembang & Kompilasi (MC 26.2)

Dokumen ini menjelaskan pengaturan toolchain JDK 25, konfigurasi Loom Gradle, perintah kompilasi, dan alur kerja lingkungan pengembangan untuk **Item Clumps** di **Minecraft 26.2**.

---

## 📊 Kotak Info Toolchain & Persyaratan

| Alat | Versi yang Dibutuhkan | Catatan Konfigurasi |
| :--- | :--- | :--- |
| **Java Development Kit (JDK)** | Java 25+ | Dikonfigurasi via `org.gradle.java.home=E:/JDK25` |
| **Fabric Loom** | `1.15.2` | Runtime asli tanpa obfusikasi (tanpa blok `mappings`) |
| **Gradle Wrapper** | `8.12` / `9.x` | Selalu kompilasi dengan `--no-daemon` di Windows |
| **Fabric Loader** | `>=0.19.1` | Loader Era Modern Sovereign |
| **Fabric API** | `0.149.2+local` | Dependensi API universal |
| **DasikLibrary** | `1.8.3` | Pustaka inti wajib |

---

## ⚙️ Konfigurasi Proyek Gradle (`build.gradle`)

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

## 🔨 Membangun & Mengompilasi dari Sumber

### 1. Mengkloning Repositori
```bash
git clone https://github.com/Rifaditya/IG-item-clumps.git
cd "IG-item-clumps/Item Clumps v26.2/Item Clumps 26.2"
```

### 2. Membangun JAR Rilis
```powershell
./gradlew build --no-daemon
```
Artefak yang dikompilasi akan dihasilkan di:
`build/libs/item-clumps-1.0.23+26.2.jar`

### 3. Menerbitkan ke Maven Lokal
```powershell
./gradlew publishToMavenLocal --no-daemon
```

---

## 🔗 Dokumentasi Terkait (MC 26.2)
* [[26.2 Arsitektur & Target Mixin|id_id-26.2-Architecture-and-Mixins]]
* [[26.2 ModVersionGuard & Keamanan|id_id-26.2-ModVersionGuard-and-Safety]]
* [[26.2 API & Integrasi Addon|id_id-26.2-API-and-Addon-Integration]]
