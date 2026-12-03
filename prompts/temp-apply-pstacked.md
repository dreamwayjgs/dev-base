# (임시) pstacked 적용 — 이 머신을 `pstacked` 브랜치 지침으로 전환

agent-rules와 three-man-team의 `pstacked` 브랜치(pstack 스킬·증거 표기·리뷰어 규칙 시험)를 이 머신에 적용한다. 시험용 임시 문서다. 시험이 끝나면 `prompts/temp-*-pstacked.md` 세 파일과 `SETUP.md`의 해당 줄을 함께 지운다.

역할 없는 세션에서, 먼저 `<dev-base>`를 pull한 뒤 실행한다. 머신이 dev-base 배치여야 한다(`MIGRATE.md`). 적용 뒤 갱신은 `UPDATE.md` 대신 `prompts/temp-update-pstacked.md`, 되돌리기는 `prompts/temp-undo-pstacked.md`.

쓰는 법: 세션에 "`<dev-base>/prompts/temp-apply-pstacked.md` 보고 진행해"라고 한다. 세션은 코드블록 안을 지시로, 밖을 실행 조건으로 읽는다.

```
이 머신의 agent-rules·three-man-team을 `pstacked` 브랜치로 바꾸고 전역 규칙을 다시 빌드해줘. 단계마다 결과를 짧게 보고하고, 막히면 멈추고 물어봐.
Windows 실행 방식(pwsh 7, PATH 다시 읽기, `core.fileMode`)과 `~`·`<dev-base>` 표기는 `<dev-base>/UPDATE.md` 코드블록 머리말을 따른다.

0. `~/.config/machine-context/local.md`가 있으면 먼저 읽고 실행 제약을 따른다.
1. 사전 확인 (하나라도 어긋나면 멈추고 보고):
   - `<dev-base>/agent-rules`·`<dev-base>/three-man-team`의 워킹트리가 깨끗하고, 현재 브랜치가 `main`이며 `origin/main`보다 앞선 커밋이 없다. 이미 둘 다 `pstacked`면 "이미 적용됨, 갱신은 `prompts/temp-update-pstacked.md`"라고 보고하고 끝낸다. 한쪽만 `pstacked`면 멈춘다.
   - 두 repo에서 `git fetch origin` 후 `origin/pstacked`가 있다.
   - 헤드리스: tmt 프로젝트(`tmt.json`에 `headless`가 있는 루트)마다 `tmt headless status`의 running이 비어 있다. 돌고 있으면 나에게 알리고 기다린다. 전역 규칙은 빌드 직후 새로 뜨는 모든 세션(헤드리스 턴 포함)에 적용되므로, 이 머신에서 헤드리스가 도는 프로젝트 목록을 보여주고 계속할지 나에게 묻는다.
2. 전환: 두 repo에서 `git switch pstacked`(로컬 브랜치가 없으면 `origin/pstacked`를 추적하는 브랜치가 만들어진다) → `git pull --ff-only`. 두 repo HEAD 짧은 해시를 보고한다.
3. 빌드 (`<dev-base>/agent-rules`에서, `UPDATE.md` 3단계와 같은 명령):
   - 먼저 격리 테스트를 한 번 돌린다(모델 호출 없음, 실제 HOME에 쓰지 않음): Linux·macOS·WSL `bash tests/build-targets.sh`, Windows `pwsh -File tests\build-targets.ps1`. 전부 `PASS`가 아니면 빌드하지 않고 멈춘다.
   - Linux·macOS·WSL: `./build-claude-md.sh`
   - Windows: `pwsh -File .\build-rules.ps1`
   - 다른 Claude 계정 폴더는 `UPDATE.md` 3단계 마지막 항목대로 한다.
   실패하면 멈추고 출력 전체를 보고한다. 되돌리지 않는다(되돌리기는 내가 정한다).
4. 확인 (표로 보고, `PASS`·`FAIL`):
   - 두 repo `git status -sb`가 `pstacked...origin/pstacked`, ahead/behind 없음
   - `~/.config/agent-rules/three-man-team/SOURCE`의 `commit=`이 `<dev-base>/three-man-team` HEAD와 같음
   - 생성된 전역 규칙 파일(이 harness 것)에 `### 작업 스킬 (필요할 때만 로드)` 절이 있음
   - `<dev-base>/agent-rules/skills/` 아래 폴더마다 `~/.agents/skills/<이름>/SKILL.md`가 있음 (Windows에서 빠져 있으면 `build-rules.ps1`이 로컬 스킬 복사 단계가 없는 옛 커밋이다 — 멈추고 보고)
   - `agent-skills.txt`의 각 줄에 대해 `~/.agents/skills/<이름>/SKILL.md`가 있고 `~/.agents/.skill-lock.json`의 `ref`가 줄의 ref와 같음 (`UPDATE.md` 6단계와 같은 항목. `cursor/plugins` 줄의 ref는 `<sha>/pstack` 꼴이라 lock의 표기가 다르면 값을 그대로 보고한다)
   - Windows: `show-me-your-work/scripts/log.sh`는 bash 스크립트다. `bash`(Git Bash)가 PATH에 있는지만 확인해 보고한다. 없어도 FAIL이 아니다.
5. `~/.config/machine-context/local.md`의 dev-base 기록에 한 줄을 넣는다(파일이 없으면 만들지 말고 보고만):
   `- pstacked 시험 중 (<오늘 날짜>~): agent-rules <해시>, three-man-team <해시>. 갱신은 <dev-base>/prompts/temp-update-pstacked.md, 되돌리기는 temp-undo-pstacked.md. UPDATE.md 즉시 게이트의 브랜치 항목은 pstacked가 정상.`
6. 보고 끝에 아래 "프로젝트 역할 파일"을 안내한다. 이 세션에서 프로젝트를 동기화하지 않는다.

프로젝트 역할 파일 (선택, 시험할 프로젝트에서만, 내가 따로 요청할 때)
- 빌드는 전역 규칙과 템플릿 사본만 바꾼다. 이미 세팅된 프로젝트의 역할 파일은 그대로다.
- 시험할 프로젝트에서 `prompts/tmt-project-sync.md`를 돌리되 기준 브랜치만 바꿔 읽는다: 1단계의 `origin/main`은 `origin/pstacked`, 4단계 기대본은 `git show origin/pstacked:...`, 9단계 manifest `version`은 `<origin/pstacked 짧은 해시> (pstacked)`.
- 그 프로젝트는 되돌릴 때 `main` 기준으로 한 번 더 동기화해야 한다(`temp-undo-pstacked.md`). 동기화한 프로젝트 경로를 5단계 local.md 줄 아래에 적어 둔다.
```
