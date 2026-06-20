---
name: getdesign
description: "사용자가 '노션 스타일로', 'Vercel처럼', 'Stripe 같이', 'Apple 느낌', 'Linear 디자인으로' 등 특정 브랜드/제품의 디자인 시스템을 적용해달라고 할 때 사용. 해당 브랜드의 DESIGN.md 가이드를 인터넷에서 가져와 현재 프로젝트 루트에 저장하여 코딩 에이전트가 그 가이드를 따르도록 세팅한다."
---

# getdesign — 브랜드 디자인 가이드 자동 적용

## 언제 발동하나

사용자 메시지에 다음 패턴이 있으면 자동 발동:

- "**[브랜드명]** 스타일로 만들어줘"
- "**[브랜드명]** 처럼 디자인해줘"
- "**[브랜드명]** 같은 느낌"
- "**[브랜드명]** 디자인 시스템 따라"
- "DESIGN.md 가져와줘 — [브랜드명]"

**브랜드명 예시**: Vercel, Stripe, Notion, Linear, Figma, Supabase, Raycast, Airbnb, Apple, Spotify, Shopify, Tesla, BMW, Ferrari, Claude, Anthropic, ChatGPT 등

---

## 동작 순서

### Step 1: 브랜드 추출
사용자 메시지에서 브랜드 이름을 추출. 한글/영문/공백 정규화:
- "노션" → "notion"
- "버셀" → "vercel"
- "스트라이프" → "stripe"

### Step 2: DESIGN.md 소스 조회

다음 우선순위로 시도:

1. **VoltAgent/awesome-design-md 컬렉션** (1순위)
   - URL 패턴: `https://raw.githubusercontent.com/VoltAgent/awesome-design-md/main/design-md/{brand}/DESIGN.md`
   - 약 70+ 브랜드 지원 (vercel, stripe, notion, linear, figma, supabase, raycast, airbnb, apple, bmw, ferrari, tesla, spotify, shopify, claude 등)

2. **브랜드 공식 디자인 시스템 페이지** (2순위)
   - 예: developer.apple.com/design/human-interface-guidelines
   - WebFetch 으로 가져와서 핵심 가이드라인 요약

3. **Perplexity / WebSearch 폴백** (3순위)
   - "[브랜드명] design system principles colors typography spacing" 검색
   - 상위 결과 종합하여 DESIGN.md 형태로 합성

### Step 3: 다운로드 + 저장

가져온 DESIGN.md 를 프로젝트 루트의 `DESIGN.md` 로 저장:

```
프로젝트 루트/
├── DESIGN.md     ← 여기
├── package.json
└── ...
```

이미 `DESIGN.md` 가 있으면 사용자에게 확인:
- "기존 DESIGN.md 가 있어요. 덮어쓸까요? [덮어쓰기 / 백업 후 교체 / 취소]"

### Step 4: CLAUDE.md 연동 안내

생성/갱신 후 다음 메시지 출력:

```
✅ DESIGN.md 가 프로젝트 루트에 생성되었습니다.

이제부터 컴포넌트·페이지 작업 시 자동으로 이 가이드를 따릅니다.
CLAUDE.md 에 다음 한 줄을 추가하면 더 확실히 적용됩니다:

> 디자인 작업 시 항상 DESIGN.md 를 먼저 참조할 것.

추가할까요? [예 / 아니오]
```

---

## DESIGN.md 표준 구조

가져온 가이드는 다음 구조로 정규화:

```markdown
# [브랜드명] Design System

## 1. 디자인 원칙
[3~5개 원칙]

## 2. 컬러 팔레트
- Primary: #...
- Secondary: #...
- Background: #...
- Text: #...

## 3. 타이포그래피
- 본문: [폰트, 사이즈, 자간]
- 헤딩: [폰트, 사이즈, 라인 높이]

## 4. 스페이싱·레이아웃
- 그리드: ...
- 컨테이너 max-width: ...
- 간격 스케일: 4 / 8 / 16 / 24 / 32 / 48 / 64

## 5. 컴포넌트 패턴
- 버튼: [primary, secondary, ghost]
- 카드: [그림자, 라운드, 패딩]
- 폼: [라벨, 인풋, 에러]

## 6. 모션·인터랙션
- 트랜지션 duration: ...
- easing: ...
- hover 상태: ...
```

---

## Iron Rules

1. **로컬 파일 우선** — 이미 프로젝트에 `DESIGN.md` 가 있으면 함부로 덮어쓰지 말 것 (Step 3 의 확인)
2. **백업 권장** — 덮어쓸 때 `DESIGN.md.bak` 자동 생성
3. **출처 명시** — 가져온 가이드 맨 위에 `> 출처: [URL]` 한 줄 추가
4. **저작권 존중** — 공식 디자인 시스템 페이지 인용 시 출처 명시 필수
5. **한국어 번역** — 영문 가이드는 한국어로 자연스럽게 번역, 컬러/폰트 값은 원본 유지

---

## 예시 시나리오

### 시나리오 A — "노션 스타일로 만들어줘"
1. "노션" → "notion" 정규화
2. `https://raw.githubusercontent.com/VoltAgent/awesome-design-md/main/design-md/notion/DESIGN.md` 시도
3. 성공 → 다운로드 → `DESIGN.md` 저장
4. "DESIGN.md 생성됨. CLAUDE.md 에 참조 추가할까요?"

### 시나리오 B — "테슬라 같은 느낌으로"
1. "테슬라" → "tesla"
2. VoltAgent 시도 → 성공 (tesla 지원됨)
3. 한국어 번역 후 저장
4. 자동으로 컬러 (블랙 + 화이트 + 미니멀) + 산세리프 폰트 채택

### 시나리오 C — 알려지지 않은 브랜드 ("xyz-startup")
1. VoltAgent 실패 → 공식 디자인 페이지 검색 시도 → 없음
2. Perplexity 폴백: "xyz-startup design system" 검색
3. 결과 종합 → "공식 디자인 가이드를 찾을 수 없어 일반 미니멀 가이드를 임시 적용했습니다. 직접 수정 가능합니다." 알림
