# 발전 과제 및 통계 추적 (MC 26.1.2)

이 문서는 **Minecraft 26.1.2** 버전의 **Item Clumps**에 대한 발전 과제 연동, 통계 트리거, 데이터팩 호환성 및 부재 정책 검증에 대해 다룹니다.

---

## 📊 기능 정보 상자

| 속성 | 값 |
| :--- | :--- |
| **커스텀 발전 과제** | **없음** (부재 정책 확인 완료: 바닐라 발전 과제 활용) |
| **통계 엔진** | `net.minecraft.stats.Stats.ITEM_PICKED_UP` |
| **트리거 호출** | `player.awardStat(Stats.ITEM_PICKED_UP.get(item), addedCount)` |
| **데이터팩 호환성** | 조건 트리거(`minecraft:inventory_changed`)와 100% 호환 |

---

## 📜 부재 정책 및 바닐라 의존 안내

> 📌 **부재 정책 확인**: Item Clumps는 커스텀 발전 과제 트리를 포함하지 않습니다 (모드 jar 내에 `data/item_clumps/advancement/*.json` 파일이 없음). 순수한 성능 및 편의성 최적화 모드로서 Minecraft 바닐라의 발전 과제 및 통계 시스템에 전적으로 의존합니다.

---

## 📈 네이티브 통계 및 발전 과제 트리거

플레이어가 수백 개의 아이템이 포함된 대형 뭉치 위를 지나가면 모드는 아이템을 안전하게 나누어 지급하고 바닐라 통계를 부여합니다:

```java
// ItemEntityMixin.java (MC 26.1.2)
player.take(this, added);
player.awardStat(net.minecraft.stats.Stats.ITEM_PICKED_UP.get(baseItem.getItem()), added);
```

---

## 🔗 관련 문서 (MC 26.1.2)
* [[26.1.2 스마트 수집 시스템|ko_kr-26.1.2-Smart-Pickup-and-Inventory-Distribution]]
* [[26.1.2 아키텍처 및 Mixin|ko_kr-26.1.2-Architecture-and-Mixins]]
