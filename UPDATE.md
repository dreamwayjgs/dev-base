# 머신 업데이트 — 설정 변경을 이 머신에 반영

설정 repo가 바뀔 때마다 각 머신에서 역할 없는 세션에 맡긴다. harness는 무엇이든 된다 (Claude Code 필수 아님). 아직 dev-base 배치가 아닌 머신은 `MIGRATE.md`를 먼저 한다.

쓰는 법: 세션에 "`<dev-base>/UPDATE.md` 보고 진행해"라고 한다. 세션은 코드블록 안을 지시로, 밖을 실행 조건으로 읽는다.

```
이 머신의 설정 repo들을 최신으로 맞추고 스킬을 다시 설치해줘. 단계마다 결과를 짧게 보고하고, 막히면 멈추고 물어봐.
Windows면 pwsh 7 기준으로 바꿔 실행한다(Windows PowerShell 5는 지원하지 않는다). 아래 `~`는 `$HOME`이고 하위 경로는 Linux와 같다. 이 파일이 있는 폴더를 `<dev-base>`라고 쓴다.
Windows에서 도구(gh·glab·npm 등)가 없어 보이면 없다고 판단하기 전에 PATH를 다시 읽는다: `$env:PATH = [Environment]::GetEnvironmentVariable('PATH','Machine') + ';' + [Environment]::GetEnvironmentVariable('PATH','User')`. 세션 시작 후 설치한 도구는 셸 PATH에 안 보인다.
Windows에서 `git diff`가 내용 없이 `old mode 100755`/`new mode 100644`만 보이면 그 repo에 `git config core.fileMode false`를 설정하고 다시 확인한다 (Git for Windows clone은 기본 false, WSL 등 다른 git으로 만든 checkout에서 생긴다). repo 파일의 실행 비트는 바꾸지 않는다.

0. `~/.config/machine-context/exec.md`(실행 제약)와 `local.md`(머신 맥락)가 있으면 먼저 읽고 따른다.
1. pull: `<dev-base>` 자신과, 그 아래 있는 repos.txt의 각 repo에서 `git pull --ff-only`. 워킹트리가 더럽거나 ff가 안 되면 그 repo에서 멈추고 보고. 이 머신에 없는 repo는 건너뛴다 (필요하면 `bootstrap.sh <name>`).
   pull 전에 `<dev-base>`를 먼저 pull한 뒤, 각 repo의 `git config --get remote.origin.url`이 repos.txt URL과 같은 repo인지 확인한다. 비교는 `host/owner/repo`로 정규화해서 한다(`https://`·`git@host:`·끝의 `.git` 제거). ssh/https 차이만 있으면 그대로 둔다. 다른 repo면 `git remote set-url origin <repos.txt URL>` (https 머신은 repos.txt 주석의 `insteadOf`로. `git remote get-url`은 insteadOf가 적용된 값을 보여 주므로 비교에 쓰지 않는다). 옛 origin에만 있는 커밋이 있으면 멈추고 보고.
   `<dev-base>` pull로 이 파일(`UPDATE.md`)이 바뀌었으면 다시 읽고 새 내용대로 1단계부터 이어간다.
   `<dev-base>/claude-settings-example`이 있고 `agent-rules`가 없으면(2026-10-29 이름 변경) 그 repo에서 `git remote set-url origin git@github.com:dreamwayjgs/agent-rules.git`(https면 같은 host의 https) 후 폴더를 `agent-rules`로 옮기고 나서 pull한다. 옛 경로의 Claude Code 세션 slug 폴더는 MIGRATE.md 3단계 여파 처리와 같다.
   Windows에서 거의 모든 파일이 modified로 나오면 줄바꿈(`core.autocrlf`) 문제다. reset하지 말고 `git diff --stat`·`git config core.autocrlf` 결과를 보고.
