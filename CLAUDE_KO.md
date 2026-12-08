# Yakuza: Dead Souls - PC 포트 (ps3recomp, LLE)

**Yakuza: Dead Souls (BLUS30826 v01.00, 북미판만)**를 ps3recomp 엔진으로 Linux 및 Windows용으로 포팅합니다.
Kenzan 포트에서 계승한 엔진이므로 `KenzanRecomp`, `kenzan`, `KZ_*` 등의 이름이 사용됩니다.
항상 **한국어**로 답변합니다.

## 프로젝트 소유자의 규칙

- **소유자가 요청할 때만 커밋 및 푸시합니다.** 커밋 식별자는 다음과 같습니다.
  `-c user.email=185492043+IvanBarbosaFilho@users.noreply.github.com -c user.name=Ivan`
  커밋 트레일러는 `Co-Authored-By: Claude <noreply@anthropic.com>`입니다.
  요청 없이 기본 브랜치에 직접 커밋하지 않습니다.
- **게임에서 파생된 코드는 절대 Git에 포함하지 않습니다.** PPU/SPU lift, EBOOT, 변환된 셰이더, 게임 파일은 모두
  저장소 밖에 둡니다. 자세한 내용은 "개인 데이터"를 참조합니다. 답변에 게임 코드를 재현하지 않습니다.
- 성능 측정을 위해 소유자에게 직접 게임을 플레이하라고 요청하지 않습니다.
  소유자가 직접 측정을 제안하거나 오프라인 측정이 가능한 경우에만 측정합니다.
- 성능 향상을 약속하기 전에 먼저 측정합니다.
- 소유자가 PC를 사용 중일 때 창을 열거나 키 입력을 보내지 않습니다. 먼저 질문합니다.
- 소유자의 프로세스를 종료하거나 일시 정지하지 않습니다. 묻지 않고 세이브나 설정을 삭제하지 않습니다.
- 바이너리 교체 시 원본을 덮어쓰기 전에 `.new`로 복사한 다음 이름을 변경합니다. 중간 상태의 파일을 남기지 않습니다.
- 큰 편집을 하기 전에 대상 파일을 백업합니다.

## 구조

| 경로 | 설명 |
|---|---|
| `engine/` | ps3recomp 엔진 (PPU/SPU 런타임, RSX→Vulkan, 시스템 라이브러리) |
| `port/` | 엔진 실행 파일 (`main.cpp`, `CMakeLists.txt`, `deadsouls.manifest`) |
| `launcher/` | Rust 기반 런처 (ISO 설치, 설정, PLAY, GitHub 업데이트 확인) |
| `packaging/linux/build_appimage.sh` | `DeadSouls-x86_64.AppImage` 생성 |
| `packaging/windows/build_windows.sh` | `DeadSouls-Windows/` 생성 (**Linux에서 크로스 빌드**: clang-cl + xwin) |
| `tools/build_module.py` | lift를 게임 모듈로 컴파일 (`KenzanGame_60.dll` / `libInfamous2Game_60.so`) |
| `tools/make_shader_seed.py` | 게임 플레이 캐시로 셰이더 시드 생성 |
| `run.sh` | Linux 개발 런처로, 기본 설정의 출처 (`KZ_PRINT_ENV=1`은 패키지의 `defaults.env`로 전달) |

Linux에서 `game/`, `work/`, `port/{lle,lle_spu,out,recompiled,spu}`는 저장소 외부의 SSD를 가리키는 링크입니다.

## 개인 데이터 (Git 외부)

별도로 제공되는 `DeadSouls-private.7z` 패키지에는 다음이 포함됩니다.

- `lift/lle`, `lift/lle_spu`, `lift/out`, `lift/recompiled60`, `lift/spu`: `tools/build_module.py`의 입력인
  게임 lift입니다. Linux의 `work/port60/`은 다음과 같은 링크 구조입니다.
  `recompiled` → `lift/recompiled60`, `lle`/`lle_spu`/`out`/`spu` → `lift/…`,
  나머지(`CMakeLists.txt`, `main.cpp`, `stubs.cpp`, `kenzan_game.cpp`, `config.toml`, `run.sh`,
  `sha1_portable.h`) → `port/`.
- `work/EBOOT_60.elf`: 60 FPS 패치가 적용된 EBOOT.
- `lift/recompiled30` 및 `work/EBOOT.elf`: 원래 30 FPS 모드.
  `work/port30/`는 `recompiled`가 `lift/recompiled30`을 가리킨다는 점을 제외하면 `port60/`과 동일합니다.
  `recompiled30`은 모든 수동 수정이 반영된 `recompiled60`에서 60 FPS 패치로 변경된 98개 함수를
  원본 버전으로 교체한 것입니다. 생성은 `tools/ds_lift_mode.py`로 수행합니다(2026-12-05).
  `recompiled60`을 직접 수정한 경우 30 FPS 버전도 다시 생성합니다.
  원본 lift는 `lift/ds30/raw60`과 `raw30`에 있으며
  `lift/ds30/lift_raw.sh`와 `tools/fix_r1_return.py`가 적용됩니다.
  재생성 명령은 다음과 같습니다.
  `python3 -I tools/ds_lift_mode.py lift/ds30/raw60 lift/ds30/raw30 lift/recompiled60 lift/recompiled30.new`.
  도구는 수동 수정이 60 FPS 패치 대상 함수를 건드렸는지 (MANUAL) 경고합니다.
- `work/nchain_shapes.txt`: 검증된 SPU job 형식.
- `work/shader_seed/`: SPIR-V 셰이더 5803개와 파이프라인 레시피 27997개. 시드 ID는 `ds-20261204-1`입니다.
  이는 Linux 시드(`ds-20261203-1`, 셰이더 4375개와 레시피 16377개, 백업은 `shader_seed.bak-20261203`)에
  최종 보스까지 플레이한 Windows 캐시를 추가한 것입니다.
  2026-12-03 23:31 이전에 기록된 glslang 15 셰이더는 제외했습니다.
  창 없는 테스트에서 27997개 중 27997개 레시피가 8개 스레드로 96초 만에 컴파일되며 실패는 0개였습니다.

Windows에서는 동일한 레이아웃에 따라 `work/port60`을 junction(`mklink /J`) 또는 복사본으로 재생성합니다.

## Windows 네이티브 빌드

네이티브 스크립트는
`packaging/windows/build_windows.ps1 [toolchain] [engine] [launcher] [modules] [package]`입니다.
Visual Studio 없이 `work\win`의 xwin을 통해 LLVM과 MSVC CRT/SDK를 사용하며,
`DS_BUILD`/`DS_OUT`은 빌드 출력 위치를 다른 드라이브로 지정합니다.
스크립트에서 해결된 주의 사항은 다음과 같습니다.

- Windows의 xwin: 기본값은 권한이 필요한 symlink를 만드는 `--use-winsysroot-style` 레이아웃을 사용하며,
  라이브러리 폴더의 이름을 `x86_64`에서 `/winsysroot`가 찾는 `x64`로 변경합니다.
