---
date: 2026-12-01
status: done
tags: [skills, code-structure]
---

# 2026-12-01: `code-structure` Vue 3 디렉토리 구조 추가 및 `layouts/` 분리

## Objective
`code-structure` 스킬에 Vue 3 프로젝트 디렉토리 구조와 `src/utils/` 파일 분리 규칙을 추가하고, Server Directory Layout과 Vue 3 디렉토리 구조를 별도 `layouts/` 디렉토리로 분리한다.

## Background
기존 `SKILL.md`에 Server Directory Layout이 인라인으로 포함되어 있었고, Vue 3 프로젝트 구조 및 `src/utils/` 파일 구성 규칙은 정의되어 있지 않았다. 또한 기존 일반 규칙의 `utils/` 금지 및 평탄화 문구가 Vue 3 구조와 충돌할 수 있었다.

## Changes
- `home/.agents/skills/code-structure/layouts/server.md`: `SKILL.md`에 있던 Server Directory Layout과 서버 배치 규칙을 분리.
- `home/.agents/skills/code-structure/layouts/vue3.md`: Vue 3 디렉토리 구조(`public`, `src/{assets,components,layouts,pages,plugins,utils,views}`)와 `src/utils/` 파일 분리 규칙(`const.ts`, `menu.ts`, 용도별 파일, `feature/` 내 `dev.ts`/`prod.ts` 등 실행환경별 코드) 추가.
- `home/.agents/skills/code-structure/SKILL.md`:
  - `Server Directory Layout` 본문을 제거하고 `Project Directory Layouts` 표에서 `layouts/server.md`, `layouts/vue3.md`를 참조하도록 변경.
  - `description`, `Goal`, `Place before you write`, `Group similar things together`를 `layouts/` 기반 구조와 일반 프로젝트 규칙이 충돌하지 않도록 정리.
- `home/.agents/skills/code-structure/references/file-reorganization.md`: `layouts/`에 정의된 서버·Vue 3 디렉토리 구조를 의도된 구조로 취급하도록 반영.
- `install.sh`로 `~/.agents` 동기화.

## Decisions
- 프로젝트 유형별 레이아웃 문서는 `references/`(작업 워크플로우)와 구분해 `layouts/` 디렉토리(`server.md`, `vue3.md`)에 배치.

## Verification
- `bash install.sh` 실행 및 `diff -rq home/.agents/skills/code-structure ~/.agents/skills/code-structure` 차이 없음 확인.

## Remaining
- 없음.
