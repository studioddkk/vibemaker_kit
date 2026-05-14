---
description: "현재 코드베이스를 스캔해서 CLAUDE.md 의 정보(폴더 구조·기술 스택·핵심 결정)를 최신 상태로 패치한다. 코드는 자랐는데 CLAUDE.md 가 안 따라올 때 한 줄로 실행."
allowed-tools: Bash, Read, Edit, Write, Glob, Grep
---

# /update-claude-md — CLAUDE.md 주기 갱신

$ARGUMENTS

---

## 목적

코드베이스가 자라면 CLAUDE.md 에 적힌 폴더 구조·결정·기술 스택이 현실과 어긋난다. 이 명령은 **현재 코드베이스를 스캔해서 CLAUDE.md 를 patch (덮어쓰기 아닌 갱신)** 한다.

사용 예:
```
/update-claude-md
/update-claude-md 결제 흐름 부분만 다시 점검해줘
/update-claude-md dry-run
```

`$ARGUMENTS` 가 비어 있으면 전체 스캔. 채워져 있으면 그 범위만 집중 검사.

---

## 진행 절차

### Phase 1: 현재 CLAUDE.md 읽기
1. 프로젝트 루트의 `CLAUDE.md` 를 Read
2. 없으면 사용자에게 "CLAUDE.md 가 없어요. 새로 만들까요?" 확인
3. 있으면 섹션 구조 파악 — 보통 다음 섹션 포함:
   - 프로젝트 개요
   - 폴더 구조
   - 기술 스택
   - 핵심 결정·정책
   - 빌드·테스트 명령

### Phase 2: 코드베이스 팩트 수집

다음을 모두 확인:
| 영역 | 확인 방법 |
|---|---|
| 폴더 구조 | `ls -F` + 주요 디렉토리 1단계 탐색 |
| 기술 스택 | `package.json`, `pyproject.toml`, `Cargo.toml`, `requirements.txt` 등 |
| 환경 변수 | `.env.example` (있으면) — 키 이름만, 값은 절대 읽지 말 것 |
| 결제·인증 라이브러리 | `package.json` 의 dependencies 검색 (polar, stripe, supabase, next-auth 등) |
| 최근 커밋 5개 | `git log --oneline -5` |
| 미커밋 변경 | `git status -s` |

### Phase 3: Diff 작성

현재 CLAUDE.md vs 스캔 결과를 비교하여 다음 분류:

| 분류 | 처리 |
|---|---|
| **추가 필요** (코드에는 있는데 CLAUDE.md 에 없음) | patch 후보로 표시 |
| **제거 필요** (CLAUDE.md 에는 있는데 코드에 없음) | patch 후보로 표시 |
| **수정 필요** (양쪽 다 있는데 내용 다름) | patch 후보로 표시 |
| **유지** | 건드리지 않음 |

### Phase 4: 사용자 확인

patch 후보를 **diff 형태**로 보여주고 AskUserQuestion 으로 승인 받기:

```
다음 변경을 CLAUDE.md 에 반영할까요?

+ 추가: Polar.sh 결제 의존성 (package.json line 23)
- 제거: TossPayments 관련 메모 (코드에서 더 이상 사용 안 함)
~ 수정: 폴더 구조 "apps/" 항목 — recipe-club 외에도 landing/ 추가됨

[1] 모두 반영
[2] 선택 반영 (어떤 것?)
[3] 건너뛰기
```

### Phase 5: 실행

승인된 patch 만 Edit 으로 CLAUDE.md 에 반영. 한 번에 한 섹션씩.
**전체 덮어쓰기 금지** — 사람이 손으로 적은 메모, 주석, 강조 표시는 보존.

### Phase 6: 보고

```
✅ CLAUDE.md 갱신 완료
- 추가: 2건
- 제거: 1건
- 수정: 1건
- 유지: 12건

git diff CLAUDE.md 로 검토하세요.
필요 시 `git checkout CLAUDE.md` 로 되돌릴 수 있습니다.
```

---

## Iron Rules

1. **덮어쓰기 금지** — patch 형태로만 갱신. 사용자 메모/주석 보존
2. **승인 없이 쓰지 말 것** — Phase 4 사용자 확인 필수
3. **`.env` 값 읽지 말 것** — `.env.example` 의 키 이름만 참고
4. **추측 금지** — 코드에서 확인 안 된 내용은 CLAUDE.md 에 적지 말 것
5. **dry-run 지원** — `$ARGUMENTS` 에 "dry-run" 포함 시 Phase 5 건너뛰고 diff 만 출력

---

## $ARGUMENTS 패턴

- 빈 값 → 전체 스캔
- `dry-run` 포함 → diff 만 출력, 실제 변경 안 함
- 특정 영역 (예: "결제 흐름", "폴더 구조") → 그 섹션만 집중 갱신
- `--section <이름>` → 그 섹션만 갱신