- xwin에는 디버그 CRT가 포함되지 않습니다. `toolchain-clangcl-native.cmake`는 컴파일러를 Release로 테스트합니다.
- 런처: `RUSTFLAGS`는 "Windows Kits"의 공백을 깨뜨리고, `--target`이 포함된 빌드 스크립트에는 전달되지 않습니다.
  변수 `LIB`는 전달됩니다.
- `defaults.env`: `run.sh`는 `work/parkwatch_off`가 있을 때만 park watch를 끕니다.

`build_windows.sh`는 빌드 매개변수의 기준입니다.

- **엔진:**
  clang-cl로 `cmake -S port -B <build> -G Ninja`,
  `-DCMAKE_BUILD_TYPE=Release`,
  `-DCMAKE_MSVC_RUNTIME_LIBRARY=MultiThreaded`,
  `-DPS3RECOMP_DIR=<repo>/engine`,
  `-DPS3RECOMP_RSX_VULKAN=ON`,
  `-DPS3RECOMP_BUILD_TESTS=OFF`,
  `-DPS3RECOMP_RL_ACHIEVEMENTS=OFF`,
  `-DPS3RECOMP_VULKAN_INCLUDE_DIR=<Vulkan SDK>/Include`,
  SDL2 2.32.10(VC), `/MT`로 빌드한 glslang(`-Dglslang_DIR`),
  `-DPS3RECOMP_REQUIRE_GUEST_PROGRAMS=ON`을 지정한 후
  `ninja KenzanRecomp`을 실행합니다.
- **모듈:**
  `python tools/build_module.py --port work/port60 --engine engine --out <dir> --dll-dir <dir> --llvm <clang-cl과 lld-link가 있는 LLVM 폴더> --host windows --jobs N`
- **런처:** `launcher/`에서 `cargo build --release`를 실행합니다(msvc 타깃, `+crt-static`).
- **패키지:** 스크립트의 `package` 섹션을 사용합니다.
  - `defaults.env`는 `run.sh`에서 생성되며 Bash가 필요합니다(Git Bash 사용 가능).
    `^(PS3|DS_|KZ_|GCM_|RSX_|PXN_|SPU_|ENG_)`만 포함하고, 경로 값을 제외하며
    `KZ_PRINT_ENV|PS3_FTRACE|PS3_JOBREC`도 제외합니다.
  - `port/deadsouls.manifest`는 필수입니다(code page UTF-8).
    없으면 발음 구별 기호가 있는 경로를 모듈이 로드할 때 오류 126이 발생합니다.

Windows 빌드의 모듈은 엔진이 export한 항목만 볼 수 있습니다.
`engine/include/ps3emu/ps3_module.h`의 `PS3_MODULE_IMPORTS` / `PS3_MODULE_LIBC` / `PS3_MODULE_VARS`
(`ps3_module_vars.h`와 `PS3_MV_DEF`)를 확인합니다.
모듈 링크 시 미해결 심볼이 발생하면 대부분 여기에 누락된 항목이 있습니다.

## Linux와 Windows 동기화

Git이 동기화 도구입니다. 작업 전에는 `git pull`을 실행하고,
단계가 끝나면 소유자가 요청한 경우에만 커밋 및 푸시합니다.
2026-12-03/04의 Windows 작업은 zip으로 이루어진 뒤 Linux에 직접 가져왔습니다
(커밋 `f965fc0`, merge `cdf304d`). Windows에도 저장소를 clone합니다.

- 줄 끝은 LF로 유지합니다. `ppu_sysprx.cpp`, `ppu_hle.cpp`, `SMAA-License.txt`는 Windows의 CRLF 때문에
  전체가 수정된 것처럼 diff에 나타났습니다.
- Windows 전용 코드(Win32 API, SEH, 디버그 레지스터)는 `#ifdef _WIN32` 안에 두고
  `#else`에는 stub을 둡니다. 가져온 직후 hwwatch와 heapwatch의 포인터 검사(`ppu_loader.cpp`)는
  Linux에서 컴파일되지 않았습니다.
- 개인 lift는 양쪽에서 동일해야 합니다. 2026-12-04에는 Linux lift에도 `tools/ds_jobwait_native.py`를 적용하여
  양쪽을 동일하게 만들었습니다. Linux의 `ds_job_wait`는 0을 반환하므로 이전처럼 busy wait으로 동작합니다.

**2026-12-04 merge 이후 Linux 상태:**
- 엔진, 60 FPS 모듈, 런처, AppImage 재빌드 완료
- `work/shader_seed`의 시드 `ds-20261204-1`
- F2 설정을 `~/.config/deadsouls-port`로 복사

창 없는 60초 테스트:
- 초당 60 flip
- 네이티브 chain 3260회 순환, STALL 없음
- 시드 가져오기 완료(셰이더 5803개)
- 27997개 레시피 사전 컴파일, 실패 0개

Linux의 glslang fingerprint는 새 Windows의 fingerprint와 동일합니다(`f94f0e00efe37055`).
셰이더 단계(`PS3RECOMP_VK_PREWARM_ONLY`)도 Linux에서 정상 동작합니다.

## 상태 (2026-12-03)

### 수정됨 (2026-12-03, 실제 플레이로 추가 확인 필요): Windows 부팅 시 정지

- **원인:** 네이티브 chain의 매 순환 끝부분에 발생한 경쟁입니다.
  인터프리터가 명령을 한 번에 하나씩 읽었고, 순환 끝의 job(`JOB 4029C780`, 시작으로 돌아가는 `NEXT` 직전)이
  워커에서 실행되는 순간 PPU가 순환 완료를 확인하고 인터프리터가 `NEXT`를 읽기 전에 전체 목록을 새 JTS로 덮어썼습니다.
  인터프리터는 아무도 바꾸지 않을 JTS에서 계속 기다렸고, STALL은 순환 종료 job 다음 슬롯에서 `JTS wait`를 표시했습니다.
- **수정:** `nc_interp_main`이 SPURS 커널 DMA처럼 128바이트 행 단위로 목록을 읽습니다.
  행 경계 변경, JTS 교체, GUARD 이후에 다시 읽습니다. `DS_NC_LINE=0`은 이전 동작(A/B)으로 되돌립니다.
  STALL은 마지막으로 디코딩된 명령 96개도 출력합니다.
- **Windows 네이티브 재현:** 실행 3회 모두 정지(순환 166, 402, 672).
  수정 후 90초간 STALL 없이 4469회 순환했습니다.
  `packaging/windows/test_run.ps1`은 런처 없이 같은 환경으로 패키지를 실행합니다.

### 수정됨 (2026-12-03, 실제 플레이로 추가 확인 필요): Windows 오디오 "찌그러짐"

