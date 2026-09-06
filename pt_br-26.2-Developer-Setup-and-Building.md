# Configuração de Desenvolvedor e Compilação (MC 26.2)

Este documento detalha a configuração do toolchain JDK 25, configuração do Loom Gradle, comandos de compilação e fluxos de desenvolvimento para o **Item Clumps** no **Minecraft 26.2**.

---

## 📊 Ficha Técnica do Toolchain e Requisitos

| Ferramenta | Versão Necessária | Notas de Configuração |
| :--- | :--- | :--- |
| **Java Development Kit (JDK)** | Java 25+ | Configurado via `org.gradle.java.home=E:/JDK25` |
| **Fabric Loom** | `1.15.2` | Ambiente nativo não ofuscado (sem bloco `mappings`) |
| **Gradle Wrapper** | `8.12` / `9.x` | Sempre compilar com `--no-daemon` no Windows |
| **Fabric Loader** | `>=0.19.1` | Loader da Era Soberana Moderna |
| **Fabric API** | `0.149.2+local` | Dependência de API universal |
| **DasikLibrary** | `1.8.3` | Biblioteca principal necessária |

---

## ⚙️ Configuração do Projeto Gradle (`build.gradle`)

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

## 🔨 Construção e Compilação a Partir do Código-Fonte

### 1. Clonando o Repositório
```bash
git clone https://github.com/Rifaditya/IG-item-clumps.git
cd "IG-item-clumps/Item Clumps v26.2/Item Clumps 26.2"
```

### 2. Compilando o JAR de Lançamento
```powershell
./gradlew build --no-daemon
```
O artefato compilado será gerado em:
`build/libs/item-clumps-1.0.23+26.2.jar`

### 3. Publicando no Maven Local
```powershell
./gradlew publishToMavenLocal --no-daemon
```

---

## 🔗 Documentação Relacionada (MC 26.2)
* [[26.2 Arquitetura & Mixins|pt_br-26.2-Architecture-and-Mixins]]
* [[26.2 Segurança ModVersionGuard|pt_br-26.2-ModVersionGuard-and-Safety]]
* [[26.2 API & Integração de Addons|pt_br-26.2-API-and-Addon-Integration]]
