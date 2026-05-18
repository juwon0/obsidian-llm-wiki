---
title: LLM Wiki
type: concept
status: stable
sources:
  - https://x.com/karpathy
tags: [methodology, ai, knowledge-management]
created: 2026-05-18
updated: 2026-05-18
---

# LLM Wiki

> 이 노트는 **예시**. 실사용 시 삭제 또는 수정.

## 요약

[FACT] LLM Wiki 는 AI 가 관리하는 개인 업무 위키. 사용자가 원본 자료를 한 폴더에 모으면 LLM 이 읽고 주제별 마크다운 노트로 정리. 새 자료 추가 시 LLM 이 기존 위키와 링크·갱신.

## 정의

[FACT] Andrej Karpathy (전 OpenAI, 전 Tesla AI 헤드) 가 제안한 개인 지식 관리 방법론. Obsidian 같은 마크다운 기반 vault 와 LLM 을 결합.

## 핵심 속성

- **원본 불변** — Source 폴더의 원본은 절대 수정하지 않음. 추적성 보장.
- **AI 가공** — LLM 이 요약·연결·분류 담당
- **마크다운 기반** — 사람·AI 모두 읽기 쉬운 plain text
- **링크 그래프** — `[[backlink]]` 로 노트 간 양방향 연결
- **Agent.md** — LLM 행동 규칙을 외재화

## 왜 작동하는가

[ASSUMPTION] Markdown 은 LLM 친화 포맷이라 vault 통째로 컨텍스트로 줄 수 있다. Notion 같은 DB 기반 앱은 앱 종속이라 LLM 접근이 제한적.

[OPINION] 기존 노트 앱이 "지식의 무덤" 이 되는 이유는 입력·검색·유지보수 비용. AI 가 이 셋을 동시에 낮출 수 있어 처음으로 "Second Brain" 이 실용 단계 진입.

## 관련 개념

- [[Second Brain]] (Tiago Forte)
- [[PARA Method]]
- [[Zettelkasten]]
- [[RAG]] — 유사하지만 다른 접근

## 출처

- Andrej Karpathy 트윗 (2024~2025)
- 영상 자막 (BMT 프로젝트 `10 Source/` 참조)

## 변경 이력

- 2026-05-18: 신규 생성 (템플릿 예시)
