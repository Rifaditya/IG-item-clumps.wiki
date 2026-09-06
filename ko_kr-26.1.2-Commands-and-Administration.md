# 명령어 및 서버 관리 (MC 26.1.2)

이 문서는 **Minecraft 26.1.2** 버전의 **Item Clumps**에 대한 서버 관리, 권한 노드, 명령어 구문 및 부재 정책 검증에 대해 다룹니다.

---

## 📊 관리 정보 상자

| 속성 | 값 |
| :--- | :--- |
| **명령어 엔진** | 바닐라 Minecraft 게임 규칙 (`/gamerule`) |
| **필요 권한 레벨** | 레벨 2 (OP / 서버 관리자 / 싱글플레이 치트 허용) |
| **커스텀 명령어 트리** | **없음** (부재 정책 확인 완료: 바닐라 `/gamerule` 활용) |
| **실행 환경** | 서버 전용 / 통합 서버 콘솔 및 게임 채팅 |

---

## 📜 부재 정책 및 아키텍처 안내

> 📌 **부재 정책 확인**: Item Clumps는 커스텀 Brigadier 명령어 트리를 포함하지 않습니다. 모든 관리 기능은 바닐라 `GameRules` 엔진에 100% 통합되어 있습니다.

---

## 🛠️ 명령어 구문 및 조회

### 1. 현재 값 확인
```text
/gamerule item_clumps:enable_clumping
/gamerule item_clumps:max_clump_size
/gamerule item_clumps:merge_radius
/gamerule item_clumps:render_labels
```

### 2. 값 수정
```text
/gamerule item_clumps:enable_clumping <true|false>
/gamerule item_clumps:max_clump_size <integer>
/gamerule item_clumps:merge_radius <integer (1-10)>
/gamerule item_clumps:render_labels <true|false>
```

---

## 🔗 관련 문서 (MC 26.1.2)
* [[26.1.2 GameRules 참조표|ko_kr-26.1.2-GameRules]]
* [[26.1.2 구성 및 GUI|ko_kr-26.1.2-Configuration]]
* [[26.1.2 자주 묻는 질문 및 진단|ko_kr-26.1.2-Troubleshooting-and-FAQ]]
