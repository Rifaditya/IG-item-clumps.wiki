# 개발 환경 설정 및 빌드 (MC 26.2)

이 문서는 **Minecraft 26.2** 버전의 **Item Clumps**에 대한 JDK 25 툴체인 설정, Loom Gradle 구성, 빌드 명령어 및 개발 환경 워크플로에 대해 다룹니다.

---

## 📊 툴체인 및 요구 사양 정보 상자

| 도구 | 필요 버전 | 설정 참고 사항 |
| :--- | :--- | :--- |
| **Java 개발 키트 (JDK)** | Java 25+ | `org.gradle.java.home=E:/JDK25`로 설정됨 |
| **Fabric Loom** | `1.15.2` | 난독화 없는 네이티브 런타임 (`mappings` 블록 없음) |
| **Gradle Wrapper** | `8.12` / `9.x` | Windows 환경에서는 항상 `--no-daemon`으로 빌드 |
| **Fabric Loader** | `>=0.19.1` | Modern Sovereign Era 로더 |
| **Fabric API** | `0.149.2+local` | 범용 API 의존성 |
| **DasikLibrary** | `1.8.3` | 필수 코어 라이브러리 |

---

## ⚙️ Gradle 프로젝트 설정 (`build.gradle`)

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

## 🔨 소스 코드 빌드 및 컴파일

### 1. 저장소 복제(Clone)
```bash
git clone https://github.com/Rifaditya/IG-item-clumps.git
cd "IG-item-clumps/Item Clumps v26.2/Item Clumps 26.2"
```

### 2. 릴리스 JAR 빌드
```powershell
./gradlew build --no-daemon
```
컴파일된 결과물은 다음 위치에 생성됩니다:
`build/libs/item-clumps-1.0.23+26.2.jar`

### 3. 로컬 Maven에 게시
```powershell
./gradlew publishToMavenLocal --no-daemon
```

---

## 🔗 관련 문서 (MC 26.2)
* [[26.2 아키텍처 및 Mixin|ko_kr-26.2-Architecture-and-Mixins]]
* [[26.2 ModVersionGuard 및 안정성|ko_kr-26.2-ModVersionGuard-and-Safety]]
* [[26.2 API 및 애드온 통합|ko_kr-26.2-API-and-Addon-Integration]]