2. caveman·ponytail (Claude Code가 있는 머신만, 스킬 설치 전). `claude`가 PATH에 없으면 이 단계와 6단계의 Claude 항목은 대상 아님(`N/A`)으로 적는다. 아래 `claude plugin ...` 명령이 이 버전에 없으면(`unknown command` 등) 다른 방법을 찾지 말고 `claude --version`과 함께 멈추고 보고한다: `agent-rules/agent-skills.txt`의 caveman·ponytail 줄마다, 플러그인을 올리기 전에 upstream 최신 semver 태그(`git ls-remote --tags --refs https://github.com/<repo>`)를 매니페스트 ref(`v<버전>`)와 비교한다.
   - 같으면 그대로 간다.
   - 같은 major의 더 새 태그면: 그 줄 ref와 머리 주석의 버전을 그 태그로 올리고, ponytail이면 `opencode-plugins/ponytail-v2/README.md`의 npm 버전도 같이 올려 agent-rules에 커밋한다. push는 내 승인 후.
   - major가 다르면 멈추고 보고한다. 매니페스트·플러그인 모두 올리지 않는다.
   플러그인이 아예 없으면(새 머신. `claude plugin list`로 확인) 설치할지 나에게 묻는다. 동의하면 `claude plugin marketplace add <매니페스트의 repo>` → `claude plugin install <이름>@<이름>`으로 설치하고 아래 update 대신 버전 확인부터 이어간다. 동의하지 않으면 그 플러그인 항목은 `N/A`로 적는다.
   그다음 `claude plugin marketplace update <이름>` → `claude plugin update <이름>@<이름>` 후 설치된 플러그인 버전이 매니페스트 ref와 같은지 확인한다. 다르면(마켓플레이스가 태그보다 늦는 등) 멈추고 보고.
   ponytail 5.3 이상이면 band·ledger를 끈다 (`agent-rules/claude-settings.md` §5-1): `claude plugin configure ponytail@ponytail`에서 ledger가 설정 안 됨이면 `echo '{"ledger":"false"}' | claude plugin configure ponytail@ponytail --values-stdin`, `~/.claude/.ponytail-band`가 없으면 내용 `off`로 만든다. 다른 Claude 계정 폴더도 ponytail 플러그인이 켜져 있으면 같은 처리를 그 `CLAUDE_CONFIG_DIR`로 한다.
   caveman 버전이 맞으면 `~/.claude/plugins/cache/caveman/caveman/<version>/src/hooks/`의 `package.json`·`caveman-config.js`·`caveman-parse.js`·`caveman-activate.js`·`caveman-mode-tracker.js`·`caveman-stats.js`·`caveman-statusline.sh`·`caveman-statusline.ps1`·`cavecrew-model-overrides.js`를 `~/.claude/hooks/`에 덮어쓴다 (statusline 배지용). 목록은 같은 폴더 `install.ps1`의 `$HookFiles`와 같다. 다르면 그 목록을 따르고 보고한다 — 빠진 형제 파일이 있으면 훅이 "install is incomplete"를 내고 기능을 줄여 돈다.
   `~/.claude/settings.json`의 `statusLine`이나 그것이 부르는 스크립트(`~/.claude/statusline.*`)가 버전별 플러그인 폴더(`plugins/cache/caveman/caveman/<version>/`)를 가리키면 플러그인을 올린 뒤 배지가 사라진다. 내 승인 후 `~/.claude/hooks/`의 사본을 가리키게 고친다.
3. 스킬 설치 (`<dev-base>/agent-rules`에서):
   - Linux·macOS·WSL: `./install-skills.sh`
   - Windows: `pwsh -File .\install-skills.ps1`. bash 셸에서 실행 중이어도(예: Claude Code의 Git Bash) ps1을 쓴다. pwsh 7이 없으면 멈추고 보고. 실행 정책 오류가 나면 `-ExecutionPolicy Bypass`를 붙인다.
   - `agent-rules/.claude-settings.local`이 남아 있으면 지운다 (Foreman 옵션 폐지, 2026-11-06).
   - `agent-skills.txt`의 스킬을 `npx skills add`로 `~/.agents/skills`에 설치한다 (node·네트워크 필요). `npx`가 없으면 아무것도 설치하지 않고 실패한다. 실패하면 멈추고 출력 전체를 보고.
   - harness 전역 규칙 파일과 `~/.config/agent-rules/`는 더 이상 만들지 않는다(2026-12-10). 역할 규칙은 프로젝트 역할 파일·router에 있고, 프로젝트 셋업·동기화는 `prompts/tmt-setup.md`·`prompts/tmt-project-sync.md`가 clone에서 직접 복사한다.
