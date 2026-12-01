# machine-setup

새 머신 초기 세팅 (macOS / Ubuntu desktop / Ubuntu WSL / Windows 11).
`~/Projects/nix` (nix flake)를 대체하는 native 구성 — chezmoi + brew/apt/winget.

## 부트스트랩 (새 머신에서 1회)

```bash
# macOS
bash <(curl -fsSL https://raw.githubusercontent.com/mandoo180/machine-setup/main/bootstrap/macos.sh)

# Ubuntu (desktop / WSL 자동 감지)
bash <(curl -fsSL https://raw.githubusercontent.com/mandoo180/machine-setup/main/bootstrap/ubuntu.sh)
```

```powershell
# Windows 11 (PowerShell) — fresh 머신엔 git이 없으므로 내장 curl.exe로 스크립트만 받는다
Set-ExecutionPolicy -Scope Process Bypass -Force
curl.exe -fsSLo windows.ps1 https://raw.githubusercontent.com/mandoo180/machine-setup/main/bootstrap/windows.ps1; .\windows.ps1
# WSL까지: .\windows.ps1 -InstallWSL
```

최초 실행 시 git email을 묻는다 (개인 mandoo180@gmail.com / 회사 kyeongsoo@douzone.com).

## 일상 워크플로우

```bash
rebuild   # 저장소 pull + 적용 (패키지 목록 변경분 설치 포함)
update    # 패키지 업그레이드(brew/apt/winget) + rebuild
```

패키지 추가·삭제: `home/.chezmoidata/packages.yaml` 수정 → commit/push → 각 머신에서 `rebuild`.

## 구조

- `bootstrap/` — OS별 진입점 (최소 의존성 + chezmoi init --apply)
- `home/` — chezmoi source (dotfiles + `.chezmoiscripts`)
- `home/.chezmoidata/packages.yaml` — 패키지 목록 단일 소스
- `home/dot_config/zsh/path.zsh.tmpl` — PATH 단일 소스(`~/.zshenv`·`~/.zprofile`·`~/.zshrc` 가 읽는다. macOS 는 기본 venv·node@24 가 맨 앞)
- [`docs/troubleshooting.md`](docs/troubleshooting.md) — 운용 중 겪은 문제와 복구 절차
- [`docs/migrate-from-nix-darwin.md`](docs/migrate-from-nix-darwin.md) — 기존 nix-darwin Mac 옮기기
- 실행 순서: 10-packages(before) → dotfiles → 15-locale(ubuntu) → 20-fonts → 25-omz → 27-python-venv(macOS) → 30-os → 35-nvidia(desktop) → 40-services → 50-input-method(desktop)

## 수동 검증 체크리스트 (부트스트랩 후)

- [ ] `exec zsh` → oh-my-zsh lambda 프롬프트
- [ ] 터미널에서 Nerd Font 아이콘 렌더링 (`echo " "`)
- [ ] `git log`에서 delta 페이저 동작, `git config user.email` 확인
- [ ] `docker run hello-world` (WSL: `wsl --shutdown` 후 재진입 + `rebuild` 필요할 수 있음)
- [ ] 한글 입력: desktop = Super+Space(ibus) / WSL = Windows IME (Linux 입력기 미설치 — 별도 설정 없음)
- [ ] desktop(NVIDIA GPU): 재부팅 후 `nvidia-smi` — 35-nvidia가 `ubuntu-drivers` 권장 드라이버를 설치함
- [ ] desktop: `sudo tailscale up --ssh` (최초 1회), **원격 SSH 쓸 거면 `~/.ssh/authorized_keys` 먼저 배치** (패스워드 인증 꺼져 있음)
- [ ] Windows: 새 pwsh 7 창에서 Ctrl+r(PSFzf), `z <dir>`(zoxide)

## 주의사항

