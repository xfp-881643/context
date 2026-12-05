---
date: 2026-12-05
status: done
tags: [rules, coding, ui]
---

# 2026-12-05: 변수·HTML class-name 길이 제한 규칙 추가

## 목표
지역 변수·전역 변수 길이 제한을 `coding.md`에, HTML `class` 이름 길이 제한을 `ui.md`에 추가하고 `~/.agents/`에 배포한다.

## 배경
사용자가 공통 규칙(`home/.agents/rules/coding.md`, `home/.agents/rules/ui.md`)에 직접 추가하는 2번 안을 선택했다.

## 변경 사항
- `home/.agents/rules/coding.md`: `## Naming` 섹션 추가 (지역 변수 최대 2자, 전역 변수 최대 15자).
- `home/.agents/rules/ui.md`: `## HTML Naming` 섹션 추가 (HTML `class` 이름 최대 5자).
- `bash install.sh`로 `~/.agents/rules/` 동기화.

## 결정
- 별도 규칙 파일 대신 기존 `coding.md`와 `ui.md`에 분산 배치.

## 검증
- `bash install.sh && diff -rq home/.agents/rules ~/.agents/rules` — 차이 없음, 정상 설치 확인.

## 남은 작업
- 없음.
