# dev-base — 개발머신 설정 3총사

서로 얽힌 세 repo를 한 세션에서 함께 보기 위한 작업 공간이다. 이 폴더 자체는 manifest repo(GitHub `dreamwayjgs/dev-base`, public)로 이 지침·`repos.txt`·`bootstrap.sh`·`worker-token.sh`·`win-headless.ps1`과 머신 절차 문서(`MIGRATE.md`·`UPDATE.md`·`WORKER.md`·`prompts/`)만 추적한다. 세 repo는 `.gitignore`로 제외된 독립 clone이며 서브모듈이 아니다. 커밋·push는 각 repo 안에서 따로 하고, 각 repo의 `CLAUDE.md` 규칙을 따른다.

- 언어: 소유자와의 대화·보고는 한국어로 한다(소유자 결정 2026-12-11). 커밋 메시지와 repo 문서는 기존대로 둔다.
- postie: `mcp__postie__*` 도구가 있으면 새 세션마다(`/clear` 포함) 첫 답 전에 `register("dev-base")`를 한다.
- dev-base 위치: 현재 clone 폴더가 기준이다. 정해진 기본 경로는 없고 옮기자고 하지 않는다. 처음 쓰는 머신이면 `~/.config/machine-context/local.md`에 dev-base 위치를 기록할지 물어본다.
- 새 머신: 이 repo를 clone한 뒤 `./bootstrap.sh [name...]` (없는 repo만 clone, upstream remote 설정). 기존 clone이 있는 머신은 `MIGRATE.md` 절차를 따른다.
- 설정 변경 반영: 각 머신에서 `UPDATE.md` (pull → 스킬 설치 → 검증).
- three-man-team 세팅: 이 세션에서 "`<경로>`에 three-man-team 세팅해줘"(Oz 포함 가능) → `prompts/tmt-setup.md`. 세팅된 프로젝트의 역할 파일·router 동기화("`<경로>` tmt 템플릿 동기화해줘") → `prompts/tmt-project-sync.md`. 둘 다 이 dev-base 세션에서 대상 경로를 받아 실행한다.
- harness 전역 규칙 파일(`~/.claude/CLAUDE.md` 등)은 배포하지 않는다(2026-12-10~). 역할 규칙은 프로젝트의 역할 파일·router에, 머신 제약은 `~/.config/machine-context/`(`exec.md`·`local.md`)에 있다.
- tmt-cli claude 워커용 설정 폴더(선택): `WORKER.md`. cron 토큰 갱신은 `./worker-token.sh`.
- handoff 수명 규약(agent-rules #5) 도입: 기존 프로젝트는 `prompts/handoff-cleanup.md`(일회성, Step 사이). tmt 레이아웃(코드 repo + umbrella repo)·마이그레이션·공개 전환은 `prompts/tmt-umbrella.md`.
- umbrella 프로젝트에 `tmt headless`(트래커 기반 자동 루프)를 켜는 절차: `prompts/tmt-headless-setup.md`(umbrella 전용). Windows는 cron 대신 `win-headless.ps1`(같은 문서 Windows 절).
- (임시, 시험이 끝나면 이 줄과 세 파일을 함께 지운다) agent-rules·three-man-team `pstacked` 브랜치 시험: 적용 `prompts/temp-apply-pstacked.md`, 적용한 머신의 갱신은 `UPDATE.md` 대신 `prompts/temp-update-pstacked.md`, 되돌리기 `prompts/temp-undo-pstacked.md`.
- 사용 피드백(선택, 소유자 동의 후): `prompts/feedback-report.md`. 리포트는 머신 로컬 `~/.config/dev-base-feedback/`에 쓰고, 원본(`.private.md`)은 public repo에 올리지 않는다.
- 머신·repo에 걸친 절차는 이 repo에 둔다. agent-rules에는 router 템플릿·설정 참고본과 스킬 설치 스크립트만 둔다.
- repo 추가: `repos.txt`와 `.gitignore`에 함께 넣는다. 상위에서 하위 폴더를 `git add`하지 않는다.

| 경로 | remote | 역할 |
|---|---|---|
| `agent-rules/` | GitHub `dreamwayjgs/agent-rules` (public; 2026-10-21 GitLab에서 이전, 옛 이슈 #1~#11은 GitLab에 남음; 2026-10-29 `claude-settings-example`에서 이름 변경, 옛 URL은 redirect) | router 템플릿(`templates/project-rules.md`)·harness 설정 참고본·machine-context 안내의 source-of-truth. `install-skills.sh`(Windows `install-skills.ps1`)가 `agent-skills.txt`의 스킬을 `~/.agents/skills`에 설치. 포크 관리 주체 |
| `three-man-team/` | GitHub `dreamwayjgs/three-man-team` (public 포크, `upstream` = 원본) | 역할 템플릿. 이 clone이 정본. 셋업·동기화가 이 clone의 `templates/`를 직접 복사한다. 포크 push 규칙은 agent-rules `CLAUDE.md`를 따른다 |
| `tmt-cli-tmt/` | GitHub `dreamwayjgs/tmt-cli-tmt` (private) | tmt-cli의 tmt umbrella(2026-11-02 전환, `prompts/tmt-umbrella.md`): 역할 파일·handoff·PROJECT.md·`issues/`. 역할 세션은 여기서 연다 |
| `tmt-cli-tmt/tmt-cli/` | GitHub `dreamwayjgs/tmt-cli` | 역할 세션 오케스트레이터 CLI(코드 repo, umbrella 안의 독립 clone). 전역 `tmt`는 이 폴더의 깨끗한 `main`을 tarball로 설치한 것이다(`npm run install-global`, tmt-cli#75). `tmt init` 마커 블록·CLI 계약만 소유 |
| `tmt-cli-go-tmt/` | GitHub `dreamwayjgs/tmt-cli-go-tmt` (private) | tmt-cli Go 포팅의 tmt umbrella(2026-12-16~): 역할 파일·handoff·PROJECT.md. 역할 세션은 여기서 연다 |
| `tmt-cli-go-tmt/tmt-cli-go/` | GitHub `dreamwayjgs/tmt-cli-go` (private) | tmt-cli의 Go 포팅(진행 중, 코드 repo). 전역 `tmt`는 아직 TS판이다 |

의존 방향: 역할 파일 문구 변경 → agent-rules(이슈) → 포크 템플릿. tmt-cli는 역할 파일·포크를 직접 고치지 않는다.

- 프로젝트의 역할 파일·router는 템플릿 사본이다. 프로젝트에서 고치지 말고 포크·agent-rules에서 고친 뒤 동기화한다. 프로젝트 규칙은 그 프로젝트 `PROJECT.md`에 둔다.
- tmt-cli를 새로 설치하거나 갱신하면 `tmt-cli-tmt/tmt-cli/`의 `main`에서 `npm install && npm run install-global`을 한다 (`dist/`는 추적하지 않는다. 브랜치·dirty 트리에서는 거부된다). 노드 버전을 바꾸면 다시 설치한다. 기존 `npm link` 머신은 먼저 `npm rm -g tmt-cli`. `bootstrap.sh`는 repos.txt 순서대로 umbrella 다음에 그 안의 코드 repo를 clone한다.