- **WSL은 apt로 GUI 프로그램을 설치하지 않는다** — 브라우저·에디터·터미널은 Windows 네이티브(winget) 앱을,
  한글 입력은 Windows IME를 쓴다. 따라서 WSL 컨텍스트에서는 firefox/fcitx5\*/wezterm/vscode를
  건너뛴다(링크는 `open`=`wslview`로 Windows에서 열림).
  **폰트는 예외로 WSL에도 설치한다** — WSLg로 GUI 앱을 직접 띄우면(소스 빌드 Emacs PGTK 등) 리눅스
  fontconfig만 조회하고 `/mnt/c`의 Windows 폰트는 검색 경로 밖이라 보이지 않는다
  ([상세](docs/troubleshooting.md#wsl-gui-앱이-windows에-설치된-폰트를-못-찾는다)).
  이미 설치된 기존 WSL 머신의 정리는 수동:
  `sudo apt-get purge -y firefox 'fcitx5*' wezterm code && sudo rm -f /etc/apt/sources.list.d/mozilla.list /etc/apt/preferences.d/mozilla`
- **setup이 설치하지 않는 앱** — Emacs(Ubuntu desktop·WSL 모두)와 Slack·Discord·Telegram·Spotify는
  필요할 때 각 머신에서 직접 설치한다. Emacs는 macOS만 예외로 `emacs-plus@31`을 brew로 설치한다.
  기존 Ubuntu/WSL 머신에 남은 emacs PPA 정리는 수동: `sudo add-apt-repository -r ppa:ubuntuhandbook1/emacs`
- WSL에서 GUI 앱을 띄웠는데 **작업표시줄 아이콘만 뜨고 창이 안 보이면** 앱 문제가 아니라 WSLg 그래픽
  리디렉션 고장이다 — `grep use_gfxredir /mnt/wslg/weston.log`가 `0`이면 `wsl --shutdown` 후 재진입
  ([상세](docs/troubleshooting.md#wsl-gui-앱-창이-안-뜬다-작업표시줄-아이콘만-보임))
- Nerd Fonts 버전 업그레이드: `packages.yaml`의 `nerd_version` 수정 후, 각 머신에서 `rm -rf ~/.local/share/fonts/<이름>` 후 `rebuild` (다운로드 마커가 디렉터리라서)
- deb 직배포 앱(obsidian)은 `update`로 업그레이드되지 않음 — 앱 내 업데이트 또는 재설치
- 부트스트랩은 깨끗한 OS 전제다(스펙 §2). 이미 nix-darwin 으로 쓰던 Mac 은 OS 재설치 없이
  [`docs/migrate-from-nix-darwin.md`](docs/migrate-from-nix-darwin.md) 순서로 옮긴다(nix 를 지우기 전에 전환·확인)
- 공개 저장소에 둘 수 없는 머신별 값(회사 주소, 업무용 별칭·PATH)은 저장소 밖 `~/.zshenv.local`(모든 zsh)·
  `~/.zshrc.local`(대화형)에 둔다 — 있을 때만 읽힌다
- **Herdr 원격 세션의 에디터(Ubuntu desktop)** — Mac 의 Herdr.app 으로 desktop 세션을 쓸 때, hc 터미널
  (`HC_TERMINAL_ID` 가 있을 때)에서는 `EDITOR`·`VISUAL` 이 `emacs-on-mac` 이다. Claude Code 의 ctrl+g 가
  Mac 의 Emacs 에 그 파일을 TRAMP(`/sshx:desktop:`)로 열고, `C-x #` 로 끝내면 돌아온다(시간 제한 없음).
  조건: desktop 의 hc 가 Mac 을 머신 `macbook` 으로 연결, Mac 의 `~/.ssh/config` 에 `Host desktop`, Mac 에
  Emacs 서버. 이름이 다르면 `~/.zshenv.local` 에 `EMACS_ON_MAC_MACHINE`·`EMACS_ON_MAC_HOST`. 이미 떠 있는
  셸·Claude 세션은 환경을 다시 읽어야(새 탭 또는 재시작) 적용된다

## 테스트

```bash
bash tests/lint.sh          # shellcheck (+--ps: PSScriptAnalyzer)
bash tests/smoke-ubuntu.sh  # Docker 컨테이너 e2e (desktop/WSL 양쪽 컨텍스트)
```
