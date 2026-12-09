---
date: 2026-12-09
status: done
tags: [skills, code-structure]
---

# 2026-12-09: `code-structure` Server 레이아웃을 Application 레이아웃으로 개편 및 `ctl/` 역할 재정의

## Objective
`code-structure` 스킬의 Server Directory Layout을 Application Directory Layout으로 일반화하고, `ctl/`이 HTTP API 핸들러뿐 아니라 애플리케이션의 실질적인 행위(컨트롤러·유스케이스·커맨드·작업 실행 등)를 담는 디렉토리임을 명확히 한다.

## Background
기존 `layouts/server.md`는 적용 대상을 서버 프로젝트로 한정하고 `ctl/`을 API 핸들러 전용으로 서술했다. 또한 `references/module-boundaries.md`에 "a thin `ctl/` handler" 문구가 남아 있어, 실질적인 동작을 `ctl/` 아래에 두려는 원래 의도와 어긋났다.

## Changes
- `home/.agents/skills/code-structure/layouts/server.md` → `home/.agents/skills/code-structure/layouts/application.md`:
  - 제목을 `Application Directory Layout`으로 변경하고 적용 범위를 서버·CLI·데몬·워커 등 일반 애플리케이션으로 확장.
  - `ctl/` 역할을 실질적인 애플리케이션 행위(컨트롤러, 유스케이스, 커맨드, 작업 실행, API 핸들러)로 재정의하고 API 경로 세그먼트 매핑과 비-API 행위 계층(`ctl/<domain>/<action>/`)을 함께 명시.
  - `lib/` 및 Placement Rules의 `non-API` / `ctl/<route>/` 표현을 `non-action` / `ctl/<path>/`로 일반화.
- `home/.agents/skills/code-structure/SKILL.md`: `Server` / `layouts/server.md` / `ctl/<route>/` 참조를 `Application` / `layouts/application.md` / `ctl/<path>/`로 갱신하고 비적용 프로젝트 범위(라이브러리/패키지, 비-Vue 프론트엔드 등) 명시.
- `home/.agents/skills/code-structure/references/file-reorganization.md`: `server` 레이아웃 참조를 `application`으로 갱신.
- `home/.agents/skills/code-structure/references/module-boundaries.md`: `single server`를 `single application`으로 바꾸고, `ctl/`을 얇은 핸들러로 한정한 문구를 `ctl/`이 애플리케이션 행위를 담고 `model/`·`lib/<kind>/`를 직접 호출하는 구조로 수정.
- `bash install.sh`로 `~/.agents` 동기화 및 기존 `~/.agents/skills/code-structure/layouts/server.md` 삭제.

## Decisions
- 파일명은 `layouts/application.md`로 통일하고 기존 예시 트리(`ctl/a/{dev,zbgw}`, `etc`, `lib/...`, `model`, `static`)는 유지.

## Verification
- `bash install.sh` 실행, `~/.agents/skills/code-structure/layouts/server.md` 제거 후 `diff -rq home/.agents/skills/code-structure ~/.agents/skills/code-structure` 차이 없음 확인.
- `home/.agents/skills/code-structure/` 내 잔여 `server.md` / `Server Directory Layout` / `single server` 참조 0건 확인.

## Remaining
- 없음.
