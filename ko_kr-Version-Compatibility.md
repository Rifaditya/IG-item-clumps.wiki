# 버전 호환성 매트릭스

이 문서는 **Item Clumps**의 지원 Minecraft 버전, 런타임 환경, 툴체인 및 호환성 범위에 대한 포괄적인 개요를 제공합니다.

> 📌 **저장소 소스 안내**: 이 위키의 문서는 **저장소의 현재 소스 코드 상태**를 반영하고 있으며, CurseForge 및 Modrinth의 공개 릴리스 빌드보다 앞선 미출시 커밋이나 개발 중인 기능이 포함될 수 있습니다.

---

## 🧭 다중 세대 수명주기 매트릭스

| 지원 버전 | 세대 | SemVer 태그 | Java | Fabric Loader | Fabric API | DasikLibrary | 설정 GUI 제공자 |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **Minecraft 26.2** | Modern Sovereign Era | `1.0.23+26.2` | Java 25+ | `>=0.19.1` | `*` (범용) | `>=1.8.2` | YetAnotherConfigLib v3 (YACL) + ModMenu |
| **Minecraft 26.1.2** | Modern Sovereign Era | `1.0.4+26.1.2` | Java 25+ | `>=0.19.1` | `>=0.145.4+26.1.2` | `>=1.6.9+build.22` | Cloth Config v2 + ModMenu |

---

## ⚙️ 빌드 툴체인 및 환경 사양

### Minecraft 26.2 (`Item Clumps 26.2`)
* **Gradle 프로젝트 경로**: `Item Clumps v26.2/Item Clumps 26.2`
* **Loom 버전**: `1.15.2` (`id 'net.fabricmc.fabric-loom'`)
* **Gradle Wrapper**: `8.12` / `9.x`
* **Java 목표 버전**: Java 25 (`release = 25`, `org.gradle.java.home=E:/JDK25`)
* **`fabric.mod.json` 내 의존성 범위**:*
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
* **런타임 버전 가드**: `ModVersionGuard.checkClass("Item Clumps", "net.minecraft.world.entity.item.ItemEntity")`

### Minecraft 26.1.2 (`Item Clumps 26.1`)
* **Gradle 프로젝트 경로**: `Item Clumps v26.1/Item Clumps 26.1`
* **Loom 버전**: `1.15.2` (`id 'net.fabricmc.fabric-loom'`)
* **Gradle Wrapper**: `8.12` / `9.x`
* **Java 목표 버전**: Java 25 (`release = 25`, `org.gradle.java.home=E:/JDK25`)
* **`fabric.mod.json` 내 의존성 범위**:*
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

## 🏛️ "1 Jar, 1 Version" 원칙 및 아카이브 구조

엄격한 모듈화 배포 정책에 따라 각 지원 버전은 독립된 하위 프로젝트로 관리되며 개별 JAR 파일로 빌드됩니다:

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

## 🔗 전용 버전 문서 허브

버전별 상세 메커니즘, 게임 규칙 및 설정 가이드를 확인하려면 다음 문서를 참조하세요:
* [[👉 Minecraft 26.2 문서 허브 열기|ko_kr-26.2-Home]]
* [[👉 Minecraft 26.1.2 문서 허브 열기|ko_kr-26.1.2-Home]]
