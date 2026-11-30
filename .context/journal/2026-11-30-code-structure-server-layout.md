---
date: 2026-11-30
status: done
tags: [skills, code-structure]
---

# 2026-11-30: `code-structure` 서버 디렉토리 구조 규칙 추가 및 언어별 문서 제거

## Objective
`code-structure` 스킬에 서버 코드 작성 시 기본 디렉토리 구조(`etc/`, `ctl/`, `model/`, `lib/<kind>/`, `static/`)를 정의하고, 해당 규칙과 충돌하는 언어별 참고 문서를 제거한다.

## Background
기존 `code-structure` 스킬은 단일 파일 디렉토리 생성 금지, 단일 자식 체인 평탄화, feature-first 우선, Go 평탄 패키지 권장을 포함해 서버 작업 시 파일이 한곳에 모이는 문제가 있었다.

## Changes
- `home/.agents/skills/code-structure/SKILL.md`:
  - `description`·`Goal`을 서버 역할별 구조(`etc/ctl/model/lib`)와 비서버 기능별 구조 모두 포괄하도록 조정.
  - `Server Directory Layout` 섹션 추가 (`etc`, `ctl` 정적 API 경로 세그먼트 매핑 및 파라미터 디렉토리화 제외, `model`, `lib/<kind>`, `static`, 소스 루트 기준 적용, 예시 트리).
  - 기존 구조 우선 조건을 체계적인 디렉토리 구조가 확립된 경우로 한정(신규 또는 단일 디렉토리에 평탄하게 모인 경우 기존 무관 파일은 옮기지 않고 새 코드부터 기본 구조 적용).
  - 서버 코드는 단일 엔드포인트만 써도 DB는 `model/`, 그 외 모듈은 `lib/<kind>/`에 배치하도록 명시하고, 서버 `ctl/<route>/`·`lib/<kind>/`를 단일 파일 폴더 금지 및 평탄화 규칙 예외로 명시.
  - 언어 목록 섹션을 `Framework & Toolchain Constraints` 1문장으로 축소.
- `home/.agents/skills/code-structure/references/languages/go.md`, `typescript.md` 삭제.
- `home/.agents/skills/code-structure/references/file-reorganization.md`: 삭제된 언어별 문서 참조 제거, 서버 `etc/ctl/model/lib/static` 역할 분리·경로 중첩을 의도된 구조로 명시.
- `home/.agents/skills/code-structure/references/module-boundaries.md`: 멀티모듈·바운디드 컨텍스트 설계 범위로 한정하고 단일 서버 `ctl` → `model` 직접 호출 및 `model/` 집중 구조와 충돌하는 문구 완화.
- `install.sh`로 `~/.agents` 동기화 및 `~/.agents/skills/code-structure/references/languages/` 정리.

## Decisions
- 언어 목록을 나열하지 않고 서버 코드 작성 시 공통 기본 구조로 적용.
- `references/languages/go.md`, `typescript.md`는 `SKILL.md`와 중복되거나 서버 디렉토리 구조와 충돌하므로 삭제.

## Verification
- `bash install.sh` 실행 및 `diff -rq home/.agents/skills/code-structure ~/.agents/skills/code-structure` 차이 없음 확인.

## Remaining
- 없음.
