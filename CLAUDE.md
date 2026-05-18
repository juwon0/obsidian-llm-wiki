# CLAUDE.md

이 repo 에서 Claude Code 와 작업할 때 따를 규칙. 짧게 유지 (~60 줄).

## 1. Bilingual 문서

사용자향 문서는 **한·영 병기** 필수:
- `README.md`, `99 System/Agent.md`, `99 System/Templates/*.md`
- 구조: 영어 섹션 + `---` + 한국어 섹션 (또는 anchor 링크로 분기)
- 내부 메모 (`HANDOFF.md`, 개인 노트) 는 한국어 OK
- 새 문서 추가 시: 영어 먼저 작성 → 한국어 번역 병기

## 2. README/구조 레퍼런스

전체 양식·구조 변경은 **star 높은 PKM/Obsidian 템플릿**을 참고:
- `obsidian-starter-kit`, `LYT-Kit`, `Karpathy LLM Wiki` 류
- 새 섹션 추가 전 1–2개 레퍼런스 확인 후 결정
- 임의 양식 도입 금지 — 검증된 패턴 우선

## 3. Vault 철학 (고정 — 변경 금지)

1. **Source 불변** — `10 Source/` 원본 절대 수정 금지. 가공은 Wiki 에서만
2. **Wiki 5분류** — Concept / Entity / Fact / Analysis / Decision
3. **YAML frontmatter + Markdown** — LLM 친화 포맷 유지
4. **출력 5원칙** — 요약 우선 / 추론 단계 노출 / 출처 인용 / 시각화 / `[FACT]·[ASSUMPTION]·[OPINION]` 라벨
5. **Agent.md = 시스템 프롬프트** — LLM 행동 규칙서

## 4. 커밋·PR 컨벤션

- **Conventional Commits** — `feat:`, `fix:`, `docs:`, `chore:`, `refactor:`
- 본문은 "why" 중심, 1–2 문장
- **금지**: `Co-Authored-By: Claude`, `🤖 Generated with Claude Code`, Claude 관련 언급 일체
- PR 설명도 동일 규칙

## 5. 템플릿 정합성 — 실 vault 물리 분리 (강제)

이 repo 는 **빈 공개 템플릿 vault** — 실데이터 일체 금지.

**강제 규칙:**
- 실제 vault 는 **별도 디렉터리**에 위치 (권장: `~/Desktop/Kdl/Vault/personal/`)
- 이 repo 루트 내 회사·개인 데이터 폴더 생성 금지 — gitignore 만으로 격리 시도 금지 (실수 1회 = public 영구 노출)
- 이 repo 루트에 `vault-real/`, `_private/`, `private/`, `personal/` 같은 데이터 폴더 만들지 말 것
- `01 Inbox/`, `10 Source/`, `50 Outputs/` → `.gitkeep` 외 비우기
- `30 Wiki/Concept/_example-llm-wiki.md` 만 예시로 유지 (다른 예시 추가 금지)

**근거:** Obsidian/MCP/sync 가 git 무관 → gitignore 가 약한 방어선. 물리 분리만이 안전.

## 6. 금지 파일

다음은 절대 커밋 금지:
- `.obsidian/workspace.json`, `.obsidian/workspace-mobile.json` (개인 상태)
- `.trash/`, `.DS_Store`
- `HANDOFF.md` (개인 메모, `.gitignore` 처리됨)
- 회사 (KoreaDeep) 관련 데이터·문서 — 이 repo 는 개인 프로젝트
- Jira·Confluence·Slack·내부 GitHub 등에서 가져온 본문·코멘트·티켓 — 무조건 별도 vault (`~/Desktop/Kdl/Vault/personal/`) 로만

## 7. 라이선스

- MIT, Copyright holder: `juwon` (개인) — 회사명 표기 금지
- `LICENSE` 수정 시 holder 이름 유지