3a. 일회성 — 전역 규칙 제거 (2026-12-10). 아래가 이미 모두 없으면 건너뛴다. `pstacked` 시험 머신에서는 pstacked로 동기화한 프로젝트가 `pstacked` 역할 파일 기준으로 다시 동기화돼 있어야 한다.
   - 먼저 이 머신의 tmt 프로젝트(local.md "대상 프로젝트" 목록과 `tmt.json`이 있는 루트)마다 역할 파일이 새 템플릿으로 동기화됐는지 본다: `ARCHITECT.md` Session Start 1단계에 `~/.config/machine-context/exec.md`가 있으면 동기화된 것이다. 동기화 안 된 프로젝트가 있으면 목록을 보고하고 멈춘다. 그 프로젝트들은 전역 규칙을 지우면 규칙 없이 돈다. 동기화는 `prompts/tmt-project-sync.md`로 한다.
   - 모두 동기화됐으면 아래 중 있는 것을 목록(경로·크기)으로 보여주고 내 승인 후 지운다: `~/.claude/CLAUDE.md`, 다른 Claude 계정 폴더(`~/.claude-*`)의 `CLAUDE.md`(`~/.claude-worker/CLAUDE.md.off` 같은 꺼 둔 파일은 그대로 둔다), `~/.config/opencode/AGENTS.md`, `~/.omp/agent/AGENTS.md`, `~/.config/crush/CRUSH.md`, `~/.config/agent-rules/`. `~/.config/opencode/AGENTS.md`에 `<!-- caveman-begin -->` 블록이 있으면 지우기 전에 보고하고 묻는다.
   - machine-context 분리: `~/.config/machine-context/exec.md`가 없고 `local.md`가 있으면, local.md에서 실행 제약 줄(`agent-rules/machine-context/README.md`의 exec.md 기준: OS·셸 경로 규칙, 실행 금지 도구, 작업·임시 디렉터리, 자원 상한, 런타임 관리자)을 골라 exec.md 문안과 local.md에서 뺄 줄을 보여준다. harness 계정·과금 구분, 세션 간 협업, dev-base 기록은 local.md에 남긴다. 내 승인 후 exec.md를 만들고 local.md에서 그 줄을 지운다.
4. OpenCode V2가 있는 머신(`opencode --version`이 2.x)만: caveman은 `agent-rules/opencode-v2-migration.md` 절차 4(upstream 파일 복사, 설치기 금지, `~/.config/opencode/AGENTS.md`에 `<!-- caveman-begin -->` 블록이 있으면 지우지 말고 보고), ponytail은 `agent-rules/opencode-plugins/ponytail-v2/README.md` 설치 절차로 어댑터와 의존 파일을 맞추고, `opencode-v2-migration.md`의 "검증" 절 항목을 표시(즉시·행동)대로 6단계 분류에 넣는다.
   V2인데 `~/.config/opencode/plugins/`나 `~/.config/opencode/opencode.json`이 없으면 첫 설치다: `opencode-v2-migration.md` 절차 4~6(caveman·ponytail·config)을 따르고(1~3단계 V1 백업·V2 설치는 건너뜀), `opencode serve --service`가 떠 있으면 재시작한다.
