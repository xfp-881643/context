---
date: 2026-12-02
status: done
tags: [rules, skills, code-structure]
---

# 2026-12-02: `coding.md` 규율 분리, `code-structure` SSOT 보강 및 `ultracave` 연동

## Objective
`ponytail (ultra)`와 `karpathy-guidelines`의 중복·충돌로 인한 코드 중복 문제를 해소하기 위해 코딩 규율을 `home/.agents/rules/coding.md`로 통합·분리하고, `code-structure`에 SSOT(중복 방지) 규칙을 보강하며, `AGENTS.md`의 응답 압축 참조를 새로 설치된 `ultracave` 스킬로 전환한다.

## Background
- `ponytail (ultra)`와 `karpathy-guidelines`가 동시에 최소 diff·추상화 금지를 강조하면서, `code-structure`의 모듈 분리·공통화와 충돌해 중복 코드가 발생하는 문제가 있었다.
- `AGENTS.md`의 `caveman (ultra)`는 `caveman/SKILL.md`를 가리키고 있었으나 실제 최대 압축 모드는 `ultracave` 스킬로 분리되어 있었다.

## Changes
- `home/.agents/rules/coding.md`: `ponytail (ultra)`(사전 반론, 최소 완성 해법, 버그 수정 시 호출자 `grep`, `Never cut`, `shortcut:` 주석, 리스크 1줄 보고)와 `karpathy-guidelines`(가정 명시, 외과적 수정, 검증 중심 실행)를 충돌 없이 압축 통합. `code-structure`의 레이아웃·SSOT 우선 명시 및 `ultracave`와 충돌하는 무조건적 마무리 문장 제거.
- `home/.agents/skills/code-structure/SKILL.md`: 작성 전 기존 정의 검색·재사용 단계와 `Single source of truth (no duplicate definitions)` 섹션 및 완료 체크리스트 항목 추가 (`doc/Duplicate Data Consolidation and Centralized Management.md` 핵심 반영).
- `AGENTS.md`: `ponytail`, `karpathy-guidelines`, `caveman (ultra)` 참조를 `coding.md`와 `ultracave`로 교체하고 우선순위 명시.
- `.context/ARCHITECTURE.md`: `home/.agents/rules/coding.md`, `home/.agents/skills/code-structure/` 컴포넌트 반영.
- `install.sh` 실행으로 `~/.agents/` 동기화.

## Decisions
- `code-structure`는 파일·모듈 배치, 레이아웃, SSOT 역할에만 집중하고, 코딩 습관·사전 반론·검증 규율은 `home/.agents/rules/coding.md`로 분리(안 2).
- `ultracave`와의 정합성: 리스크/미확인 보고는 해당 사항이 있을 때만 1줄로 출력하고, 코드·문서·질문/선택지 예외는 `ultracave`의 기본 예외 규칙에 위임.

## Verification
- `bash install.sh` 실행 및 `diff -rq home/.agents/rules ~/.agents/rules`, `diff -rq home/.agents/skills/code-structure ~/.agents/skills/code-structure` 차이 없음 확인.

## Remaining
- 없음.
