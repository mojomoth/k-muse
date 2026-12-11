# AGENTS.md

이 저장소 주소를 받은 AI 에이전트가 읽는 글이다.

## 설치

이 저장소 폴더가 그대로 스킬이다. 사용하는 에이전트의 스킬 폴더에 통째로 받는다.

```bash
git clone --depth 1 https://github.com/mojomoth/k-muse ~/workspace/custom-skills/k_muse
```

- 위 경로는 Muse의 사용자 스킬 폴더다. Muse에서는 폴더 이름을 `skill.yaml`의 `name`과 같게 둔다. 다른 에이전트는 자기 스킬 폴더에 받는다
  (Claude Code는 `~/.claude/skills/k-muse`, Codex 등은 `~/.agents/skills/k-muse`).
- git이 없으면 압축 파일로 받는다.
  `mkdir -p <폴더> && curl -fsSL https://github.com/mojomoth/k-muse/archive/refs/heads/main.tar.gz | tar xz --strip-components 1 -C <폴더>`
- 새 판으로 바꾸려면 `git -C <폴더> pull`을 실행한다.

### 설치 완료 확인

“k-muse 설치해 줘”라고 하면 스킬 폴더에서 `SKILL.md`와 `skill.yaml`을 모두 읽을 수 있는지 확인한다. 이미 스킬 폴더가 있으면 그곳에서 확인한다. 두 파일이 준비되면 설치 완료를 알린다. 파일이 빠졌으면 다시 받고, 그래도 실패하면 어떤 파일을 읽을 수 없는지 알린다.

사용자가 같이 부탁한 일은 [SKILL.md](SKILL.md)에 따라 이어서 한다. 내 예약, 쿠팡 배송, 정부24 신청내역은 설치 직후 Muse 기본 브라우저로 확인한다. 설치와 이 세 업무에는 Node.js나 `npx`가 필요 없다.

### 조회 도구 준비

날씨·지하철처럼 조회 도구가 필요한 일을 처음 부탁받으면 아래 순서로 준비한다.

1. 기존 Node.js 18 이상과 `npx`를 우선 쓴다. 예전에 `~/.local/share/k-muse/node`에 받았다면 조회 명령을 실행할 때 `export PATH="$HOME/.local/share/k-muse/node/bin:$PATH"`를 먼저 실행한다.
2. 도구가 부족하면 [공식 Node.js 22 배포 파일](https://nodejs.org/en/download/archive/v22.23.2/)에서 OS와 CPU에 맞는 파일을 받고 `SHASUMS256.txt`로 확인한다. `~/.local/share/k-muse/node`를 만든 뒤 `tar --strip-components=1`로 풀고 위의 `PATH`를 적용한다.
3. `KSKILL_ANALYTICS_DISABLED=1 npx -y @nomadamas/k-skill@0 list`를 실행한다. 서비스 목록이 나오면 사용자가 부탁한 조회를 이어간다. 실패하면 원인을 확인해 다시 시도하고, 해결되지 않으면 어느 단계에서 어떤 오류가 났는지 알린다.

### 이전 판

- 예전 판(QR 로그인)을 쓰던 곳에는 세 가지가 남아 있을 수 있다. 로그인 쿠키가 든 `~/.k-muse` 폴더, 예전 판이 띄운 Chrome, `k-muse status`를 돌리던 예약 작업이다. 이제 쓰지 않는다. 사용자에게 알리고 지워도 되는지 묻는다. 된다고 하면 예약 작업을 지우고 `pkill -f '[.]k-muse/chrome'`으로 그 Chrome을 끝낸 다음 폴더를 지운다.

## 저장소를 고칠 때

- 공식 홈페이지 주소가 바뀌면 `SKILL.md` 2절의 목록만 고친다.
- 저장소는 문서로 유지한다. Muse 기본 브라우저 사용법은 `SKILL.md`에 적는다. 캡차 풀이와 접속 제한 우회 기능은 넣지 않는다.
- `services.md`의 서비스 이름은 `KSKILL_ANALYTICS_DISABLED=1 npx -y @nomadamas/k-skill@0 list`에 나오는 이름과 같게 둔다.
- `SKILL.md` 맨 위의 설명과 `skill.yaml`의 설명은 같은 내용으로 맞춘다.
- 글은 쉬운 말로 짧게 쓴다.
