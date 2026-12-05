---
date: 2026-12-05
status: done
tags: [rules, ui, vue, scss]
---

# 2026-12-05: Vue 작업 시 SCSS 전용 규칙 추가

## 목표
Vue 작업 시 CSS를 무조건 SCSS로 작성하도록 `home/.agents/rules/ui.md`에 규칙을 추가하고 `~/.agents/`에 배포한다.

## 변경 사항
- `home/.agents/rules/ui.md`: `## Vue Styling` 섹션 추가 (`<style lang="scss">` / `.scss` 강제).
- `bash install.sh`로 `~/.agents/rules/` 동기화.

## 검증
- `bash install.sh && diff -rq home/.agents/rules ~/.agents/rules` — 차이 없음, 정상 설치 확인.

## 남은 작업
- 없음.
