# Yakuza: Dead Souls 실행 메모 (Windows)

작성일: 2026-12-08

## 한 줄 요약

릴리스 압축을 풀고, 런처로 게임 파일을 설치하고, 셰이더 준비를 마친 뒤 실행했다.
게임이 정상 실행됐고 컨트롤러도 인식됐다. 직접 컴파일한 것은 없다.

## 진행 과정

1. **릴리스 내려받기**
   - https://github.com/IvanBarbosaFilho/Yakuza-Dead-Souls-Recomp/releases/latest
   - `DeadSouls-Windows.zip` (런처 버전 v0.3.1)
2. **압축 풀기**
   - 위치: `%USERPROFILE%\Downloads\DeadSouls-Windows`
3. **런처 실행**
   - `Dead Souls Launcher.exe`
4. **게임 설치 (Install 탭)**
   - 미국판 `BLUS30826` 게임의 추출 폴더를 선택했다.
   - 런처가 게임 파일을 설치 폴더의 `game\`으로 **복사**했다.
   - 파일 검증 결과: 5366개 모두 정상 (`All 5366 game files are intact.`)
5. **셰이더 준비**
   - 게임에서 쓸 그래픽 파이프라인을 이 PC의 그래픽 드라이버용으로 미리 만드는 단계다.
   - 마지막 기록: 28044개 중 28042개 생성, 실패 0개
6. **Play**
   - 정상 실행됨.
   - 컨트롤러 연결됨. 로그에는 `8BitDo Ultimate 2 Wireless Controller for PC`로 인식되고
     버튼 아이콘은 Xbox 형태로 표시된다.

## 파일이 저장된 위치

### 설치 폴더: `%USERPROFILE%\Downloads\DeadSouls-Windows`

| 경로 | 내용 | 크기 (작성 시점) |
|---|---|---|
| `Dead Souls Launcher.exe` | 런처 | |
| `engine\` | 컴파일된 실행 파일(`KenzanRecomp.exe`), 게임 모듈(DLL), 셰이더 시드 | 약 0.66 GB |
| `game\` | 복사해 온 게임 파일 | 약 19.96 GB |
| `work\gamedata\` | 세이브 | |
| `work\hdd0\` | PS3 하드디스크 역할을 하는 폴더 | 약 4.97 GB |
| `work\logs\` | 설치, 셰이더, 실행 로그 | |
| `mods\` | 모드 폴더 | |

### 설치 폴더 바깥

| 경로 | 내용 | 크기 (작성 시점) |
|---|---|---|
| `%APPDATA%\deadsouls-port\settings.ini` | 게임 안 F2 메뉴 설정 | 아주 작음 |
| `%LOCALAPPDATA%\ps3recomp\shader_cache\` | 셰이더 캐시 | 약 0.29 GB |

### 헷갈리기 쉬운 점

- 게임은 원래 있던 게임 파일 위치를 읽는 것이 **아니라**, 설치 폴더의 `game\` 복사본을 읽는다.
- `%APPDATA%` 쪽에 있는 것은 F2 설정과 셰이더 캐시뿐이다.
  게임 파일, 실행 파일, 세이브는 설치 폴더 안에 있다.
- 소스 저장소(`github\Yakuza-Dead-Souls-Recomp`)는 설치와 실행에 쓰이지 않았다.

## 관리 방법

- **세이브 백업:** `work\gamedata\dev_hdd0\home\00000001\savedata` 폴더를 복사한다.
- **설치 폴더 옮기기:** 폴더 전체를 옮기면 된다 (README 설명 기준, 직접 해 보지는 않음).
- **삭제:** 설치 폴더, `%APPDATA%\deadsouls-port`, `%LOCALAPPDATA%\ps3recomp\shader_cache`를 지운다.
  지우기 전에 세이브를 백업한다.

## 조작키

| 키 | 기능 |
|---|---|
| F1 | FPS 표시 |
| F2 | 설정 메뉴 |
| F3 | 현재 화면 / PS3 원본 화면 비교 |
| Alt+Enter | 전체 화면 |

## 문제가 생기면

- 실행 로그: `work\logs\last_run_err.txt`
- 설치 검증 결과: `work\logs\game_check.txt`
- 느릴 때: 런처의 Low 프리셋(30 FPS) 또는 Pedestrians를 Minimal로 설정
