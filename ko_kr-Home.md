# Item Clumps Wiki

🌐 **Languages**: [[🇺🇸 English|ko_kr-Home]] | [[🇨🇳 简体中文|zh_cn-Home]] | [[🇭🇰 繁體中文|zh_tw-Home]] | [[🇷🇺 Русский|ru_ru-Home]] | [[🇪🇸 Español|es_es-Home]] | [[🇩🇪 Deutsch|de_de-Home]] | [[🇫🇷 Français|fr_fr-Home]] | [[🇧🇷 Português|pt_br-Home]] | [[🇯🇵 日本語|ja_jp-Home]] | [[🇮🇩 Bahasa Indonesia|id_id-Home]] | [[🇰🇷 한국어|ko_kr-Home]]

---


**Dasik (Rifaditya)**가 제작한 **Item Clumps** (Instant Gratification 컬렉션)의 공식 기술 및 게임플레이 문서에 오신 것을 환영합니다.

> 📌 **저장소 소스 안내**: 이 위키의 문서는 **저장소의 현재 소스 코드 상태**를 반영하고 있으며, CurseForge 및 Modrinth의 공개 릴리스 빌드보다 앞선 미출시 커밋이나 개발 중인 기능이 포함될 수 있습니다.

---

## 🧭 멀티 버전 스위치보드 포털

Item Clumps는 특정 Minecraft 버전별로 최적화되어 있습니다. 아래에서 원하는 버전을 선택하여 전용 문서를 확인하세요:

| Minecraft 버전 | 출시 세대 | 지원 빌드 | Java 버전 | Loom 툴체인 | 위키 링크 |
| :--- | :--- | :--- | :---: | :---: | :--- |
| **Minecraft 26.2** | Modern Sovereign Era | `1.0.23+26.2` | Java 25 | Loom 1.15.2 | [[👉 MC 26.2 위키 열기|ko_kr-26.2-Home]] |
| **Minecraft 26.1.2** | Modern Sovereign Era | `1.0.4+26.1.2` | Java 25 | Loom 1.15.2 | [[👉 MC 26.1.2 위키 열기|ko_kr-26.1.2-Home]] |

---

## ⚡ 핵심 철학 및 아키텍처

Item Clumps는 **Instant Gratification (IG)** 시리즈 모드입니다. 모드의 유일한 철학은 **"최고의 성능, 마찰 제로"**입니다.

```
+-------------------------------------------------------------------------+
|                       VANILLA ITEM BEHAVIOR                             |
|  6,400 Cobblestone dropped = 100 Item Entities = Severe Server/FPS Lag  |
+-------------------------------------------------------------------------+
                                     │
                                     ▼ (Item Clumps Transformation)
+-------------------------------------------------------------------------+
|                         ITEM CLUMPS BEHAVIOR                            |
|  6,400 Cobblestone dropped = 1 Mega-Stack Entity = 0 Entity Lag         |
|  - Floating Label: "Cobblestone x6400" (Vanilla Name Tag rendering)    |
|  - Smart Pickup: Feeds into player inventory in standard 64x stacks     |
|  - Hopper Drip: Transfers 1 item per 8 ticks (Vanilla automation parity)|
+-------------------------------------------------------------------------+
```

### 핵심 아키텍처 기둥
1. **강력한 메가 스택 뭉침**: 바닥의 64개 한도가 해제됩니다. 수천 개의 아이템이 단일 엔티티로 합쳐져 엔티티 틱 및 렌더링 연산 부하를 획기적으로 줄입니다.
2. **순수 서버 전용 아키텍처**: 논리 서버에서 100% 동작합니다. 모드가 없는 바닐라 클라이언트와 완벽히 호환되며 클라이언트 측 추가 모드가 필요하지 않습니다.
3. **스마트 인벤토리 분배**: 플레이어가 아이템을 주울 때 표준 스택 크기(예: 64개)로 안전하게 인벤토리에 들어가며, **커스텀 NBT나 태그 오염이 전혀 없습니다**.
4. **자동화 및 깔때기 동등성**: 깔때기는 바닐라 전송 속도(초당 2.5개 / 8틱당 1개)로 아이템을 추출하므로 자동화 밸런스를 해치지 않습니다.
5. **최신 수명 디스폰 보호**: 뭉쳐진 엔티티는 항상 가장 최근에 생성된 아이템의 수명을 계승하여 가동 중인 농장에서의 아이템 소실을 방지합니다.
6. **타 모드 호환성**: **Magnet** 모드 및 **Stack Size Adjuster**와 완벽하게 연동됩니다.

---

## 📚 전역 탐색 및 리소스

* [[버전 호환성 매트릭스|ko_kr-Version-Compatibility]]
* [[MC 26.2 문서 허브|ko_kr-26.2-Home]]
* [[MC 26.1.2 문서 허브|ko_kr-26.1.2-Home]]
* [CurseForge 플랫폼 페이지](https://curseforge.com/minecraft/mc-mods/item-clumps)
* [Modrinth 플랫폼 페이지](https://modrinth.com/mod/item-clumps)
* [GitHub 소스 코드 저장소](https://github.com/Rifaditya/IG-item-clumps)
