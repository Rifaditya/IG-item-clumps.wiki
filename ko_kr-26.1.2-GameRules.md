# 네임스페이스 게임 규칙 참조 (MC 26.1.2)

이 문서는 **Minecraft 26.1.2** 버전의 **Item Clumps**가 등록하는 모든 네임스페이스 게임 규칙에 대한 전체 참조를 제공합니다.

---

## 📊 게임 규칙 카테고리 정보 상자

| 속성 | 값 |
| :--- | :--- |
| **카테고리 식별자** | `item_clumps:item_clumps` |
| **지역화 이름** | `"Item Clumps"` (`gamerule.category.item_clumps.item_clumps`) |
| **등록 메서드** | `DynamicGameRuleManager.registerCategory(...)` (DasikLibrary API) |
| **런타임 저장소** | 월드별 `level.dat` 내 저장 (`GameRules` CompoundTag) |

---

## 📋 전체 게임 규칙 참조 표

| 게임 규칙 식별자 | 유형 | 기본값 | 유효 범위 | 설명 및 게임 영향 |
| :--- | :---: | :---: | :---: | :--- |
| `item_clumps:enable_clumping` | Boolean | `true` | `true` / `false` | 마스터 토글. `true`일 때 바닥 아이템이 일반 스택 제한을 넘어 병합됩니다. |
| `item_clumps:max_clump_size` | Integer | `9999` | `64` ~ `2147483647` | 단일 엔티티 내 최대 총 아이템 수량. |
| `item_clumps:render_labels` | Boolean | `true` | `true` / `false` | `true`일 때 대형 뭉치 위에 부유 수량 라벨(예: `돌 x500`)을 표시합니다. |
| `item_clumps:merge_radius` | Integer | `1` | `1` ~ `10` | 병합할 동일한 아이템을 탐색하는 수평 블록 반경. |

---

## 💻 게임 내 채팅 관리 실행 예시

### 1. 탐색 뭉침 반경 조정
```text
/gamerule item_clumps:merge_radius 3
```

### 2. 뭉침 한도 설정
```text
/gamerule item_clumps:max_clump_size 50000
```

### 3. 부유 수량 라벨 표시 전환
```text
/gamerule item_clumps:render_labels false
```

---

## 🔗 관련 문서 (MC 26.1.2)
* [[26.1.2 명령어 및 관리|ko_kr-26.1.2-Commands-and-Administration]]
* [[26.1.2 구성 및 GUI|ko_kr-26.1.2-Configuration]]
* [[26.1.2 메가 스택 뭉침 메커니즘|ko_kr-26.1.2-Clumping-Mechanics-and-Mega-Stacks]]