- **원인:** clipping이 아니라 5ms 구간의 빈 데이터였습니다.
  WASAPI의 QPC 기반 속도 조절(`cellAudio.c`)에서 장치 큐가 4블록 아래로 내려가면,
  일부 음향 카드의 시계가 QPC보다 약간 빨라 재동기화가 발생하고,
  두 믹스가 8µs 간격으로 혼합되며 두 번째 블록이 빈 상태로 제출되었습니다.
  분당 약 150개가 발생했습니다.
- **수정:** 큐가 낮을 때 블록당 시계를 1/4블록 앞당기고,
  두 믹스 사이 간격을 항상 1/2블록 이상으로 유지합니다.
  `PS3_AUDIO_PACE=burst`는 이전 동작(A/B)으로 되돌립니다.
- **측정:** 수정 전 60초에 무음 블록 151개, 수정 후 85초에 1개.
  `AUDIO_GAPLOG=1`은 빈 블록과 이전 믹스 사이 간격을 기록합니다.

### 수정됨 (2026-12-03, 실제 플레이로 추가 확인 필요): 전투 시작 시 Windows 크래시

- **원인:** UCRT의 `FILE*` 버퍼 버그입니다.
  특정 `fseek`+`fread` 순서(예: 0x4000부터 0x22000까지 읽은 뒤 0x21800으로 돌아가 0x800 읽기)에서
  `fread`가 잘못된 오프셋의 바이트를 반환하는 반면 `ftell`은 올바른 위치를 가리킵니다.
  glibc에는 이 문제가 없습니다.
  `battlestart.par` 섹터 중간에 있는 작은 SLLZ 항목(≤0x800)은 섹터 캐시 경로(`E6562C`)를 통해 읽힙니다.
  0x800 섹터를 `01618948` 버퍼에 읽은 뒤 `buf + (offset - sector)`에서 압축 해제합니다.
  섹터가 잘못되면 `E5801C`가 SLLZ magic을 찾지 못하고 오류가 무시되며,
  GMT가 기록되지 않은 채 이미 로드된 것으로 표시되어 메모리가 재사용되고 잘못된 크기와 NULL alloc이 발생했습니다.
- **오프라인 검증:** `/MT` CRT를 사용하는 C 프로그램이 fd 16의 로그에서 120개 읽기를 재현했으며,
  게임에서 실패한 것과 정확히 일치하는 8개 읽기 오류가 발생했습니다.
  `setvbuf(_IONBF)`를 사용하면 오류가 0개였습니다.
- **수정:** `fs_host_unbuffer`(`ppu_fs.cpp`)가 Windows의 `cellFsOpen`/`SdataOpen`으로 만든 `FILE*`를 무버퍼로 설정합니다.
  `DS_FS_CRTBUF=1`은 이전 동작(A/B)으로 되돌립니다.
- 조사 중 발견된 `cloth_mesh`의 use-after-free는 원인이 아니라 결과였습니다.
- **실제 플레이 확인:** 전투 진행 성공.
- 패키지 진단 항목 제거(2026-12-03):
  - lift와 재컴파일 모듈에서 `patch_allocmap.py --revert` 실행
  - `defaults.env`를 원래 41줄로 복원
  - 백업: `KenzanGame_60.dll.bak-diag`, `defaults.env.bak-diag`
  - 엔진 진단 코드(`ppu_loader.cpp`의 `[ldr]`, `[sllz]`, `DS_LZTEST`, heapwatch 등)는 남아 있지만
    해당 환경 변수가 켜진 경우에만 실행됩니다.
- 이후 Linux에서는 발생하지 않는 FPS 저하가 관찰되었습니다. 진단 오버헤드도 있었지만 주요 원인은 아래와 다릅니다.

### 수정됨 (2026-12-03, 실제 플레이로 추가 확인 필요): Windows 셰이더 끊김

- **세션 로그 측정:** 워커가 새 파이프라인 9000개를 75초 동안 컴파일했습니다.
  이미지가 93번 멈췄고("missing pass"로 인해 frame not shown), 최악의 지연은 453ms였습니다.
  시드에서 사전 컴파일된 17631개 파이프라인 중 1106개만 사용되었습니다.
- **원인:** 캐시의 `.spv` 키에 glslang fingerprint가 포함됩니다.
  - Linux(AppImage/nix)는 내장 SPIRV-Tools를 포함한 **glslang 16.2.0**을 사용합니다
    (`ENABLE_OPT`, HLSL legalize pass; 엔진은 `disableOptimizer = false`를 요청).
  - Windows는 `ENABLE_OPT=OFF`인 15.4.0을 사용했습니다.
  - 따라서 Linux에서 만든 시드가 Windows에서 일치하지 않았습니다.
- **수정:**
  - `work\win\glslang16-install`에 SPIRV-Tools `fbe4f3ad…`와 SPIRV-Headers `04f10f65…`
    (`known_good.json`의 commit)를 포함한 glslang 16.2.0을 설치합니다.
    `build_windows.ps1`이 이 작업을 수행합니다.
  - 새 fingerprint: `f94f0e00efe37055`(이전 `1cbf1b1afab6b051`). 시드 일치 오류는 부팅에서 0개였습니다.
- 시드의 약 2만 개 파이프라인을 창 없이 오프라인으로 9분간 한 번 컴파일하여 드라이버 캐시
  (`%LOCALAPPDATA%\ps3recomp\shader_cache\...\pipelines.bin`)에 저장했습니다.
  이후 사전 컴파일 시간은 1.7초였습니다.
- **새 PC에서는** 첫 부팅 시 몇 분간 백그라운드 컴파일이 발생할 수 있습니다.
- 패키지: 새 `KenzanRecomp.exe`; 이전 glslang 15 버전은 `KenzanRecomp.exe.bak-g15`에 보관됩니다.
- 2026-12-04에는 `pipelines.bin`이 glslang 15와 새 파이프라인으로 인해 467MB까지 커졌고,
  백그라운드 재기록 비용도 커졌습니다. 이를 삭제하고 창 없이 오프라인으로 다시 생성했습니다(560초).
  - 크기는 235MB
  - 20339개 레시피 중 20337개 prewarm을 0.9초에 완료
  - 2개 draw가 기다렸으며 총 1ms
  - `pipelines.rcp`는 유지
- **런처 셰이더 단계(2026-12-03):**
  - 엔진: `PS3RECOMP_VK_PREWARM_ONLY=1`(`vk_pipe_async.inc`)로 창 없이 모든 코어를 2개 제외하고 prewarm한 뒤
    `pipelines.bin`/`.rcp`를 저장하고 종료합니다.
  - `PS3RECOMP_VK_PREWARM_PROGRESS=<file>`은 250ms마다 `완료 전체 상태`를 기록합니다
    (0=컴파일 중, 1=완료, 2=중지). `<file>.stop`이 있으면 이미 완료된 항목을 유지한 채 중지합니다.
  - 런처: `launcher/src/shaders.rs`. 설치와 검증 후 단계가 자동 실행되며 Install 탭에 Skip 가능한 "Shaders" 카드가 있습니다.
    실행 중에는 PLAY가 차단됩니다. 로그는 `logs/shader_step_{out,err}.txt`에 저장됩니다.
  - i5-12400F + AMD 환경 측정: 20473개 파이프라인을 8개 스레드로 142초에 컴파일했습니다(이전 3개 스레드에서는 9분).
  - **AMD 드라이버는 실행 파일별로 별도 캐시를 보관합니다.**
    실행 파일이 새로 생기거나 이름만 바뀌어도 `pipelines.bin`이 준비되어 있어도 모든 항목을 다시 컴파일하고
    `pipelines.bin`을 키울 수 있습니다. 엔진 교체 후 셰이더 단계는 다시 실행해야 합니다.
  - 백업: `KenzanRecomp.exe.bak-preshader`, `Dead Souls Launcher.exe.bak-preshader`.
