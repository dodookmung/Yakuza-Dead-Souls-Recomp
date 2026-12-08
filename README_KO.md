<p align="center">
  <img src="packaging/linux/deadsouls.png" width="160" alt="Dead Souls Recomp logo">
</p>

<h1 align="center">Yakuza Dead Souls Recomp 한글 번역</h1>

**용과 같이 OF THE END (PS3, 2012)를 Linux 및 Windows용 실제 PC 프로그램으로 재컴파일했습니다.**<br>
플레이 중 에뮬레이터를 사용하지 않습니다.

[![Latest release](https://img.shields.io/github/v/release/IvanBarbosaFilho/Yakuza-Dead-Souls-Recomp?label=latest&color=b0221e)](../../releases/latest)
[![Linux](https://img.shields.io/badge/Linux-AppImage-FCC624?logo=linux&logoColor=black)](#linux)
[![Windows 10/11](https://img.shields.io/badge/Windows-10%20%7C%2011-0078D6?logo=windows&logoColor=white)](#windows)
[![Renderer: Vulkan](https://img.shields.io/badge/renderer-Vulkan-AC162C?logo=vulkan&logoColor=white)](#how-it-works)
[![60 FPS](https://img.shields.io/badge/frame%20rate-60%20FPS-6250d6)](#what-you-get)

> **베타 버전입니다.** Linux에서 게임을 시작하고 진행할 수 있지만, 아직 소수의 사용자와 PC에서만 테스트되었습니다.
> 발견한 문제를 [제보](../../issues)해 주세요.

## 이 프로젝트에 대해

용과 같이 오프 더 엔드에는 공식 PC 버전이 없습니다. 이 포트는 게임의 PS3 코드(PowerPC 메인 프로그램과 SPU
프로그램)를 C/C++로 변환한 뒤 PC용으로 컴파일합니다. 이후 게임은 CPU에서 직접 실행되며, Vulkan을 통해 그래픽을
렌더링하고 1080p 이상의 해상도와 60 FPS를 지원합니다.

> **본인이 소유한 게임 사본이 필요합니다.** 릴리스에는 포트, 엔진, 런처, 재컴파일된 게임 코드와 재컴파일 코드 실행에
> 필요한 게임 프로그램에서 가져온 두 가지 요소가 포함됩니다. 하나는 메인 실행 파일인 `EBOOT_60.elf`
> (60 FPS 패치 적용)와 원본 30 FPS 모드용 `EBOOT.elf`이고, 다른 하나는 이미 Vulkan용으로 변환된 게임 셰이더
> (`shader_seed`, 셰이더 컴파일 시 버벅임 방지)입니다. 다만 **게임 데이터는 포함되지 않습니다**. 모델, 텍스처,
> 사운드, 영상, 텍스트는 모두 본인의 디스크에서 가져오며, 디스크가 없으면 포트를 실행할 수 없습니다.

## 설치

1. [최신 릴리스](../../releases/latest)에서 사용하는 시스템용 패키지를 다운로드합니다.
   - **Linux:** `DeadSouls-x86_64.AppImage`
   - **Windows:** `DeadSouls-Windows.zip`을 로컬 드라이브의 폴더에 압축 해제합니다. 예:
     `C:\Games\DeadSouls` (*Program Files* 안은 피하세요).
2. 실행합니다 (`DeadSouls-x86_64.AppImage`, 또는 Windows에서는 `Dead Souls Launcher.exe`). 처음 실행하면
   **Install** 탭이 열립니다.
3. 본인의 게임을 선택합니다. 미국판 **BLUS-30826 v1.00**의 **복호화된** 디스크 이미지(`.iso`)([지원되는 게임
   사본](#which-copy-of-the-game) 참조) 또는 `PS3_GAME` 폴더가 포함된 압축 해제 폴더를 선택한 뒤
   **Install**을 누릅니다.
4. **Play**를 누릅니다.

설치는 게임을 포트 전용 폴더로 복사하고 포트가 재컴파일된 원본 디스크와 모든 파일을 대조합니다. 약 22 GB의 여유
공간과 몇 분 정도가 필요합니다. 디스크 이미지는 읽기만 할 뿐 변경하지 않습니다.

## 필요 사양

- **게임 사본:** 아래의 [지원되는 게임 사본](#which-copy-of-the-game)을 확인하세요. 지원되는 버전은 하나뿐입니다.
- **PC 사양:** 64비트 Linux 또는 Windows 10/11, AVX2 지원 CPU(Intel 4세대 또는 AMD Ryzen 이상), Vulkan 지원
  그래픽 카드, RAM 16 GB, 여유 디스크 공간 약 25 GB.

<a id="which-copy-of-the-game"></a>
## 지원되는 게임 사본

포트는 게임의 특정 한 버전을 기준으로 재컴파일되었으며, **그 버전만 작동합니다**.

| | |
|---|---|
| **게임** | 용과 같이 오프 더 엔드 |
| **지역** | **북미판 USA**, 영어 |
| **플랫폼** | PlayStation 3, Blu-ray Disc |
| **시리얼** | **BLUS-30826** (디스크 내부는 `BLUS30826`) |
| **버전** | **1.00** (디스크의 `PARAM.SFO`에 `APP_VER 01.00`) |
| **이미지** | **복호화된** 디스크 이미지(`.iso`) 또는 디스크를 추출한 폴더(`PS3_GAME` 포함) |

**미지원:** 유럽판, 일본판(*Ryū ga Gotoku OF THE END*), 디지털(PSN) 버전. 디스크를 있는 그대로 설치해야 합니다.
이 포트는 버전 1.00 기준으로 제작되었습니다.

**복호화 필요:** Blu-ray 원본 덤프(예: 별도의 디스크 키가 있는 Redump 방식의 `.iso`)는 **암호화되어** 있으며,
런처가 게임 파일을 읽을 수 없습니다. 먼저 PS3Dec와 디스크 키를 사용해 복호화하거나, 이미 복호화된 디스크
이미지(대개 `.dec.iso`)를 사용하세요.

**포트 테스트에 사용된 이미지:**

```
Yakuza - Dead Souls (USA).iso
size   21,724,135,424 bytes
SHA-1  62e2f02c6675cc41da4979bfa104a14843e96cc3
MD5    67cb7f713dca7a241853d9e77de8353c
```

같은 디스크를 복호화한 다른 이미지라도 해시가 바이트 단위로 일치하지 않을 수 있으며, 이는 문제가 없습니다.
런처는 이미지 해시를 검사하지 않습니다. BLUS30826이 아닌 디스크는 거부하며, 복사 후 포트 제작에 사용된 원본
디스크와 **5,366개 게임 파일**을 하나씩 대조합니다. 파일이 변경되거나 누락되면 Install 탭에 해당 파일이 표시됩니다
(전체 목록은 `work/logs/game_check.txt`에 있습니다). 암호화된 이미지는 이 검사에 실패합니다.

<a id="what-you-get"></a>
## 제공 기능

- 게임 전체에 원래 속도를 유지하는 내장 [커뮤니티 프레임 레이트 패치](#credits)를 적용한 **60 FPS**를 제공합니다.
  또는 저사양 PC를 위한 PS3 수준의 **30 FPS**를 사용할 수 있습니다. 런처 설정의 *Frame rate* 또는 *Low* 프리셋에서
  선택할 수 있으며, 제목 화면 기준으로 CPU 사용량을 약 1/4 줄입니다.
- **저사양 PC용 보행자 수 감소:** 런처의 Performance 페이지와 F2 메뉴에서 보행자 수준(Normal / Reduced /
  Minimal)을 선택할 수 있습니다. Minimal에서는 번화한 거리에서 약 CPU 코어 하나분의 부하를 줄일 수 있습니다.
  기본값과 Standard 및 High 프리셋은 Reduced를, Low 프리셋은 Minimal을 사용합니다. 변경 사항은 다음 구역 진입 시
  적용됩니다.
- **로딩 중에도 안정적인 60 FPS:** 모델이나 적을 불러올 때 게임이 30 FPS로 떨어지지 않습니다.
- **네이티브 1080p 이상:** 내부 해상도 720p / 1080p / 1440p / 4K와 SMAA 또는 FXAA, MSAA, 선명도 조정,
  이방성 필터링을 지원합니다.
- 별도 설정 없이 사용할 수 있는 모든 컨트롤러 또는 키보드와 마우스를 지원하며, 모든 버튼을 다시 매핑할 수 있습니다.
- 인게임 설정 메뉴, 프레임 레이트 카운터, 원본 PS3 화면 상태 전환 키를 제공합니다.
- PS3 고유 형식의 세이브 파일을 포트 폴더에 저장합니다.
- 치트 및 접근성 옵션(F2 → Cheats)을 기본적으로 모두 꺼짐 상태로 제공합니다.
  - 전투: 무적, 일격 처치, 데미지 배율, 히트 게이지 무한, 장전 없는 무한 탄약, 아이템 무한;
  - 진행: 다량의 돈, 다음 처치 시 최대 레벨, 어빌리티 포인트 무한;
  - 접근성: 자동 QTE 및 연타 대신 버튼 홀드.

이 방식으로 변경한 돈, 경험치, 어빌리티 포인트는 실제로 저장되며, 다음 세이브 시 게임에 기록됩니다. 처음 상태의
게임을 유지하려면 먼저 세이브를 복사하세요. 일격 처치 치트에도 보스는 1 HP에서 멈추는데, 이는 필살 장면이 시작되는
게임의 방식입니다.

### 키

| 키 | 동작 |
|---|---|
| **F1** | FPS 카운터 |
| **F2** | 포트 설정 메뉴 |
| **F3** | 현재 화면과 원본 PS3 화면 비교 |
| **Alt+Enter** | 전체 화면 |

게임은 기본적으로 컨트롤러 버튼을 사용합니다. 키보드로는 런처의 **Controls** 탭 또는 F2 → Controls에서 다시
매핑할 수 있습니다. 플레이 중에는 마우스 커서가 숨겨지고, F2 메뉴가 열릴 때 다시 나타납니다.

<a id="linux"></a>
## Linux

`DeadSouls-x86_64.AppImage`는 최근 64비트 배포판이라면 대부분 실행할 수 있습니다. 필요한 라이브러리를 자체적으로
포함하고 시스템의 그래픽 드라이버를 사용합니다. 실행 권한을 부여한 뒤(`chmod +x`) 시작하세요.

설정, 설치된 게임, 세이브, 로그는 `~/.local/share/deadsouls-port/`에 있고, 인게임 메뉴 설정은
`~/.config/deadsouls-port/`, 셰이더 캐시는 `~/.cache/ps3recomp/shader_cache/`에 있습니다.

<a id="windows"></a>
## Windows

`Dead Souls Launcher.exe`와 옆의 `engine` 폴더가 포트 전체입니다. Windows에 별도 프로그램을 설치할 필요가 없으며
Visual C++ 런타임도 필요하지 않습니다. 설정(`deadsouls.ini`, `input.toml`), 설치된 게임(`game\`), 세이브 및
로그(`work\`)가 모두 같은 폴더에 있으므로 폴더를 이동하거나 복사해도 계속 실행할 수 있습니다. 인게임 메뉴 설정
(`%APPDATA%\deadsouls-port`)과 셰이더 캐시(`%LOCALAPPDATA%\ps3recomp\shader_cache`)는 폴더 밖에 있습니다.
제거하려면 폴더와 이 두 위치를 삭제하면 됩니다.

프로그램이 코드 서명되어 있지 않아 처음 실행 시 Windows SmartScreen 경고가 표시될 수 있습니다.
**추가 정보 → 그래도 실행**을 선택하세요.

## 자주 묻는 질문

**세이브는 어디에 있나요?**
포트 데이터 폴더의 `work/gamedata/dev_hdd0/home/00000001/savedata`에 있습니다(Linux:
`~/.local/share/deadsouls-port/`, Windows: 포트 폴더). PS3 세이브 형식이므로 가져오거나 내보낼 수 있습니다.

**RPCS3 세이브를 사용할 수 있나요?**
가능합니다. RPCS3의 `dev_hdd0/home/00000001/savedata`에서 `BLUS30826…` 폴더를 위 폴더로 복사하세요.

**머리카락 같은 물체가 1~2초 늦게 나타납니다 (Windows).**
기본 설정에서는 아직 준비되지 않은 셰이더를 쓰는 물체를 그 셰이더가 만들어질 때까지 잠깐 빼고 그립니다.
`engine\defaults.env` 맨 아래에 다음 줄을 추가하면 셰이더가 준비될 때까지 기다렸다가 그립니다.

```
PS3RECOMP_VK_PIPE_ASYNC=0
```

대신 새 셰이더가 처음 나오는 순간 화면이 잠깐 멈출 수 있습니다. 되돌리려면 그 줄을 지우세요. 적용되면
`work\logs\last_run_err.txt`에 `async off (PS3RECOMP_VK_PIPE_ASYNC=0`이 기록됩니다. 런처로 업데이트하면
`defaults.env`가 새 파일로 바뀌어 이 줄이 사라질 수 있으니 업데이트 후 다시 추가하세요.

**게임 화면이나 실행이 이상하거나 멈추거나 종료됩니다.**
PC의 CPU와 그래픽 카드, 문제가 발생했을 때 수행 중이던 작업, 로그 `work/logs/last_run_err.txt`를 함께
[이슈를 등록](../../issues)해 주세요(런처의 **Log** 탭에서 내용을 확인하고 폴더를 열 수 있습니다).

<a id="how-it-works"></a>
## 작동 방식

- [ps3recomp](https://github.com/sp00nznet/ps3recomp)는 게임의 PPU(PowerPC) 코드, SPU 프로그램 및 필요한 PS3 펌웨어
  모듈을 C/C++로 변환하고, clang이 이를 게임 모듈(`libInfamous2Game_60.so` /
  `KenzanGame_60.dll`)로 컴파일합니다.
- 엔진은 PS3 시스템의 파일, 스레드, 오디오, 입력, 세이브, 시스템 대화 상자를 대체하며, PS3 그래픽 칩 명령을
  Vulkan으로 원하는 내부 해상도에서 렌더링합니다. 부하가 큰 SPU 작업은 네이티브 코드로 실행되고, SPU 작업 체인은
  PC의 스레드에서 실행됩니다.
- 런처(Rust, egui)는 게임 설치, 설정 관리, 엔진 실행을 담당합니다.

| 폴더 | 설명 |
|---|---|
| [`engine/`](engine/) | 엔진: 재컴파일러(`engine/tools/`)와 런타임(`engine/runtime/`, `engine/libs/`). [sp00nznet의 ps3recomp](https://github.com/sp00nznet/ps3recomp)를 기반으로 [inFAMOUS 2 포트](https://github.com/SamiEnazi/infamous2-port)와 [Kenzan 포트](https://github.com/IvanBarbosaFilho/Yakuza-Kenzan-Recomp)의 포크를 거쳐 Dead Souls용 변경 사항을 적용했습니다. MIT 라이선스, [`engine/LICENSE`](engine/LICENSE). |
| `port/` | 엔진 실행 파일과 진입점, 게임 설정, 연결 코드입니다. |
| `launcher/` | 런처입니다. |
| `tools/` | 모듈 빌더와 릴리스 도구입니다. |
| `packaging/` | Linux용 AppImage와 Windows용 폴더입니다(Linux에서 크로스 빌드). |

<details>
<summary>소스에서 빌드하기</summary>

빌드에는 본인이 소유한 복호화된 `EBOOT.BIN`과 `engine/tools/`의 도구로 재컴파일한 PS3 펌웨어 모듈이 필요합니다.
게임 코드나 재컴파일된 코드는 이 저장소에 포함되지 않습니다. Linux에서는 다음 명령을 실행합니다.

```
bash packaging/linux/build_appimage.sh
bash packaging/windows/build_windows.sh   # Windows 폴더를 크로스 빌드(clang-cl + xwin)
```
</details>

<a id="credits"></a>
## 크레딧

- **FlexBy**: 이 게임을 위한 RPCS3 60 FPS 패치로, 포트가 재컴파일 전에 게임 코드에 적용합니다.
- Ned Heller / sp00nznet 및 기여자들의 **[ps3recomp](https://github.com/sp00nznet/ps3recomp)**:
  이 포트가 기반으로 하는 재컴파일러와 런타임(MIT).
- SamiEnazi 및 기여자들의 **[inFAMOUS 2 네이티브 PC 포트](https://github.com/SamiEnazi/infamous2-port)**:
  Vulkan 렌더러, 설정 메뉴, Windows 지원을 제공하는 이 포트의 시작점(MIT).
- **[RPCS3](https://github.com/RPCS3/rpcs3)**와 개발팀:
  포트를 비교한 기준이며, PS3에 관해 알려진 많은 정보의 출처입니다. **RPCS3 코드는 포함되지 않습니다**
  (RPCS3는 GPL).
- 서드파티 라이브러리는 각각 자체 라이선스를 따릅니다: [SDL2](https://libsdl.org) (zlib),
  [Vulkan-Headers](https://github.com/KhronosGroup/Vulkan-Headers) (Apache-2.0),
  [glslang](https://github.com/KhronosGroup/glslang) (BSD-3 and others),
  [Dear ImGui](https://github.com/ocornut/imgui) (MIT), [SMAA](https://github.com/iryoku/smaa) (MIT),
  [egui](https://github.com/emilk/egui) (MIT/Apache-2.0), 설치용으로 수정 없이 포함된
  [7-Zip](https://www.7-zip.org) (LGPL), Shippori Mincho 글꼴(SIL OFL 1.1). 라이선스 파일은
  `engine/third_party/`, `launcher/assets/`, 릴리스의 `licenses/` 폴더에 있습니다.

## 법적 고지

이 프로젝트는 게임을 소유한 사용자들을 위한 팬 프로젝트입니다. SEGA 또는 Sony Interactive Entertainment와 제휴하거나
승인받은 것이 아닙니다. *Yakuza* / *Ryu ga Gotoku* / *Like a Dragon*은 SEGA의 상표입니다.

이 저장소에는 게임 데이터, 펌웨어, 키가 포함되지 않습니다. 게임 파일이나 설치된 사본을 공유하지 마세요.