5. tmt-cli가 있으면: 옛 경로 `<dev-base>/tmt-cli`에 clone이 있으면 먼저 `MIGRATE.md` 절차로 `<dev-base>/tmt-cli-tmt/tmt-cli`로 옮긴다(2026-11-02 umbrella 전환). `tmt headless status`의 running이 비어 있는지 확인하고(헤드리스를 쓰는 프로젝트마다, 돌고 있으면 `tmt headless pause` 후 대기), `<dev-base>/tmt-cli-tmt/tmt-cli`의 깨끗한 `main`에서 `npm install && npm run install-global`. 전역 `tmt`가 아직 `npm link`이면(`readlink -f "$(which tmt)"`가 clone의 `dist/`를 가리킴) 먼저 `npm rm -g tmt-cli`. 확인: `readlink -f "$(which tmt)"`가 전역 `node_modules` 아래, `tmt --version`이 `tmt X.Y.Z (<main 커밋>)`(X.Y.Z는 설치 출력 `version:`과 같음). 그다음 tmt 프로젝트(`tmt.json`이 있는 루트)마다 `tmt check --static`(전역 `tmt` `1.4.0` 이상, 모델 호출 없음)을 돌린다. 실패 항목(CLI major 차이, 토큰 파일 없음·권한 등)이 있으면 그 프로젝트는 resume 전에 멈추고 보고한다. 헤드리스 프로젝트는 그 뒤 umbrella마다 `tmt init`(블록 diff를 나에게 보여줌) → 승인 후 `tmt init --apply` → `tmt headless resume`. `1.4.0`부터 resume는 live check(모델 호출)를 먼저 돌리고 실패하면 pause를 유지한다. 6단계 행동 검증 승인이 없으면 `tmt headless resume --skip-check`로 하고 그 항목을 `NOT RUN`으로 적는다. tmt `1.3.0`부터 claude 역할은 tmt.json `oauthTokenFile`로 계정 토큰 파일을 지정할 수 있다(선택). crontab의 `CLAUDE_CODE_OAUTH_TOKEN`을 옮기려면 모든 claude 역할에 넣는 tmt.json 수정안과 토큰 env를 뺀 cron 줄을 나에게 보여준다(crontab은 내가 고친다). tmt `1.1.0`부터 `headless.autoLoop`(기본 끔)과 라벨 `tmt:auto`가 있다. 끈 채로 쓰면 조치가 없다. 켜려는 헤드리스 프로젝트는 tmt.json `headless`에 `"autoLoop": true`를 넣고 트래커에 `tmt:auto` 라벨을 만든다(`prompts/tmt-headless-setup.md` 2단계 `headless`·라벨 항목).
6. 검증 (표로 보고). 각 항목 상태는 `PASS`·`FAIL`·`NOT RUN`·`EXCEPTION`(내가 승인한 예외) 중 하나로 적는다. 설치가 성공했다는 이유로 돌리지 않은 항목을 PASS로 적지 않는다.
   즉시 게이트 (모델 호출 없음, 전부 PASS여야 완료):
   - 각 repo `git status -sb`가 `main...origin/main`, ahead/behind 없음. `git -C <dev-base> status --short`가 비어 있음
   - 전역 규칙 파일(`~/.claude/CLAUDE.md`, `~/.config/opencode/AGENTS.md`, `~/.omp/agent/AGENTS.md`, `~/.config/crush/CRUSH.md`)과 `~/.config/agent-rules/`가 없음. 3a에서 내가 남기기로 한 것은 `EXCEPTION`
   - `agent-skills.txt`의 각 줄(repo, ref, 스킬 이름들)에 대해 `~/.agents/skills/<이름>/SKILL.md`가 있고 `~/.agents/.skill-lock.json`의 그 스킬 `ref`가 줄의 ref와 같음. 개수·버전을 외우지 말고 매니페스트에서 읽는다
   - Claude 머신: 설치된 caveman 플러그인 버전이 매니페스트 caveman ref와 같음
   - Claude Code·OpenCode가 있는 머신: caveman·ponytail `config.json`이 `{"defaultMode":"off"}` (Linux·macOS·WSL `~/.config/<이름>/`, Windows `%APPDATA%\<이름>\`). 없으면 `agent-rules/claude-settings.md` §5-1대로 만들고 보고, 다른 값이면 고치지 말고 보고. `CAVEMAN_DEFAULT_MODE`·`PONYTAIL_DEFAULT_MODE` 환경변수가 off 아닌 값이면 보고(파일보다 우선한다)
   - OpenCode V2 머신: 4단계 "검증" 절의 (즉시) 항목, `~/.config/opencode/plugins/ponytail/node_modules/@dietrichgebert/ponytail/package.json`의 `version`이 매니페스트 ponytail 태그(`v` 제외)와 같음. 다르면 `opencode-plugins/ponytail-v2/README.md` 설치 절차로 재설치
   - Claude 머신, ponytail 5.3 이상: ledger `false`(`claude plugin configure ponytail@ponytail`), `~/.claude/.ponytail-band` = `off`
   행동 검증 (모델 호출, 비용이 들어 실행 전 나에게 승인을 받는다. 승인 없으면 `NOT RUN`):
   - OpenCode V2 머신: "검증" 절의 (행동) 항목 중 역할 없는 `opencode run`
   - tmt 헤드리스 프로젝트: `tmt headless resume`이 돌리는 live check(중복을 뺀 역할 항목당 짧은 호출 1회). 승인 없으면 `--skip-check`로 resume하고 `NOT RUN`
   - 역할 세션 확인은 여기서 띄우지 않고 `NOT RUN`으로 적는다 (역할 세션은 별도 명시 승인 대상)
7. 검증 보고 후 `~/.config/machine-context/local.md`의 "마지막 UPDATE" 줄을 갱신한다: 날짜, 즉시 게이트 결과(행동 검증은 PASS·NOT RUN 표기), 4개 repo HEAD 짧은 해시. 줄이 없으면 추가한다. 머신 별칭 줄이 없으면 나에게 물어 함께 적는다(서버 역할이 드러나는 이름은 피한다). local.md 파일이 없으면 만들지 말고 보고만 한다.
8. 피드백 리포트를 만들지 나에게 묻는다. 원하면 `<dev-base>/prompts/feedback-report.md`대로 진행한다(이번 UPDATE 결과를 환경 항목에 쓴다). 원하지 않으면 끝낸다.
```