- **재설치 후 이전 복사본(2026-12-04):** 재설치 시 이전 게임은 `game.old-<hash>`에 보관됩니다(약 20GB).
  `launcher/src/oldcopy.rs`와 `old_copies_card`(Home 및 Install)는 새 복사본 검증이 통과되고
  다른 단계가 실행 중이 아닐 때 확인 후 삭제를 제공합니다.
  백업: `Dead Souls Launcher.exe.bak-oldcopy`.

### 테스트 중 (2026-12-04): Windows에서 메인 스레드가 SPU job을 기다림

- **실제 플레이 측정(혼잡한 NPC 맵, 전투):** 메인 스레드는 60 FPS에서도 약 88% CPU를 사용합니다.
  `[jobwait]`는 job(`dsja`)당 평균 대기 시간이 초당 50–56ms이며 혼잡한 구간에서는 340–362ms/s까지 나타납니다.
  5초마다 측정한 최장 대기 시간은 대부분 1.2–1.4ms 사이였습니다.
- **PGO(씬 1, `D:\DeadSouls\pgo`):** 메인 스레드(89.5% → 88.4%)와 타이틀 화면에는 유의미한 변화가 없었습니다.
- **원인:** chain 인터프리터의 JTS 대기(`nc_interp_main`의 `usleep(20)`)가 idle sleep
  (`ps3w_idle_sleep_ns`, 2ms 중단 후 0.5–1.5ms sleep)로 이어졌습니다.
  PPU가 JTS를 교체하고 job 완료를 기다리는 동안 인터프리터가 깨어나기 전까지 busy spin합니다.
- **수정(`spu_jobrec.c`의 `nc_jts_nap`, Windows):**
  PPU 스레드가 job을 기다리기 시작하면 긴 idle sleep도 종료됩니다.
  `ds_yield`/`ds_sleep_us`(`spu_njobs.c`)는 스레드 역할이 `ps3_host_place_role`(`host_place.c`)의
  MAIN 또는 PPU인 경우 `ds_nc_kick`을 호출합니다.
  `DS_NC_KICK=0`은 이전 동작(A/B)으로 되돌립니다.
- **타이틀 화면 창 없는 측정(동일 exe, A/B 2회):**
  - job 대기: 초당 16.4–16.8ms에서 3.8–3.9ms로 감소
  - 최장 대기: 1.0–1.1ms에서 0.11–0.12ms로 감소
  - 비용: 코어 사용량 +0.13–0.15
- 실제 플레이 측정은 아직 필요합니다.
- **job 네이티브 대기(2026-12-04, 패키지):**
  - `tools/ds_jobwait_native.py <lift>/recompiled60`는 기존 busy spin 대기를
    `ds_spin_wait_ext_ea(n, busy_ea)`로 교체합니다(개인 lift에 26개 적용).
    Windows에서는 `ds_job_wait`(`spu_jobrec.c`, 네이티브 chain의 모든 job이 증가시키는 generation의
    `WaitOnAddress`)에서 대기하며, 대기자가 있을 때만 알림이 발생합니다.
    `DS_JOBWAIT_NATIVE=0`은 busy spin으로 되돌립니다. 모듈은 `D:\DeadSouls\build\m60jw`입니다.
  - 창 없는 타이틀 화면 A/B: 기존 코어 2.36개와 대기 17ms/s; kick만 적용 시 2.47개와 3.8ms/s;
    네이티브 대기 시 2.46개와 3.2ms/s. 어떤 대기도 2ms 제한을 넘지 않았습니다.
    실질적인 이득은 혼잡한 맵(대기 50–360ms/s)에서 확인해야 합니다.
- **스레드별 샘플러(2026-12-04):**
  `PS3_SAMPLE=5 PS3_SAMPLE_THREADS=1 [PS3_SAMPLE_FROM=<s>]`(`ppu_loader.cpp`)
  스레드별로 정확한 CPU 사용량(`GetThreadTimes`, 커널 시간), 실행 위치(자체 코드 샘플),
  대기 위치(Windows 호출과 스택의 호출자)를 확인합니다.
  EXE 주소를 확인하려면 `/DEBUG`로 복사본을 빌드(`D:\DeadSouls\build\linksym.cmd`에서
  `KenzanRecomp_sym.exe/.pdb` 생성)한 뒤 `llvm-symbolizer`를 실행합니다.
  PDB에는 공개 심볼만 있으므로 static 함수는 이전 공개 심볼 이름으로 표시될 수 있습니다.
  - **발견:** Windows에는 libavcodec가 없으므로 `cri_video_native.c`가 실행되지 않고
    CRI 비디오가 SPU 에뮬레이션(`spu_0009`, 두 SPU)에서 디코딩되며,
    YUV→RGBA 변환기(`spu_0008`)는 양쪽에서 에뮬레이션됩니다.
    타이틀 화면에서 4개 SPU 스레드가 이 작업에 약 1.3코어를 사용합니다.
  - 기타: chain 인터프리터는 약 0.21코어를 사용하며 대부분 `SwitchToThread`와 sleep에서 소비합니다
    (커널 12%). gcm 스레드는 약 0.16코어를 `cellGcm_fifo_kick_wait` busy spin에 사용합니다.
- **Flip sleep과 interpreter spin 제거(2026-12-04, 패키지):**
  - 샘플러 항목 4의 원인은 60 FPS 제한기(`PS3_FLIP_LIMIT=1`, `gcm_flip_request`, `cellGcmSys.c`)가
    `ppu_gcm_pump()` + `Sleep(0)` 루프에서 다음 vblank를 기다리는 것이었습니다.
    Windows의 `Sleep(0)`은 즉시 반환하므로 부드러운 장면에서도 메인 스레드가 한 프레임 전체를 spin했습니다.
    Linux는 250µs `nanosleep`을 사용했습니다.
    이제 고해상도 타이머로 250µs sleep합니다. `PS3_FLIP_WAIT_SPIN=1`은 이전 동작으로 되돌립니다.
  - `DS_NC_SPIN_US`(`nc_jts_nap`): sleep 전 JTS spin 시간입니다.
    기존 2000µs에서 현재 기본값 0으로 변경했으며 kick이 sleep을 깨울 수 있습니다.
  - 창 없는 타이틀 화면 측정(네이티브 대기 활성):
    - 기존: 코어 2.49개, 메인 스레드 62%
    - flip만 수정: 코어 1.90개, 메인 스레드 8%
    - flip + spin 0: 코어 1.73개
    - 모두 60 FPS; job 대기는 3.4–4.2ms/s
