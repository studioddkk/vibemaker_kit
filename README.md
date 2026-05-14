# vibemaker_kit

> 바이브 메이커 (Vibe Maker) 부트캠프 스타터 키트
> Claude Code 스킬 2 + 커맨드 2 — 한 줄 자연어 설치

---

## 무엇이 들어있나

| 자산 | 분류 | 호출법 | 역할 |
|---|---|---|---|
| **update-claude-md** | 커맨드 | `/update-claude-md` | 코드베이스 스캔 → CLAUDE.md 자동 patch |
| **getdesign** | 스킬 | "노션 스타일로 만들어줘" 같은 자연어 | 브랜드 디자인 시스템 자동 다운로드 |
| **brainstorming** | 스킬 | `/brainstorming` 또는 자연어 | 한 질문씩 던지며 기획 강화 |
| **war-room** | 커맨드 | `/war-room` | 전문가 3~5명이 PRD 토론·검증 |

---

## 설치 — 한 줄 자연어 명령

**Claude Code 를 본인 프로젝트에서 켠 뒤** 아래 한 줄을 그대로 붙여넣으세요:

```
github.com/studioddkk/vibemaker_kit 의 skills/ 와 commands/ 폴더 안에 있는
파일들을 내 ~/.claude/ 에 그대로 복사해서 전역 설치해줘.
끝나면 어떤 게 설치됐는지 알려줘.
```

→ Claude Code 가 자동으로:
1. 이 리포를 임시 디렉토리에 git clone
2. `~/.claude/skills/` 에 스킬 폴더 2개 복사
3. `~/.claude/commands/` 에 커맨드 파일 2개 복사
4. 임시 디렉토리 정리
5. 설치 결과 보고

설치 후 Claude Code 를 한 번 재시작하면 4종 모두 활성화.

---

## 사용 예시

### update-claude-md (CLAUDE.md 자동 갱신)
```
/update-claude-md
```
또는 특정 영역만:
```
/update-claude-md 결제 흐름 부분만 다시 점검해줘
```

### getdesign (브랜드 디자인 자동 적용)
```
노션 스타일로 만들어줘
```
```
Vercel 디자인 시스템 가져와줘
```
→ `DESIGN.md` 가 자동으로 프로젝트 루트에 생성됨.

### brainstorming (기획 강화)
```
/brainstorming 1인 가구를 위한 가정식 레시피 구독 서비스
```
→ 한 질문씩 던지며 PRD 완성.

### war-room (전문가 토론)
```
/war-room 우리 결제 흐름을 Polar.sh 에서 Stripe 로 마이그레이션해야 할지
```
→ 3~5명 전문가가 토론·합의안 도출 → `docs/plans/` 에 저장.

---

## 전역 vs 프로젝트

이 키트는 **전역 설치** (`~/.claude/`) 가 기본. 어떤 프로젝트에서도 작동.

특정 프로젝트에만 적용하고 싶다면 `~/.claude/` 대신 그 프로젝트의 `.claude/` 디렉토리로 복사하면 됩니다 — Claude Code 에게 그렇게 시키면 됨:

```
github.com/studioddkk/vibemaker_kit 의 skills/ 와 commands/ 를
이 프로젝트의 .claude/ 에만 복사해줘.
```

---

## 라이선스

MIT — 자유롭게 복제·수정·배포 가능.

---

## 만든 사람

**바이브 메이커 (Vibe Maker)** — 클로드코드 1DAY 부트캠프
https://vibemaker.kr · https://www.latpeed.com/products/9yUWe

문제·개선 제안: GitHub Issue 또는 강의 슬랙.
