<p align="center">
  <img src="assets/icon.png" width="128" height="128" alt="Tome 아이콘" />
</p>

<h1 align="center">Tome</h1>

<p align="center">
  <strong>AI 기반 개발자용 통합 워크스페이스</strong>
</p>

<p align="center">
  노트 작성, 코드 편집, 터미널, Git, 프로젝트 관리를 하나의 프라이버시 중심 워크스페이스로 통합한 로컬 우선 데스크톱 애플리케이션입니다.
</p>

<p align="center">
  <a href="README.md">English</a> &middot;
  <a href="README.ja.md">日本語</a>
</p>

---

## 스크린샷

<p align="center">
  <img src="assets/screenshot-notes.png" width="100%" alt="Tome 노트 워크스페이스" /><br />
  <em>노트 &mdash; 프로젝트 노트와 공유 노트를 한 목록에서, 단축키 중심의 시작 화면</em>
</p>

<p align="center">
  <img src="assets/screenshot-claude-code.png" width="100%" alt="Tome 안에서 실행 중인 Claude Code 세션" /><br />
  <em>Claude Code &mdash; 에이전트 세션이 워크스페이스 안에서 실행되고 사이드바에서 전환</em>
</p>

<p align="center">
  <img src="assets/screenshot-terminal.png" width="100%" alt="Claude Code 와 내장 터미널을 나란히 배치한 화면" /><br />
  <em>분할 레이아웃 &mdash; Claude Code 세션과 내장 터미널을 한 창에 나란히</em>
</p>

## 주요 기능

### 에디터

- GFM 테이블, mermaid 다이어그램, 구문 강조를 지원하는 **마크다운 에디터**
- 100개 이상의 언어를 위한 LSP 지원 **코드 에디터**
- **분할 패널 편집** — 여러 파일을 나란히 보고 편집
- **초안 시스템** — 원본을 덮어쓰지 않고 작업 중인 내용을 자동 저장

### 터미널

- 다중 패널 분할(수평/수직)을 지원하는 **내장 터미널**
- 패널별 프로세스 실행 및 출력 캡처
- 분리 가능한 팝업 터미널 창

### Git 통합

- 스테이징/언스테이징 섹션이 있는 VS Code 스타일 Git 패널
- 브랜치 전환, 스태시 관리, 디프 뷰어

### 노트 및 지식 관리

- 무제한 중첩이 가능한 계층형 그룹 트리
- 그룹 간 드래그 앤 드롭 정리
- 프로젝트별 및 공유(글로벌) 노트 저장소
- 모든 콘텐츠 유형에 대한 전문 검색

### 프로젝트 관리

- 프로젝트별 격리가 적용된 다중 프로젝트 워크스페이스
- Git 상태 표시가 있는 파일 브라우저
- Redmine 통합 — 이슈, 시간 추적, 첨부 파일
- 캘린더 및 할 일 관리

### AI 지원

- 내장 AI 통합 (Claude, OpenAI)
- 컨텍스트 인식 콘텐츠 처리

### 보안 및 프라이버시

- **로컬 우선** — 모든 데이터가 사용자의 컴퓨터에 저장
- **암호화된 로컬 데이터베이스** (SQLCipher, AES-256)
- 텔레메트리 없음, 클라우드 동기화 불필요

### 추가 기능

- **이메일 클라이언트** (IMAP/SMTP)
- **CLI** — 자동화 및 스크립팅 지원
- **다중 창 워크스페이스** 및 세션 지속성
- 델타 업데이트를 지원하는 **자동 업데이터**
- **다국어 지원** — 한국어, 영어, 일본어

## 사용 설명서

기능별 사용법을 화면과 함께 설명합니다: **[사용 설명서](docs/manual/ko/README.md)**. [English](docs/manual/en/README.md), [日本語](docs/manual/ja/README.md) 도 있습니다.

## 지원 플랫폼

| 플랫폼 | 형식 |
|--------|------|
| macOS | `.dmg` |
| Windows | `.msi` / `.exe` |
| Linux | `.AppImage` / `.deb` |

[릴리스](https://github.com/zacostudio/tome/releases) 페이지에서 다운로드하세요.

## 라이선스

Copyright (c) Zaco Studio. All rights reserved.
