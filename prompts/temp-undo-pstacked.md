# (임시) pstacked 되돌리기 — 이 머신을 `main` 지침으로 복귀

`prompts/temp-apply-pstacked.md`로 바꾼 머신을 되돌린다. 빌드는 스킬을 설치만 하고 지우지 않으므로, pstacked에서만 깔린 스킬은 이 절차가 지운다. 시험이 끝나면 다른 `temp-*-pstacked.md`와 함께 지운다.

역할 없는 세션에서, 먼저 `<dev-base>`를 pull한 뒤 실행한다.

쓰는 법: 세션에 "`<dev-base>/prompts/temp-undo-pstacked.md` 보고 진행해"라고 한다. 세션은 코드블록 안을 지시로, 밖을 실행 조건으로 읽는다.

```
이 머신의 agent-rules·three-man-team을 `main`으로 되돌리고 전역 규칙을 다시 빌드해줘. 지우기 전에 항상 목록을 보여주고 내 승인을 받는다. 막히면 멈추고 물어봐.
Windows 실행 방식(pwsh 7, PATH 다시 읽기, `core.fileMode`)과 `~`·`<dev-base>` 표기는 `<dev-base>/UPDATE.md` 코드블록 머리말을 따른다.

0. `~/.config/machine-context/local.md`가 있으면 먼저 읽고 실행 제약을 따른다.
1. 사전 확인 (어긋나면 멈추고 보고):
   - `<dev-base>/agent-rules`·`<dev-base>/three-man-team`의 워킹트리가 깨끗하다. 둘 다 `main`이면 3단계(남은 스킬 확인)부터 한다.
   - `pstacked`에 push 안 된 커밋이 있으면(`git status -sb`의 ahead) 멈춘다.
   - 헤드리스: `temp-apply-pstacked.md` 1단계의 헤드리스 항목과 같다.
2. 지울 스킬 목록을 브랜치를 바꾸기 전에 만든다 (`<dev-base>/agent-rules`에서, `git fetch origin` 후):
   - 로컬 스킬: `git ls-tree -d --name-only origin/pstacked skills/`에 있고 `origin/main`의 같은 경로에는 없는 폴더 이름(출력의 `skills/` 접두사는 뗀다)
   - 매니페스트 스킬: `origin/pstacked:agent-skills.txt`의 스킬 이름 가운데 `origin/main:agent-skills.txt`에 없는 것
   이름을 외우거나 추측하지 않고 두 명령 결과에서 읽는다. `~/.agents/skills/`에 실제로 있는 것만 남겨 목록으로 보여준다.
3. 승인 후 그 목록의 `~/.agents/skills/<이름>/` 폴더만 지운다. `~/.agents/.skill-lock.json`은 고치지 않고, 지운 스킬의 항목이 남아 있으면 개수만 보고한다(`UPDATE.md` 게이트는 매니페스트에 있는 스킬만 본다).
4. 전환: 두 repo에서 `git switch main` → `git pull --ff-only`. 로컬 `pstacked` 브랜치는 지우지 않는다.
5. 빌드: `UPDATE.md` 3단계와 같은 명령(Linux·macOS·WSL `./build-claude-md.sh`, Windows `pwsh -File .\build-rules.ps1`, 다른 Claude 계정 폴더 포함).
6. 확인 (표로 보고, `PASS`·`FAIL`):
   - 두 repo `git status -sb`가 `main...origin/main`, ahead/behind 없음
   - `SOURCE`의 `commit=`이 `<dev-base>/three-man-team` HEAD와 같음
   - 생성된 전역 규칙 파일(이 harness 것)에 `### 작업 스킬 (필요할 때만 로드)` 절이 없음
   - 2단계 목록의 스킬이 `~/.agents/skills/`에 없음
   - `agent-skills.txt`(main)의 각 줄 스킬이 `~/.agents/skills/`에 있음
7. `~/.config/machine-context/local.md`에서 "pstacked 시험 중" 줄을 지운다. 그 아래 pstacked로 동기화한 프로젝트 목록이 있으면 지우기 전에 나에게 보여준다: 그 프로젝트들은 각자 `prompts/tmt-project-sync.md`(`origin/main` 기준, 원문 그대로)를 한 번 더 돌려야 역할 파일이 돌아온다. 이 세션에서 프로젝트를 동기화하지 않는다.
8. 시험 중 프로젝트에 생긴 산출물(예: `show-me-your-work` 기록, 검증 스킬 폴더)은 건드리지 않는다. 눈에 띈 것만 경로로 보고한다.
```
