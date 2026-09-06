# 명령어 및 서버 관리 (MC 26.2)

이 문서는 **Minecraft 26.2** 버전의 **Item Clumps**에 대한 서버 관리, 권한 노드, 명령어 구문 및 부재 정책 검증에 대해 다룹니다.

---

## 📊 관리 정보 상자

| 속성 | 값 |
| :--- | :--- |
| **명령어 엔진** | 바닐라 Minecraft 게임 규칙 (`/gamerule`) |
| **필요 권한 레벨** | 레벨 2 (OP / 서버 관리자 / 싱글플레이 치트 허용) |
| **커스텀 명령어 트리** | **없음** (부재 정책 확인 완료: 바닐라 `/gamerule` 활용) |
| **실행 환경** | 서버 전용 / 통합 서버 콘솔 및 게임 채팅 |
| **실시간 동기화** | 즉시 적용 (서버 재시작 필요 없음) |

---

## 📜 부재 정책 및 아키텍처 안내

> 📌 **부재 정책 확인**: Item Clumps는 커스텀 Brigadier 명령어 하위 트리를 의도적으로 생략했습니다 (예: 커스텀 `/itemclumps` 루트 명령어 없음). 모든 관리 기능은 Minecraft 기본 `GameRules` 엔진에 100% 통합되어 있어 바닐라 커맨드 블록, 권한 플러그인(LuckPerms), 서버 패널(Pterodactyl, AMP)과의 완전한 호환성을 보장합니다.

---

## 🛠️ 명령어 구문 및 조회

관리자는 표준 명령어를 사용하여 현재 값을 확인하거나 변경할 수 있습니다:

### 1. 현재 값 확인
```text
/gamerule item_clumps:enable_clumping
/gamerule item_clumps:max_clump_size
/gamerule item_clumps:merge_radius
/gamerule item_clumps:render_labels
/gamerule item_clumps:label_min_count
```

### 2. 값 수정
```text
/gamerule item_clumps:enable_clumping <true|false>
/gamerule item_clumps:max_clump_size <integer>
/gamerule item_clumps:merge_radius <integer (1-10)>
/gamerule item_clumps:render_labels <true|false>
/gamerule item_clumps:label_min_count <integer (-1 to max)>
```

---

## 🖥️ 그래픽 게임 규칙 화면

싱글플레이 또는 LAN 월드의 경우:
1. **게임 메뉴** $\rightarrow$ **월드 편집** (또는 **새 월드 만들기** $\rightarrow$ **게임 규칙**)으로 이동합니다.
2. **"Item Clumps"**라는 이름의 사용자 정의 카테고리로 스크롤합니다.
3. 체크박스로 활성화 여부를 전환하거나 텍스트 필드에 직접 숫자를 입력합니다.

---

## 🔗 관련 문서 (MC 26.2)
* [[26.2 GameRules 참조표|ko_kr-26.2-GameRules]]
* [[26.2 구성 및 GUI|ko_kr-26.2-Configuration]]
* [[26.2 자주 묻는 질문 및 진단|ko_kr-26.2-Troubleshooting-and-FAQ]]
