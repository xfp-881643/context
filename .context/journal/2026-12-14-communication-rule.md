---
date: 2026-12-14
status: done
tags: [rules, communication]
---

# 2026-12-14: `communication.md` 전역 대화·판단 규율 신설

## 목표
사용자 의견 동조 방지, 비판 우선 피드백, 근거 없는 입장 변경 금지 3개 대화·판단 규율을 저장소에 추가하고 `~/.agents/`에 전역 배포한다.

## 배경
해당 3개 항목은 특정 프로젝트나 코딩 작업에 한정되지 않는 개인 대화 기준이므로 `coding.md`나 외부 스킬(`karpathy-guidelines`)에 섞지 않고 독립 규칙 파일로 분리했다.

## 변경 사항
- `home/.agents/rules/communication.md` 신설 (`alwaysApply: true`):
  - Lead with your own judgment
  - Critique before praise
  - Hold position without new evidence
- `.context/ARCHITECTURE.md`에 `communication.md` 컴포넌트와 `alwaysApply: true` 예외 불변식 반영.
- `bash install.sh` 실행으로 `~/.agents/rules/communication.md` 배포.

## 결정
- 프로젝트별 산출물을 다루는 `context.md` 등(opt-in)과 달리, 대화 태도 규율은 프로젝트 독립적이므로 `alwaysApply: true`로 전역 자동 적용한다.

## 검증
- `bash install.sh` 실행 및 `diff -rq home/.agents/rules ~/.agents/rules` 차이 없음 확인.

## 남은 작업
- 없음.