- **패키지(2026-12-04):** kick, 네이티브 대기, flip sleep, spin 0이 적용된 `KenzanRecomp.exe`
  (백업 `.bak-preflip`). 26개 네이티브 대기를 포함한 PGO 없는 `KenzanGame_60.dll`
  (`m60jw`; PGO 씬 1은 `.bak-pgo1`, 씬 1+2는 `D:\DeadSouls\build\m60use2`).
  셰이더 단계는 재컴파일 없이 7초에 완료했습니다.
  창 없는 타이틀 화면에서 코어 1.75개, 메인 스레드 8%, 60 FPS입니다. 실제 플레이 확인은 필요합니다.
- **창 없는 테스트:** `PS3RECOMP_VK_SHADER_CACHE=<임시 폴더>`와 `PS3RECOMP_VK_PIPE_PREWARM=0`을 사용합니다.
  새 실행 파일이나 이름만 바뀐 실행 파일은 AMD 드라이버가 모든 항목을 다시 컴파일하고
  플레이어의 `pipelines.bin`을 키울 수 있습니다.
- Linux가 정확히 해당 SPIRV-Tools commit을 사용했는지는 아직 확인하지 않았습니다.
  시드가 일치했으므로 테스트된 셰이더는 최소한 일치합니다.

### 테스트 중 (2026-12-03): Windows의 높은 CPU 사용률(팬이 멈추지 않음)

- **실제 플레이 측정:** 3.4코어를 사용했고 3개 스레드가 100%에 달했습니다.
  하나는 SPU(`spu_exec_thread_proc`), 하나는 메인 스레드, 나머지 하나는 pthread였습니다.
- **추정 원인:** Windows의 1ms 미만 대기(`ds_sleep_us`, `usleep`, `win32_posix_min.c`의 `nanosleep`)가
  QPC와 `SwitchToThread` 기반 spin으로 구현됩니다.
  20µs sleep으로 작업을 기다리는 스레드는 코어 하나를 점유할 수 있습니다.
  Linux에서는 `nanosleep`이 실제로 잠듭니다.
  예를 들어 `gs-task-native`는 5초 중 약 4.7초를 대기하며,
  chain 인터프리터는 JTS에서 대기합니다.
- **변경:** `ps3w_idle_sleep_ns`.
  sleep 사이에 50µs 미만의 작업만 있고 그 상태가 2ms 이상 지속되면,
  스레드는 고해상도 waitable timer로 잠듭니다.
  - `DS_IDLE_SLEEP=0`은 spin으로 되돌립니다.
  - `DS_IDLE_AFTER_US`로 임계값을 조정합니다.
  - **타이틀 화면 30초 A/B 측정:** 코어 사용량이 3.95에서 2.31로 감소했고,
    가장 바쁜 스레드는 100%에서 57%로 감소했습니다.
    60 FPS와 완벽한 오디오를 유지했습니다. 패키지에 포함되었지만 실제 게임에서는 아직 측정하지 않았습니다.
- **전투 크래시 원인(2026-12-03): 메모리 부족이 아니었습니다.**
  - 요청 크기는 `func_00E6A908`이 `object+0x34 + index×64`를 읽어 결정합니다.
    실패 시 객체(`61A59800`)는 재배치되지 않은 상태였고 `+0x34 = 0x0002E3FC`는 파일 오프셋이었으며,
    다른 필드도 원시 오프셋이었습니다.
    이 때문에 쓰레기 크기(`0x96FA0180`)와 NULL alloc이 발생했습니다.
  - 바로 전까지 두 번 열린 `battlestart.par`의 리소스 로드/재배치와 사용 사이의 경쟁이 추정 원인입니다.
  - `DS_FS_READ_BUF=1`(`ppu_fs.cpp`)은 대상 버퍼, 스레드, LR과 함께 모든 읽기를 기록합니다.
  - 실패 시 heapwatch는 30ms와 300ms 후에 객체를 다시 검사합니다.
  - 둘 다 패키지의 `defaults.env`에서 활성화했습니다.
