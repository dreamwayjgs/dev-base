# three-man-team 세팅 — 새 프로젝트에 역할 파일·router 깔기

dev-base 폴더에서 연 역할 없는 세션이 대상 경로를 받아 실행한다. 2026-12-10까지는 harness 전역 규칙에 있던 "three-man-team 세팅해줘" 절차다. 전역 규칙이 없어졌으므로 새 폴더 세션은 이 말을 모른다. 그래서 dev-base 세션에서 한다(`SETUP.md`가 이 파일을 가리킨다). 이미 세팅된 프로젝트는 `prompts/tmt-project-sync.md`를 쓴다.

쓰는 법: dev-base 세션에서 "`<프로젝트 경로>`에 three-man-team 세팅해줘"라고 한다. Oz도 넣으려면 "Oz 포함"을 붙인다. 세션은 코드블록 안을 지시로, 그 밖은 실행 조건으로 읽는다. 이 파일이 있는 dev-base를 `<dev-base>`, 대상 프로젝트 루트를 `<target>`이라고 쓴다. umbrella 레이아웃이면 `<target>`은 umbrella 루트다(`prompts/tmt-umbrella.md`).

```
`<target>`에 three-man-team 역할 파일과 router를 깔아줘. 단계마다 결과를 짧게 보고하고, 막히면 멈추고 물어봐. 덮어쓰기·삭제·커밋은 내 승인 후에 한다.
Windows면 pwsh 7 기준으로 바꿔 실행한다(`UPDATE.md` 코드블록 머리말). 대상 프로젝트의 git 명령은 `<target>`에서 실행한다.

1. 사전 확인 (어긋나면 멈추고 보고):
   - `<dev-base>/three-man-team`과 `<dev-base>/agent-rules`가 있고, 각각 `git fetch origin` 후 HEAD == `origin/main`이다(`tmt-project-sync.md` 1단계와 같은 기준).
   - `<target>`에 `ARCHITECT.md`·`BUILDER.md`·`REVIEWER.md`·`ROGER.md` 중 하나라도 있으면 이미 세팅된 프로젝트다. 멈추고 "`prompts/tmt-project-sync.md`로 동기화"라고 보고한다.
   - umbrella 레이아웃인지 묻는다(`prompts/tmt-umbrella.md`). umbrella면 코드 repo 폴더(`<target>/<repo>/`)는 건드리지 않는다. 아래 "프로젝트 루트"·`.gitignore`·git 대상은 모두 umbrella 루트다.
2. 템플릿 복사: `<dev-base>/three-man-team/templates/project-folder/`의 내용(역할 파일 4개, `new-setup.md`, `handoff/`)을 `<target>`에 복사한다. 이미 같은 이름이 있으면 덮어쓰지 말고 목록을 보고한다.
3. 이름 치환 (복사본만): `ARCHITECT.md`·`BUILDER.md`·`REVIEWER.md`·`ROGER.md`·`new-setup.md`에서 단어 `Arch`를 `Alice`로 바꾼다. 대소문자를 구분하고 워드바운더리로 한다(bash `sed -i 's/\bArch\b/Alice/g'`, pwsh 7 `-creplace '\bArch\b','Alice'`). `Architect`·`ARCHITECT.md` 같은 역할명은 보존한다. 끝나면 `\bArch\b`가 남지 않았는지, `Aliceitect` 같은 망가진 문자열이 없는지 grep한다.
4. router: `<dev-base>/agent-rules/templates/project-rules.md`를 `<target>/CLAUDE.md`와 `<target>/AGENTS.md`에 똑같이 복사한다.
   - 기존 `CLAUDE.md`·`AGENTS.md`에 프로젝트 지침이 있으면 먼저 `<target>/PROJECT.md`로 옮길 문안을 보여주고 승인 후 옮긴다. router에는 템플릿 그대로만 둔다(`tmt-rules` 마커 유지. 나중에 `tmt init`이 `tmt-cli` 블록을 넣는다).
   - `AGENTS.md`를 Roger 역할 파일로 쓰지 않는다.
5. Oz (내가 "Oz 포함"이라고 했을 때만): `<dev-base>/three-man-team/templates/optional/OPERATOR.md`를 `<target>/OPERATOR.md`로, `templates/optional/ops/ENV.md`를 `<target>/ops/ENV.md`로 복사한다. 이미 있으면 덮어쓰지 않는다. 환경 좌표는 `ops/ENV.md`에만 두고, 실측으로 채우기 전에는 운영 조작을 하지 않는다고 보고에 적는다.
6. 보고: 만든 파일, 옮긴 프로젝트 지침, `git -C <target> status --short`. 커밋은 내 승인 후에 한다.
7. 마지막 안내 (이 세션은 여기서 끝낸다): "`<target>`에서 새 세션을 열고 '앨리스로 `new-setup.md` 진행해'라고 하세요." 그 세션은 router를 읽고, `new-setup.md`의 질문으로 대화 언어·이름·manifest를 정해 `PROJECT.md`에 적는다. 이 머신의 `~/.config/machine-context/local.md`에 tmt 대상 프로젝트 목록이 있으면 `<target>`을 추가할지 묻는다.
```
