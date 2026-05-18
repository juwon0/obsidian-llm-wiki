# obsidian-llm-wiki

> AI 가 너의 두 번째 뇌가 되는 Obsidian Vault 템플릿
> *Obsidian Vault template where AI becomes your second brain*

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Template](https://img.shields.io/badge/GitHub-Template-2ea44f?logo=github)](https://github.com/juwon0/obsidian-llm-wiki/generate)
[![Stars](https://img.shields.io/github/stars/juwon0/obsidian-llm-wiki?style=social)](https://github.com/juwon0/obsidian-llm-wiki/stargazers)

[English](#english) · [한국어](#한국어)

---

## 한국어

### 이게 뭐야

Obsidian + LLM 으로 **개인 지식 위키**를 자동 관리하는 시스템. 회의록·리서치·결정사항을 한 폴더에 던지면 AI 가 읽고·요약하고·연결해서 위키 노트로 정리. 보고서·제안서 작성 시 AI 가 그 위키를 참조해 초안 생성.

영감: Andrej Karpathy 의 LLM Wiki 개념 + Johnny Decimal 폴더 구조.

### 핵심 원리

```
Source (원본 불변)
   │
   ▼  LLM 이 Agent.md 규칙대로 읽음
   │
Wiki (Concept/Entity/Fact/Analysis/Decision)
   │
   ▼  네가 요청
   │
Output (보고서·요약·분석)
   │
   ▼
사람이 검토·판단·편집 → 피드백 → Wiki 갱신
```

### 폴더 구조

| 폴더 | 역할 | 누가 씀 |
|---|---|---|
| `01 Inbox/` | 임시 수집함 (분류 전) | 사람 |
| `10 Source/` | 원본 자료 (불변 원칙) | 사람 |
| `30 Wiki/` | LLM 정리 지식 | LLM |
| ├ `Concept/` | 개념 정의 | LLM |
| ├ `Entity/` | 인물·회사·제품 | LLM |
| ├ `Fact/` | 검증된 사실 | LLM |
| ├ `Analysis/` | 분석·해석 | LLM |
| └ `Decision/` | 결정·합의 (ADR) | LLM |
| `50 Outputs/` | 산출물 (보고서·제안서) | LLM + 사람 |
| `99 System/` | 규칙·템플릿 | 사람 |
| ├ `Agent.md` | LLM 행동 규칙 | 사람 |
| └ `Templates/` | 노트 템플릿 | 사람 |

### 시작하기

1. 이 repo 를 "Use this template" 로 새 repo 생성 (또는 clone)
2. `git clone <your-repo>` 로 로컬에 복제
3. Obsidian 실행 → "Open folder as vault" → clone 한 폴더 선택
4. "Trust author and enable plugins" 클릭 → 권장 플러그인 자동 설치
5. Settings → Community plugins → 각 플러그인 API key 입력 (필요 시)
6. `99 System/Agent.md` 읽기 → LLM 컨텍스트로 던질 준비
7. `10 Source/` 에 원본 자료 투입 → LLM 에게 "Agent.md 규칙대로 Wiki 갱신" 요청

### 권장 플러그인

| 플러그인 | 용도 | 필수 |
|---|---|---|
| Templater | 노트 템플릿 자동 삽입 | ✅ |
| Dataview | 메타데이터 기반 쿼리 | ✅ |
| Smart Connections | 임베딩 기반 유사 노트 검색 | ⭕ |
| Copilot for Obsidian | Vault 내 LLM 채팅 | ⭕ |
| Tag Wrangler | 태그 정리 | ⭕ |

### 사용 패턴

**A. Claude Code / Claude Desktop 와 함께**
- Vault 폴더 째 Claude 에게 컨텍스트로 줌
- `Agent.md` 를 시스템 프롬프트로 사용

**B. Obsidian 플러그인 안에서**
- Copilot for Obsidian + Smart Connections 로 vault 내부 채팅
- API key 본인 키 사용

**C. ChatGPT / 기타**
- 필요 노트만 복붙 → 작업 후 결과 vault 에 저장

### 데이터 분리 원칙

- **이 repo (template):** 빈 구조 + 규칙만, public OK
- **너의 실제 vault:** 별도 폴더 + private repo (또는 git 미사용)
- API key·비공개 데이터 절대 commit 금지

### License

MIT

---

## English

### What is this

A self-managing **personal knowledge wiki** powered by Obsidian + LLM. Drop meeting notes, research, and decisions into one folder — AI reads, summarizes, and links them into structured wiki notes. When you need reports or proposals, AI drafts from that wiki.

Inspired by Andrej Karpathy's LLM Wiki concept + Johnny Decimal folder structure.

### Quick Start

1. Click "Use this template" → create new repo
2. `git clone <your-repo>`
3. Open folder as vault in Obsidian
4. Trust author + enable plugins
5. Configure plugin API keys
6. Read `99 System/Agent.md`
7. Drop sources into `10 Source/` → ask LLM to update Wiki per Agent.md rules

### Folder Structure

See Korean section above (folder names are identical).

### License

MIT