- **추가 크래시 2건(DS_FS_READ_BUF):**
  - 잘못된 객체(`61A59800`, `61A3E080`)는 부팅 시 `common.par`이 읽히는 임시 영역
    `619E2000..`에 있었으며, 이후 재사용됩니다.
  - 내용은 매번 변하며 파일과 일치하지 않았습니다.
  - 크래시는 마지막 `battlestart.par` 읽기 직후 발생했습니다.
    tid 10은 `40276B00`에 조각을, `01618948`에 0x800 헤더를 읽었고 tid 1이 데이터를 사용했습니다.
  - 조금 전에 네이티브 runner가 shadow 검증 없이 신뢰한 job `01241400`을 포함하는
    sub-chain `0150EAA0`을 실행했습니다.
  - **`DS_NATIVE_CHAIN=0` A/B에서도 동일 크래시가 발생했습니다.** 같은 객체 `61A3E080`,
    같은 크기 `0x7E85280`, 같은 세이브에서 같은 메모리 상태가 재현되었습니다.
    즉 runner는 원인이 아니며 경쟁도 아닌 결정적 문제였습니다.
  - 객체는 float와 이웃 포인터를 가진 다른 형식의 노드였습니다.
  - `func_0034CD0C`는 `entity+0x11C`의 포인터를 읽고(`+8 == 1`) `func_00E8BD98(ptr, 0)`을 호출합니다.
    그 전에 `[0150BCA0+4/+8]`를 저장하고 수정합니다.
  - 실패 시 heapwatch는 포인터가 저장된 위치를 RAM에서 검색하여 모두 `entity+0x11C`로 출력합니다.
  - **세 번째 크래시 스캔(`61AA3180`):** 포인터는 `battlestart.par`의 로드 요청에 있었습니다.
    - PAR은 `619E2000`의 0x3000 TOC와 `40276B00`의 압축 조각을 읽고,
      원본 조각은 대상에 직접 기록합니다.
      모든 데이터는 `619E5000..61B9A000`으로 압축 해제되며 boot의 `common.par`과 겹치는 영역입니다.
    - 잘못된 객체는 압축 해제 영역 안에 있었고 motion 헤더가 아니었습니다.
    - 압축 해제 조각의 크기나 내용이 잘못되어 나머지를 어긋나게 했을 가능성이 있습니다.
  - hdd0와 디스크의 사본은 해시가 일치합니다. 네이티브 `zz_nj_dsj*`는 `long`을 사용하지 않습니다.
  - **다음 A/B:** 패키지의 `defaults.env`에 `DS_NATIVE_JOBS=0`을 설정합니다
    (백업 `defaults.env.bak-nativejobs`).
  - **네 번째 크래시(`61AA3180`, 요청 `619E9000`, `+8 == 1`, 원본 크기 0x1000):**
    크래시는 `battlestart.par`이 읽히는 동안 발생했습니다.
    마지막 읽기는 `0x16A800` 중 `0x15F000`에서 이루어졌습니다.
    TOC상 남은 유일한 0x1000 원본 파일은 번호 134의 `p_WHA_aim_stand.gmt`(`0x168000`)이며,
    `61AA3180`을 대상으로 하는 읽기는 없었습니다.
    즉 요청이 데이터 도착 전에 완료 처리되었습니다.
    해당 내용은 `battlestart`, `common`, `all.par`의 압축 해제 결과에 존재하지 않았고
    오프라인에서 확인한 136개 SLLZ 파일 크기도 일치했습니다.
    Linux에서는 3시간 실행 중 이 문제가 없었으며 Windows 전용 동기화/순서 문제로 의심됩니다.
  - **`DS_NATIVE_JOBS=0`에서도 동일하게 크래시가 발생했습니다**
    (`61A1C580`, 요청 `619D0600`, 다시 `battlestart.par`이 `0x15F000`에 도달한 상태).
    이 A/B는 네이티브 job을 실제로 끄지 않았습니다.
    `DS_NATIVE_CHAIN=1`이면 `spu_njobs.c`의 `nj_run`이 dsj* 네이티브 job을 자체 실행하고,
    `DS_NATIVE_JOBS`는 에뮬레이션 chain의 "live" 모드만 제어하기 때문입니다.
    이전 `DS_NATIVE_CHAIN=0` A/B에서는 live가 켜져 있었습니다.
    아직 모든 SPU 에뮬레이션 상태의 테스트는 없었으며 다음은
    `DS_NATIVE_CHAIN=0` + `DS_NATIVE_JOBS=0`입니다
    (백업 `defaults.env.bak-allnative`).
  - **전체 에뮬레이션(`DS_NATIVE_CHAIN=0` + `DS_NATIVE_JOBS=0`)에서도 동일 크래시 발생:**
    객체 `61A3E080`, 크기 `0x7E85280`, 이전 크래시와 동일했습니다.
    네이티브 job은 사용되지 않았고 두 변수가 모두 1로 복원되었습니다.
    - 이 실행에서 첫 전투의 `battlestart.par`은 전체가 fd 16을 통해 `0x169000`까지 로드되었고,
      두 번째 전투에서 같은 주소에 다시 로드되었습니다.
      크래시는 항상 `0x15F000` 읽기 직후 같은 시점에 발생했습니다.
      따라서 시간 경쟁이 아닌 결정적 문제입니다.
    - 요청 대상 `61A3E080`에는 다른 형식의 살아 있는 객체(float와 이웃 포인터 `61A3xxxx`)가 있었습니다.
      같은 메모리를 두 용도로 사용한 것으로 의심됩니다.
    - 스캔은 포인터를 포함하는 전체 구조체(hex 및 텍스트)를 출력하여 요청 파일명을 확인했습니다.
  - **요청은 `battlestart/e_zom_generate_dead_atk_04_st.gmt`입니다**
    (TOC 번호 49: SLLZ, 압축 해제 크기 0x1000, 압축 크기 0x465, 위치 0x92973).
    0x92800에서 읽은 0x800 헤더 블록에 완전히 들어가므로 `01618948` 버퍼에서 직접 압축 해제됩니다.
    대상 `61AA3180`은 두 실행에서 같은 위치였지만 매번 내용이 달랐고 GMT가 아니었습니다.
    - SLLZ 압축 해제는 양쪽 시스템에서 동일한 lifted PPU 함수(`func_00E584E0`, 바이트 루프)입니다.
    - **`DS_HWWATCH=<ea>,...`**(`ppu_loader.cpp`): 모든 스레드의 최대 4개 CPU 디버그 레지스터 단어를 감시합니다.
      모든 기록은 기록 함수(lifted, 엔진 또는 CRT), 스레드, 호스트 스택과 함께 로그되며,
      heapwatch 실패 시 최근 32개 기록을 출력합니다. 부팅 테스트를 통과했고
      이미 확인된 4개 대상 주소가 `defaults.env`에 있습니다.
  - **hwwatch 결과:** 이번 요청은 `e_zom_arrange_manekin_m.gmt`였습니다.
    대상 `61A3E080`은 두 전투 사이 탐험 구간부터 사용 중인 객체였습니다.
    - tid 1이 게임 malloc(`func_00010768`)로 할당했고 LR은 `000227FC`,
      호출자는 `00022510`/`0002D378`, `0004CA90`이 zero-fill했습니다.
    - tid 4가 매 프레임 `func_00FCD66C`와 `00030748`로 float를 기록했습니다.
    - 두 번째 전투에서 motion loader가 같은 주소에 파일을 로드했습니다.
      즉 한 메모리에 두 소유자가 있었습니다.
    - 첫 전투에서는 해당 주소가 `battle.par`/`a130.par` 데이터였고
      압축 해제는 `func_00E5801C`가 수행했습니다.
  - **게임 heap:** malloc `0x10768`, free `0x107DC`, push `0x10614`, pop `0x1069C`;
    관리자 `0x0151A230`의 lwmutex 아래에 있습니다.
    스레드별 heap stack이 있으며 `+0x1018`은 main ID, `+0x1020`은 슬롯 수,
    `+0x1028+8i`는 ID, 스택은 `+0x10A8 + i*0x1004`에 있습니다.
    테이블에 없는 스레드는 main 스택을 사용합니다.
    - **`DS_HEAPSTACK=1`**(`ps3_hle_call`의 `sys_lwmutex_unlock` hook, `ppu_sysprx.cpp`):
      `DS_HEAPSTACK_LO..HI` 범위의 모든 malloc/free를 스레드, 슬롯, 깊이, heap, 호출자와 함께 기록하고,
      스레드가 main 스택으로 전환될 때 한 번 경고합니다.
      패키지에서는 `61A10000..61AB0000` 범위가 설정됩니다.
    - 결과: 모든 할당은 tid 1의 heap 5(`0151A6E0`)에서 발생했으며
      어떤 스레드도 main 스택으로 전환되지 않았습니다.
  - **`DS_HEAPMAP=1`**(`ppu_loader.cpp`): 20ms마다 14개 heap의 base/end와 5개 하위 범위를 읽고
    변화 시 출력하며 heap 간 `OVERLAP`을 표시합니다.
    부팅 시 겹침은 없었고 heap 5는 `61731D00..63031D00`(25MB)이며 네 대상 주소를 포함합니다.
    하위 heap은 중첩됩니다(heap 7의 sub1은 heap 7의 블록 안에 있음).
  - **`DS_ALLOCMAP=1`**: 게임의 두 allocator에서 살아 있는 모든 블록을 추적합니다.
    - `tools/patch_allocmap.py <lift>/recompiled60`는 개인 lift의 내부 함수를 감싸는 wrapper를 삽입합니다.
      - heap alloc/free: `71AA4`/`7216C`, `71BEC`
      - mspace memalign/malloc/free: `FC32DC`, `FC1494`, `FC0670`
      - 각 wrapper는 `ps3_hle_call(0xD5A1A11C)`로 엔진에 알립니다. `--revert`로 제거합니다.
    - 경고: `OVERLAP`(새 블록이 기존 블록과 겹침), `OUTSIDE`(블록이 heap 밖),
      `UNKNOWN FREE`.
    - heapwatch 실패 시 `ds_allocmap_dump`는 대상의 현재 소유자와 이력을 출력합니다.
    - `DS_ALLOCMAP_WATCH`는 지정 주소와 관련된 모든 live 이벤트를 기록합니다.
    - 부팅 + 타이틀: 경고 0개, 60 FPS. 패키지의 새 DLL/EXE와 `*.bak-allocmap`,
      `DS_HEAPSTACK=0` 상태로 측정했습니다.
  - **allocmap 결과: use-after-free가 확인되었습니다.** allocator 자체 경고는 없었으며 heap은 정상입니다.
    - 탐험 중 tid 1이 0x10FF0 크기의 grade 객체를 할당했습니다
      (`malloc 0x10768`, LR `000227FC`).
    - 이는 소유자의 `+0x190` 멤버에 있었고,
      탐험 중 소유자의 destructor(`func_00FCEAD8`, free `0x1084C`)가 이를 해제했습니다.
    - `mt_task_thread`(tid 4)는 매 프레임 grade를 계속 업데이트했습니다.
      호출 체인은 `3F518 → 246D0 → 302B0 → 2D6A0 → 22BA4 → FCD66C`입니다.
    - 두 번째 전투에서 heap은 합법적으로 해제된 메모리를 0x1000 GMT에 재할당했습니다.
      tid 4가 헤더에 float를 쓰면서 크기가 깨지고 alloc이 NULL을 반환했습니다.
    - **tid 4가 객체를 놓지 않은 이유는 아직 알 수 없습니다.**
      Windows가 연결 해제 동기화를 깨뜨렸거나, Linux에도 동일한 UAF가 존재하지만 우연히 주소가 충돌하지 않은 것일 수 있습니다.
    - `STALE` 검사(kind 7, 호출 체인 5개 함수의 본문 이전)는 r3/r4/r5가 해제된 메모리를 가리키는지 확인하고
      각 레벨의 r3를 출력합니다. 메모리가 이미 재사용되어 감지되지 않았습니다.
    - `DANGLING`은 해제 시 tid 4가 보유한 엔티티를 검사하고 1초 후 다시 확인했습니다.
      소유자는 다음과 같았습니다.
      - **`cloth_mesh`**였습니다(`cloth_mesh.h` 문자열은 vtable base `011D5480` 옆에 있었습니다).
      - destructor `31310`(delete) 및 `31188`(base)은 task manager 목록에서 mesh를 제거합니다
        (`func_00C70A64`는 `M+0xFC` 벡터와 `M+0x100` count를 사용하며
        `M = [[0x014EC864]+0x234]`).
        이후 자식(grade 소유자 `FCEAD8`)을 삭제하고 mesh 자체를 해제합니다.
      - `mt_task_thread`(`func_00C70D90`)은 `M+0x904`와 `M+0xFC`를 순회하며
        각 항목에 `3F518(mesh)`를 호출합니다.
        mesh가 이미 해제되었어도 tid 4가 계속 호출하고 있으며,
        제거 처리가 tid 4가 순회하는 목록에서 빠지지 않았습니다.
    - `[cloth]` probe(kind 8, 9)는 `31188`, `31310`, `C70D90` 진입/종료 시 G, M,
      mesh가 M 및 tid 4가 순회하는 각 관리자 목록에서 차지하는 위치를 출력합니다.
      부팅 시 tid 4는 `61835300`을 순회하며 그 벡터 `+0xFC`는 객체 자체 `+0x104` 안에 있습니다.
