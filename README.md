# Coding Now — 배포 저장소

[coding-now.com](https://coding-now.com) 에서 제작한 프로그램들의 **배포용 저장소**입니다.
실행 파일(Portable zip)·스크린샷·릴리스 노트가 이곳에 올라옵니다.

> 제작자: **Joseph.han** · 블로그: [coding-now.com](https://coding-now.com)

---

## 📦 배포 프로그램

### 1. GUI Apps Controller

트레이에 상주하면서 등록한 프로그램을 **지정한 시간에 자동 실행**해 주는 작은 도구.
Windows 작업 스케줄러보다 훨씬 단순하게, **한 화면에서 표로 모든 일정을 관리**합니다.
자동매매 HTS 기동, 매일 백업 스크립트, PC 자동 잠금 등 일상 자동화에 최적.

![GUI Apps Controller 메인 창](GuiAppsController/app_control.png)

- **버전**: 1.6.0
- **OS**: Windows 10/11 (x64)
- **다운로드**: [GuiAppsController-Setup-1.6.0.exe](GuiAppsController/GuiAppsController-Setup-1.6.0.exe)
- **사용법**: [상세 가이드 보기](GuiAppsController/blog.md)
- **인터랙티브 데모**: [브라우저에서 미리보기](https://htmlpreview.github.io/?https://github.com/cflab2017/codingnow_release/blob/main/GuiAppsController/demo.html) · [HTML 소스](GuiAppsController/demo.html)

**주요 기능 (무료)**
- 매일 / 매주(요일 선택) / 1회 일정 — 클릭 두 번이면 등록·편집·삭제
- "다음 실행" 시각 자동 계산 표시 — 일정이 의도대로 잡혔는지 한눈에 확인
- **[지금 실행]** 버튼으로 일정과 무관하게 즉시 실행 (등록 직후 검증용)
- 실행 히스토리 영구 저장 (최근 500개, 성공/실패 컬러 강조)
- JSON 가져오기 / 내보내기 — PC 간 일정 동기화
- Windows 절전/재개 이벤트 감지 — 노트북을 닫았다 열어도 일정 정상 동작
- 다크 모드 자동 전환, 다중 선택 일괄 작업, 검색 필터

**Pro 기능 (라이선스 키로 활성화)**
- **Telegram 봇 원격 제어** — 외부에서 `/list`·`/run`·`/screenshot`·`/lock`·`/shutdown` 등으로 PC 제어
- 하나의 인스톨러로 설치하고, 구매 시 발급받은 라이선스 키를 설정 → License 탭에 입력하면 잠금 해제됩니다.

---

### 2. StarCraft Minimap Radar

SC:R 미니맵을 픽셀로 감시해 **적의 이동·본진 침입을 실시간으로 알려주는** 무료 오버레이.
게임 프로세스에 접근하지 않고, 내 화면에서 지정한 미니맵 영역만 캡처해 픽셀 색을 분석합니다.

> **쓰기 전에 확인해 주세요.** 이 프로그램을 써도 계정에 문제가 없다고 보장하지 않습니다. 블리자드 약관 1.C.ii 는 블리자드가 명시적으로 허가하지 않은 방법으로 다른 사람보다 유리해지는 것을 금지하고, 어기면 이용 권한을 정지하거나 취소할 수 있다고 적고 있습니다. 화면만 캡처하는 방식이 여기에 해당하는지는 확인하지 못했으니, [블리자드 최종 사용자 라이선스 계약(영문 · 2024-03-21 개정)](https://www.blizzard.com/en-us/legal/fba4d00f-c7e4-4883-b8b9-1b4500a402ea/blizzard-end-user-license-agreement)을 직접 읽고 판단해 주세요.

![StarCraft Minimap Radar](StarCraftMinimapRadar/StarCraftMinimapRadar_03.png)

- **버전**: 0.5.1
- **OS**: Windows 10/11 (x64)
- **다운로드**: [StarCraftMinimapRadar-0.5.1-portable-x64.zip](StarCraftMinimapRadar/StarCraftMinimapRadar-0.5.1-portable-x64.zip)
- **사용법**: [상세 가이드 보기](StarCraftMinimapRadar/blog-promo.md)

**주요 기능**
- 미니맵의 빨강 픽셀(=적) 변화를 감지해 상태창에 즉시 표시
- 본진 영역에 적이 진입한 순간 시스템 사운드 + 빨간 펄스로 경고
- 클릭 통과(click-through) 오버레이 — 게임 조작에 영향 없음
- 단축키로 미니맵/본진 영역 지정, 알람 토글
- 한국어 / English 지원
- Portable — 설치 불필요, .NET 런타임 내장

---

### 3. 라디오 (OfficeRadio)

CBS **표준FM 98.1 · 음악FM 93.9 · JOY4U**를 필요할 때 켜서 듣는 작은 창.
지금 하는 프로그램과 **지금 들리는 곡 · 오늘 선곡표**까지 한 화면에 보여 줍니다.

> CBS의 공식 앱이 아닌 개인 제작 프로그램입니다. 방송 저작권은 CBS에 있고, 녹음 · 재송출 기능은 없습니다.

![라디오 아이콘](OfficeRadio/radio.png)

- **버전**: 1.2.1
- **OS**: Windows 10/11 (x64)
- **다운로드**: [OfficeRadio-Setup-1.2.1.exe](https://github.com/cflab2017/codingnow_release/raw/main/OfficeRadio/OfficeRadio-Setup-1.2.1.exe) (42MB, 누르면 바로 받아짐)
- **사용법**: [사용법 보기](OfficeRadio/guide.md)

**주요 기능**
- 채널 칸 클릭 또는 `1` · `2` · `3` 키로 바로 듣기, 끊기면 스스로 다시 연결
- 채널마다 지금 프로그램 · DJ · 시간, 지금 들리는 곡과 오늘 선곡표 (곡 두 번 클릭 = 복사)
- 앱 볼륨과 Windows 메인 볼륨을 한 창에서 조절
- 최소화하면 트레이로, Windows 로그인 때 자동 실행 (트레이 대기 · 바로 재생 선택)
- 재생 엔진(mpv) 포함 — 따로 설치할 것 없음, 내 계정에만 설치 (관리자 권한 필요 없음)

---

## 🚀 사용 방법

각 프로그램의 **다운로드** 링크에서 파일 받기:
- **GUI Apps Controller**: `.exe` 설치 파일 실행 → 트레이 아이콘 확인
- **StarCraft Minimap Radar**: zip 압축 풀고 `.exe` 실행 (설치 불필요)
- **라디오**: `.exe` 설치 파일 실행 → 바로 재생 (최소화하면 트레이)

> Windows SmartScreen 경고가 뜨면 **추가 정보 → 실행**으로 진행하세요. (자체 서명 도구)

---

## 📜 라이선스

각 프로그램의 라이선스는 해당 소스 코드 저장소를 참고해주세요.
라디오에 같이 넣은 재생 엔진 mpv(GPL)와 Vulkan Loader(Apache-2.0)의 버전 · 소스는 [라디오 사용법의 "라이선스 · 출처"](OfficeRadio/guide.md#라이선스--출처)에 있습니다.

---

## 💬 문의 / 제보

- 블로그: [coding-now.com](https://coding-now.com)
- 버그 / 제안: 각 프로그램의 소스 저장소 Issues 페이지
