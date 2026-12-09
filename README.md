# notch.

DES204 Tangible Interaction & Interfaces (2026 가을) 프로젝트. 송준혁, 신민용.
카드에 구멍을 뚫어 AI와 함께한 프로젝트를 끝내고 돌아보는 디바이스.

웹 프로토타입: https://tangible-kappa.vercel.app

## 인터랙션
1. 카드 꽂기: 그 프로젝트의 폴더가 열림
2. 짧게 눌러 빼기: 형광 그린 버튼을 한 번 누르면 카드만 깨끗하게 나옴. 하던 일은 멈춘 채 남음
3. 길게 눌러 끝내기: 버튼을 길게 누르면 기기 안에서 구멍이 뚫려 나옴. AI 기억에 끝났다고 적힘
4. 뚫린 카드 걸기: 걸이 바에 걸면 노트북에 그 프로젝트의 갈래 지도가 펼쳐짐
5. 캐비넷에 보관: 다 본 카드는 이름과 날짜를 적어 캐비넷 윗면 걸이 바에 걺. 먼저 끝낸 카드들은 서랍에 꽂혀 있음

## 형태
- 몸체와 걸이 바: 알루미늄 비드블라스트
- 앞 평면: 흰색 PC, 아래에 NFC
- 버튼: 형광 그린 #B0FF38, 오른쪽 위 모서리
- 카드: 국제 규격 85.6 x 54mm, 아래 슬롯에 가로로 꽂음
- 기기 폭 108mm

## 폴더
- `web/index.html` : 웹 프로토타입 (three.js, 영문). Vercel이 `web/`을 그대로 배포
- `web/notch_device.glb` : 웹용 모델. `notch_scene_A_final` 씬에서 부품 9개만 뽑아 가볍게 줄임
  (`N_body`, `N_plate`, `N_button`, `N_bar`, `N_card`, `N_cardpunched`, `N_cardhung`, `N_cable`, `N_boot`)
- `web/notch_cabinet.glb` : 카드 캐비넷. `notch_card_cabinet.blend`에서 내보냄 (오브젝트 이름 앞에 `C_`). 책상 위, 벽에 등을 붙여 세움
- `web/notch_laptop.glb` : 맥북 프로 15 모델 (model+model, OBJ에서 실제 폭 359mm로 맞춰 내보냄). 화면은 아래 화면 패널을 작게 그린 그림
- `web/real.html` : 이번 학기 실제 기록 지도 옛 버전 (한글, 곡선). 지금 지도는 `index.html`이 ui revision v1 기준으로 직접 그림
- `blender/`, `renders/` : knot. 시절 작업 파일과 렌더. 최신 블렌더 씬과 렌더는 레포 밖에서 관리

## 진행 상태 (12/9)
- 01~05 동작 구현. 순서 없이 부품을 누르는 대로 동작하고, 슬롯과 걸이 바는 동시에 쓰지 않음
- 노트북 화면과 갈래 지도 팝업은 피그마 ui revision의 `UI v1 — 4px 그리드` 기준
