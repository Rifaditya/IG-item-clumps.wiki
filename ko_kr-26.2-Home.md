# Minecraft 26.2 문서 허브

**Dasik (Rifaditya)**가 설계한 **Minecraft 26.2** (`1.0.23+26.2`)용 **Item Clumps** 전용 문서에 오신 것을 환영합니다.

> 📌 **저장소 소스 안내**: 이 위키의 문서는 **저장소의 현재 소스 코드 상태**를 반영하고 있으며, CurseForge 및 Modrinth의 공개 릴리스 빌드보다 앞선 미출시 커밋이나 개발 중인 기능이 포함될 수 있습니다.

---

## 📊 버전 정보 상자

| 속성 | 값 |
| :--- | :--- |
| **대상 게임 버전** | Minecraft `26.2` (`>=26.2-`) |
| **모드 버전** | `1.0.23+26.2` |
| **모드 ID** | `item_clumps` |
| **릴리스 트랙** | Instant Gratification (IG) |
| **실행 환경** | 서버 전용 (`environment: *`) |
| **필수 Java 버전** | Java 25+ (`release = 25`) |
| **필수 의존성** | `fabricloader >=0.19.1`, `fabric-api *`, `dasik-library >=1.8.2` |
| **선택적 GUI 제공자** | `yet-another-config-lib *` (YACL v3), `modmenu *` |
| **설정 파일 경로** | `config/item-clumps.json` |

---

## ⚡ 기능 빠른 탐색 (MC 26.2)

26.2 릴리스의 전체 기술 및 게임플레이 시스템 탐색:

### 🎮 게임플레이 및 메커니즘
* [[26.2 메가 스택 뭉침 메커니즘|ko_kr-26.2-Clumping-Mechanics-and-Mega-Stacks]] — 강력한 아이템 집약, 히트박스 확장, 64비트 정수 오버플로 방지 및 힙 무할당 연산.
* [[26.2 스마트 수집 시스템|ko_kr-26.2-Smart-Pickup-and-Inventory-Distribution]] — 단일 배치 네이티브 인벤토리 흡수, 용량 시뮬레이션 및 깨끗한 바닐라 스택 생성.
* [[26.2 깔때기 자동화 통합|ko_kr-26.2-Hopper-and-Automation-Integration]] — 바닐라 자동화 타이밍을 보존하는 1개 아이템 드립 추출 ($2.5\text{개/초}$).
* [[26.2 디스폰 타이머 및 수명 상속|ko_kr-26.2-Despawn-Timer-and-Age-Inheritance]] — 고효율 농장을 보호하는 최신 수명 계승 ($\min(\text{age}_A, \text{age}_B)$).
* [[26.2 홀로그램 라벨 및 임계값|ko_kr-26.2-Holographic-Labels-and-Thresholds]] — 바닐라 이름표 렌더링, 수량 서식 및 `label_min_count` 임계값 제어.
* [[26.2 모드 호환성|ko_kr-26.2-Compatibility-and-Integrations]] — 자석 모드 비행 중 보호, Stack Size Adjuster 동적 한도 동기화 및 농장 지원.

### ⚙️ 서버 관리 및 설정
* [[26.2 GameRules 참조표|ko_kr-26.2-GameRules]] — 5개 네임스페이스 게임 규칙의 전체 참조 표, 기본값, 최소/최대 범위 및 번역 명칭.
* [[26.2 명령어 및 관리|ko_kr-26.2-Commands-and-Administration]] — 표준 `/gamerule` 명령어 및 게임 규칙 UI를 통한 관리 (부재 정책 확인).
* [[26.2 발전 과제 및 통계|ko_kr-26.2-Advancements]] — `Stats.ITEM_PICKED_UP`을 통한 바닐라 Minecraft 통계 추적 (부재 정책 확인).
* [[26.2 구성 및 GUI|ko_kr-26.2-Configuration]] — JSON 스키마, YACL v3 GUI 연동 및 새 월드 기본값 설정.

### 💻 개발 및 엔지니어링
* [[26.2 ModVersionGuard 및 안정성|ko_kr-26.2-ModVersionGuard-and-Safety]] — 런타임 Knot 클래스로더 확인 및 바이트코드 안전 보호 장치.
* [[26.2 아키텍처 및 Mixin|ko_kr-26.2-Architecture-and-Mixins]] — 패키지 계층 구조, 믹스인 대상 (`ItemEntityMixin`, `HopperBlockEntityMixin`) 및 주입 지점.
* [[26.2 개발 환경 및 Loom 빌드|ko_kr-26.2-Developer-Setup-and-Building]] — JDK 25 설정, Loom Gradle 빌드 명령어 (`./gradlew build --no-daemon`) 및 로컬 Maven 게시.
* [[26.2 API 및 애드온 통합|ko_kr-26.2-API-and-Addon-Integration]] — 확장 패턴 및 DasikLibrary API 연동.
* [[26.2 자주 묻는 질문 및 진단|ko_kr-26.2-Troubleshooting-and-FAQ]] — 진단 절차, 디스폰 FAQ 및 성능 벤치마크.

---

## 🧭 중앙 허브로 돌아가기
* [[🏠 중앙 포털로 돌아가기|ko_kr-Home]]
* [[📋 다중 세대 버전 매트릭스 보기|ko_kr-Version-Compatibility]]
