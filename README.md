# FOX POE2 보관함 시세 (FOX POE2 Stash Tracker)

Path of Exile 2 (POE2) 공개 보관함 가치 추적 · 24×24 그리드 시각화 · 인게임 `Ctrl+D` 즉석 시세 조회를 지원하는 경량 Windows 데스크톱 오버레이입니다.

![Preview](docs/preview.png)

## 주요 기능
- **공개 보관함 실시간 스캔 & 1시간 자동 갱신**: 로그인/쿠키(`POESESSID`) 없이 공개 탭 자동 스캔 + 로컬 캐시(`stash_cache.json`) 즉시 복원
- **고속 공용 시세 번들**: `poe.ninja` 12개 카테고리 시세 + 한/영 아이템 사전 4,011개 + Trade2 스탯 ID 7,420개 + 영→한 옵션 번역 3,001개 (0.7초 로드)
- **정밀 장비 시세 산정**: 무기 퀄리티 20% (`Q20`) 환산 `pDPS`, 미끼 매물 필터링, 최소 3개 이상 유사 표본 군집 중앙값 + 신뢰도 표시
- **인게임 즉석 시세 팝업 (`Ctrl+D` / `F2`)**: 저수준 키보드 훅(`WH_KEYBOARD_LL`)으로 WASD 이동 충돌 없이 커서 옆 미니 시세 팝업 표시 (`Alt+T` 메인 창 토글)
- **2패널 PoE2 상세 카드 & 24×24 그리드**: 아이템 아이콘, 접두/접미 티어, 본인 등록가(`✓`) 구분 표시, `🌐 비교 매물` 공식 거래소 바로가기, `Ctrl+C` 비공개 탭 누적 탭 분리
- **멀티모니터 반응형 UI**: `⬜` 최대화/복원, `📌 항상위 ON/OFF`, 한/영 즉시 전환

## 다운로드 및 실행 (Windows)
1. [Releases](https://github.com/NightFox0486/fox-poe2-stash/releases/latest)에서 `FoxPOE2Stash.exe` 다운로드
2. 실행 시 Windows 관리자 권한(UAC) 허용 *(관리자 권한으로 실행되는 PoE2 게임 창에서 `Ctrl+D` 즉석 조회가 동작하기 위해 필요)*
3. 계정명#태그 확인 후 **`🔄 공개 보관함 스캔`** 클릭

## 개인정보 안내
- 계정명·캐릭터명·보관함 내역은 사용자 PC 로컬에만 저장되며 외부 서버로 전송되지 않습니다.
- 모든 시세·사전·캐시는 사용자 PC 로컬에서 직접 조회 및 저장됩니다.

## 라이선스
MIT License (한/영 사전 및 스탯 데이터는 MIT 라이선스 [Exiled-Exchange-2](https://github.com/Kvan7/Exiled-Exchange-2) 공개 데이터 활용)
