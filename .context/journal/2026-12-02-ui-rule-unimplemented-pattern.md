---
date: 2026-12-02
status: done
tags: [rules, ui]
---

# 2026-12-02: `ui.md` 규칙 신설 (미구현 컴포넌트 대각선 배경 표시)

## 목표
화면 작업 시 레이아웃에는 존재하지만 아직 구현되지 않은 컴포넌트에 대각선 무늬 배경을 적용하는 공통 규칙을 저장소에 추가하고 `~/.agents/`에 배포한다.

## 배경
`coding.md`는 언어·도메인 무관 코딩 규율, `code-structure`는 구조·SSOT 전용, `design-sync`는 디자인 변경 반영 전용이므로, 일반 화면 작업에도 공통으로 적용할 UI 규칙 파일이 필요했다.

## 변경 사항
- `home/.agents/rules/ui.md` 신설:
  - 의도적으로 미구현인 플레이스홀더 컴포넌트에 대각선 무늬 배경 적용.
  - 요청된 구현을 생략하는 용도로 오용 금지.
  - 기존 프로젝트 스타일 우선 재사용, 없으면 공유 스타일 1곳에 정의(`repeating-linear-gradient(-45deg, ...)`).
  - 가독성 유지 및 구현 완료 시 제거.
- `.context/ARCHITECTURE.md`에 `home/.agents/rules/ui.md` 항목 추가.
- `bash install.sh` 실행으로 `~/.agents/rules/ui.md` 배포.

## 결정
- 여러 프로젝트의 일반 화면 작업에도 선택 적용할 수 있도록 `home/.agents/rules/ui.md`로 분리했다.

## 검증
- `bash install.sh` 실행 및 `~/.agents/rules/ui.md` 설치 확인.

## 남은 작업
- 없음.