- 같은 실행에서 두 번째 전투는 크래시 없이 통과했습니다.
  allocator `0150BCA0`는 실패하지 않았고 종료 시 21MB(9280 alloc, 3400 free)가 살아 있었습니다.
  크래시는 시점과 메모리 상태에 의존하므로 heapwatch 관찰을 계속합니다.

### 테스트 중 (2026-12-03): 첫 번째 전투 시작 시 크래시

- **Linux와 Windows에서 결정적:**
  - `battlestart.par` 로드 중 네이티브 runner가 런타임에 구성되는 bss의 sub-chain `0150EAA0` 내부
    `4029D090`의 CALL에 도달합니다.
  - sub-chain의 job 형식이 검증되지 않았으므로 runner는 순환 중간에 에뮬레이션 chain으로 되돌아갑니다.
  - 이어서 쓰기 및 NULL 호출이 발생하고 게임이 종료됩니다.
  - JOB과 JOBLIST의 되돌아감은 복구되지만 이 CALL은 복구되지 않습니다.
- **진단:** 거부된 sub-chain의 명령과 각 job 형식을 로그에 출력합니다.
- **테스트:** `DS_NC_SUB_TRUST=1`은 sub-chain을 그대로 네이티브로 실행합니다.
  - 적용 후 첫 전투 통과.
  - sub-chain 형식(`01241400:8:A:0:8001000:8`, `01241400:10:A:0:8001800:8`)은
    패키지의 `nchain_shapes.txt`에 추가되었고 해당 옵션은 `defaults.env`에서 제거했습니다.
- **실제 크래시는 별개였습니다:** 두 번째 전투 시작 시 되돌아감 없이 다시 발생했습니다.
  - NULL 쓰기는 `func_00E8BD98`에서 발생하며,
    게임 allocator(TOC-0x7640 객체, vtable 메서드 +0x10, alignment 0x80)가 NULL을 반환한 뒤
    코드가 포인터 검사 없이 사용했습니다.
  - 즉 게임 heap의 메모리 부족으로, 누수 또는 포트가 고갈시키는 pool이 의심됩니다.
  - 계측: `DS_HEAPWATCH=1`(`ppu_loader.cpp`, Windows 패키지의 `defaults.env`에 활성화)
    - 주소 맵 항목을 교체하여 해당 vtable의 alloc/free 메서드를 감싸며 간접 호출만 집계합니다.
    - 10초마다와 실패 시 allocator별 호출 수, 살아 있는 블록과 바이트,
      메모리를 가장 많이 보유한 호출 위치 12개를 기록합니다.
    - TOC-0x7640(`0135A278`)는 현재 allocator를 보관하는 `01508B90`을 가리킵니다.
      watch는 해당 포인터를 추적하고 새 allocator가 나타날 때 감쌉니다.
      원본 메서드는 `ctr`에서 찾습니다.
    - 부팅 시 현재 allocator는 `0150BCA0`(vtable `011D3E30`, alloc `00010ADC`, free `00010C4C`)입니다.
      크래시 alloc은 LR `00E8BE04`를 통해 이 allocator를 통과합니다.
    - 두 번째 전투까지의 실행 로그는 아직 필요합니다.

