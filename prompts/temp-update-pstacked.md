# (임시) pstacked 머신 업데이트 — `UPDATE.md`에 덧씌우는 차이

`prompts/temp-apply-pstacked.md`를 적용한 머신에서 `UPDATE.md` 대신 쓴다. `UPDATE.md`의 사본이 아니라 다른 점만 적은 문서다. 시험이 끝나면 다른 `temp-*-pstacked.md`와 함께 지운다.

쓰는 법: 세션에 "`<dev-base>/prompts/temp-update-pstacked.md` 보고 진행해"라고 한다. 세션은 코드블록 안을 지시로, 밖을 실행 조건으로 읽는다.

```
`<dev-base>/UPDATE.md`를 읽고 그 코드블록대로 진행하되, 아래 항목만 다르게 한다. 여기 없는 것은 전부 UPDATE.md 그대로다.

- 시작 전: `<dev-base>/agent-rules`·`<dev-base>/three-man-team`의 현재 브랜치를 본다. 둘 다 `pstacked`가 아니면 멈추고 보고한다(둘 다 `main`이면 "이 머신은 pstacked가 아님 — `UPDATE.md`를 쓰거나 `temp-apply-pstacked.md` 먼저", 한쪽만이면 그대로 보고). 브랜치를 바꾸지 않는다.
- 1단계 pull: 두 repo는 `pstacked`에서 `git pull --ff-only`를 한다. 나머지 repo와 `<dev-base>`는 그대로 `main`.
- 2단계: caveman·ponytail 매니페스트 ref를 올려야 하면 `pstacked`에 커밋하지 않는다. 멈추고 "main에서 올린 뒤 pstacked에 반영 필요"라고 보고한다.
- 3단계 스킬 설치: `pstacked`의 `install-skills`는 매니페스트 설치 뒤 로컬 스킬(`agent-rules/skills/`)도 `~/.agents/skills/`에 복사한다. 3a(전역 규칙 제거)는 그대로 한다: pstacked로 동기화한 프로젝트는 `pstacked` 역할 파일 기준(`temp-apply-pstacked.md` 끝 절)으로 다시 동기화돼 있어야 한다.
- 6단계 즉시 게이트: 두 repo의 `git status -sb`는 `pstacked...origin/pstacked`(ahead/behind 없음)가 PASS다. 다음 두 항목을 더한다.
  - `<dev-base>/agent-rules/skills/` 아래 폴더마다 `~/.agents/skills/<이름>/SKILL.md`가 있음
  - `<dev-base>/three-man-team/templates/project-folder/BUILDER.md` Session Start 1단계에 `Work skills` 문장이 있음
  `agent-skills.txt` 항목은 그대로 적용한다(`cursor/plugins` 줄의 ref는 `<sha>/pstack` 꼴이라 lock의 표기가 다르면 값을 그대로 보고한다).
- 7단계: "마지막 UPDATE" 줄의 두 repo 해시 뒤에 `(pstacked)`를 붙이고, local.md의 "pstacked 시험 중" 줄의 해시도 갱신한다.
- 프로젝트 역할 파일은 건드리지 않는다. pstacked로 동기화해 둔 프로젝트(local.md에 적힌 것)가 있고 three-man-team `pstacked`가 이번에 바뀌었으면 그 목록만 보고한다.
```
