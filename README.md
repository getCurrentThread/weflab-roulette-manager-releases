# 위플랩 룰렛 관리 매니져 · 시그룰렛 (배포)

위플랩 룰렛 후원 설정을 돕는 비공식 도구의 배포 저장소입니다. 위플랩 공식 기능이 아닙니다.

## 내려받기

최신 버전은 [Releases](https://github.com/getCurrentThread/weflab-roulette-manager-releases/releases/latest)에 있습니다.

| 파일 | 설명 |
|---|---|
| `weflab-roulette.user.js` | 룰렛 관리 매니져 유저스크립트. Chrome에 [Tampermonkey](https://www.tampermonkey.net/)를 설치한 뒤 [이 주소](https://github.com/getCurrentThread/weflab-roulette-manager-releases/releases/latest/download/weflab-roulette.user.js)를 엽니다. |
| `SigRoulette-Setup-<버전>.exe` | 시그룰렛 프로그램(Windows) 설치 파일. 코드 서명이 없어 브라우저와 Windows가 경고할 수 있습니다. |
| `weflab-roulette.meta.js` | Tampermonkey가 업데이트를 확인할 때 읽는 파일입니다. |

## 알아 둘 점

- 유저스크립트는 위플랩 화면의 입력칸만 읽고 채웁니다. 실제 반영은 위플랩의 '설정 저장'을 직접 눌러야 합니다.
- 시그룰렛 프로그램은 설정, 곡, 기록을 이 PC에만 둡니다.
- 0.7.0부터 로그인이 없습니다. 0.6.x에서 Google 계정에 저장한 백업은 옮겨지지 않습니다.