### 한 번 확인됨 (2026-12-04): 전투 후 새 세이브가 멈춤

- `USER01`은 기록되었지만 아이콘의 `sNN.png`를 열어야 하는 게임 파일 콜백이 반환되지 않았습니다.
  화면은 60 FPS로 멈췄고 종료 시 `save in flight: yes`가 표시되었습니다.
- 같은 세션의 이전 5회 저장과 다음 세션의 20회 저장은 모두 성공했습니다.
  멈춘 세이브(L14)에는 `PARAM.SFO`가 없어 게임 목록에 나타나지 않습니다.
- 재발 시 종료 전에 F2를 눌러 스레드 상태를 확인합니다.

### (기록) 버그: Windows 부팅 시 게임 정지(Linux/Wine에서는 발생하지 않음)

- **증상:** 초기 로드 화면이 멈추고 F2도 응답하지 않았습니다.
- **로그 결과(`work/logs/last_run_err.txt`):**
  - SPU job chain의 네이티브 runner(`engine/runtime/spu/spu_jobrec.c`,
    "NATIVE JOB-CHAIN RUNNER", `DS_NATIVE_CHAIN=1`)가 **221회 순환**에서 정지하고 job을 다시 실행하지 않았습니다.
  - `[nchain] 5 s: 221 guard passes, 0 jobs`가 이후 모든 구간에서 동일하게 나타났습니다.
  - 메인 스레드는 SPU job을 기다렸고 `[blackbox] main thread waiting … on an SPU job`,
    계속 `cellSpursJobGuardNotify`를 호출했습니다.
  - 첫 순환에서도 약 5초 멈췄다가 다시 돌아왔습니다.
- **제외된 원인:**
  - Windows condvar/mutex/sleep/우선순위(`engine/runtime/platform/ds_pthread_win.h`,
    `win32_posix_min.c`는 정상)
  - park watch(`PS3_SPU_PARK_WATCH=0`이 `defaults.env`에 추가)
  - 로그의 예외
  - 첫 알림에서 chain을 가져가는 동작.
    Windows에서는 첫 번째 알림에서 발생했고 Linux/Wine에서는 항상 두 번째 알림에서 발생했습니다.
    Wine에서 `DS_NATIVE_CHAIN_FIRST=1`로 강제해도 정지하지 않았으며,
    기본값은 여전히 두 번째 알림만 처리하도록 설정되었습니다.
- **새 진단(Windows 미확인):** 순환 요청이 있고 5초 동안 job이 실행되지 않은 경우 로그를 출력합니다.
  - `[nchain] STALL: interpreter at <pc> (cmd …), <phase> for N s`
    (phase: guard wait, JTS wait, SYNC wait, hand-back)
  - chain 프로그램의 처음 48개 명령
  이를 통해 인터프리터가 멈춘 정확한 명령을 확인할 수 있습니다.
- **필요 시 우회:** `DS_NATIVE_CHAIN=0`(에뮬레이션 chain, 느림).
  런처는 환경 위에 `defaults.env`를 덮어쓰므로 패키지의 `engine/defaults.env`를 직접 수정합니다.

### 완료했지만 미검증

- **셰이더 시드:**
  - `vk_sc_seed_import`와 `vk_pipe_async.inc`의 시드 레시피는 Kenzan 엔진에서 이식했습니다.
  - 두 패키징 스크립트는 `work/shader_seed`를 복사합니다.
  - 런처는 `PS3RECOMP_VK_SHADER_SEED=<modules>/shader_seed`를 전달합니다.
  - Linux 빌드는 성공했지만 실제 실행은 아직 검증되지 않았습니다.
  - `.spv` 키에는 glslang fingerprint가 포함됩니다.
    Windows의 glslang이 다르면 `.spv`는 일치하지 않지만 pipeline 레시피는 여전히 유효합니다.
  - 확인: `PS3RECOMP_VK_SHADER_CACHE_STATS=1`
    로그의 `shader cache: seed …` 및 `pipelines: seed recipes …`.

### 릴리스(안정화 후)

- **준비(2026-12-04):**
  - 플레이어 데이터 폴더는 Kenzan의 `kenzan-port`에서 `deadsouls-port`로 변경되었습니다.
    Linux에서는 한 번 `kenzan-port`(BLUS30826 포함)를 `migrate_data`로 이동하고,
    메뉴 설정(`vk_overlay.cpp`, `config.rs`, `run.sh`), mods(`ppu_fs_mods.h`),
    Linux 바로가기(`shortcut.rs`), SPIR-V 캐시를 새 폴더로 옮겼습니다.
    백업은 `*.bak-rename`입니다.
    Windows에서는 `settings.ini`를 `%APPDATA%\deadsouls-port`로 직접 복사했습니다.
  - 플레이어 화면의 "inFAMOUS 2 port" 문구를 변경했습니다(모듈 오류 상자, ini 헤더).
    F2의 "Project page"는 이 저장소를 가리킵니다.
  - 서드파티 라이선스는 `packaging/licenses/`에 있으며 세 스크립트가 `licenses/`로 복사합니다.
  - README: Windows 정지 경고 삭제, 새 폴더 설명 추가,
    패키지가 `EBOOT_60.elf`와 셰이더 시드를 포함한다는 안내 추가(소유자의 유지 및 안내 결정).
  - 런처 스크립트에 `--remap-path-prefix`를 적용하여
    `C:\Users\<name>`이 실행 파일에 포함되지 않게 했습니다.
  - **`build_windows.ps1`의 `package`는 `$Build\build-engine`과 `$Build\m60`을 사용합니다.
    이 PC의 정상 빌드는 `work\win\build-engine16`과 `D:\DeadSouls\build\m60jw`입니다.**
    릴리스 패키지는 `D:\DeadSouls\release\DeadSouls-Windows`에 직접 구성되었습니다
    (445MB, 게임/Saves/log/backup 제외).

- 저장소: `IvanBarbosaFilho/Yakuza-Dead-Souls-Recomp`, 현재 **비공개**.
  런처의 업데이트 검사기는 GitHub 공개 API를 사용하므로
  릴리스 시 저장소 또는 별도 release 저장소를 공개해야 합니다.
  태그는 `v0.1.0`입니다.
- Asset: `DeadSouls-x86_64.AppImage`와 `DeadSouls-Windows.zip`,
  이는 `launcher/src/update.rs`가 찾는 이름입니다.
- `README.md`는 아직 Kenzan용이므로 Dead Souls용으로 다시 작성해야 합니다.
- 패키지 세이브 위치:
  `<런처 폴더>\work\gamedata\dev_hdd0\home\00000001\savedata`.
