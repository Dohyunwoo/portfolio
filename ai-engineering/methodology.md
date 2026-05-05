# AI Engineering Methodology

> 도현우의 AI 코딩 워크플로우 실전 도입 케이스 — 단순 어시스턴트가 아닌 "가상 IT 조직"으로 운용하기까지.

---

## TL;DR

| | |
|---|---|
| 원칙 | "AI의 출력 품질은 프롬프트의 길이가 아니라, 시스템이 가하는 제약(Harness)의 강도에 비례한다" |
| 결과 | 3개월 분량 마이그레이션을 1개월에 완수 (3배 가속), $600 / ROI 약 300% |
| 산출 | [HDD(Harness-Driven Development) 보일러플레이트](./harness-introduction.md) — 10개 정책 문서 + 5개 템플릿 + .cursorrules |

---

## 왜 만들게 되었나

### 1. 프롬프트는 규칙이 아니다

> "이 코드를 수정할 때 기존 컨벤션을 지켜줘" — AI에게는 단순한 요청일 뿐.

새로운 컨텍스트 창이 열리면 AI는 이전의 모든 약속을 망각합니다. 진정한 통제는 **"규칙을 어기면 컴파일 자체가 불가능한 환경"** 을 구축하는 것이었습니다.

### 2. AI의 자유도는 품질의 적

```mermaid
%%{init: {'theme':'dark'}}%%
graph LR
    A[AI 자유도 ↑] --> B[창의성 ↑]
    A --> C[환각 ↑]
    A --> D[에이전트 표류 ↑]
    C & D --> E[멀쩡한 코드 손상]
    style A fill:#1a253d,stroke:#f59e0b
    style E fill:#1a253d,stroke:#f59e0b
```

코드베이스가 수만 줄을 넘어서면 AI는 관련 없는 파일을 탐색하다가 멀쩡한 코드를 망가뜨리기 시작합니다. **자유도를 물리적으로 제한**하는 게 답이었습니다.

### 3. 1인 개발자에게 필요한 건 지치지 않는 팀

PM, 디자이너, 백엔드, 프론트엔드, QA, 마케터를 동시에 고용할 수 없다면, AI가 그 역할들을 수행하게 만들어야 합니다. 단, 각 역할이 타 역할의 영역을 침범하지 못하도록 **격리된 권한**을 부여해야만 시스템이 붕괴하지 않습니다.

---

## 도입 후 AI 핸들링 — 5가지 통제 정책

### 🔒 1. Persona Isolation (페르소나 격리)

| 페르소나 | 주요 역할 | 허가 경로 | 절대 금지 |
|---|---|---|---|
| 🧑‍💼 PM | PRD 작성, 배치 분할 | `docs/` | 모든 코드 파일 수정 |
| 🎨 Designer | UI 스펙, 컴포넌트 명세 | `docs/UI_SPEC.md` | 비즈니스 로직 관여 |
| 🗄️ Backend | 스키마 설계, API 설계 | `dataconnect/`, `functions/` | `src/app/`, `src/features/` |
| 💻 Frontend | React/Next.js 구현 | `src/app/`, `src/features/`, `src/shared/` | 스키마 수정, 타입 추론 |
| 🕵️ QA | 에러 진단, 수정 계획 | 읽기 전용 + `docs/` | 모든 코드 직접 수정 |
| 🚀 Marketing | SEO, 기술 블로그, 릴리즈 노트 | `docs/marketing/` | 코드 및 인프라 |

→ AI는 작업 단계에 따라 지정된 페르소나를 채택하고, 허가된 파일 경로 외에는 **물리적으로 접근 불가**.

### 🕶️ 2. Dependency Blinding (시야 차단)

AI가 전체 코드베이스를 자유 탐색하는 것을 원천 차단. 코드 수정 전 정확히 영향받는 파일만 컨텍스트에 주입.

```bash
# 단일 파일 변경 시 영향 파악
npx depcruise src --focus "src/components/Portfolio/Card.tsx" \
  --output-type json | jq -r '.modules[].source'

# 스키마 변경 시 영향 파악
npx depcruise src --include-only "^src/(components|hooks|app)" \
  --focus "src/generated/graphql.ts" \
  --output-type json | jq -r '.modules[] | select(.dependents | length > 0) | .source'

# 특정 심볼(타입, 함수) 사용처 탐색
ast-grep --pattern 'PortfolioCardProps' --lang tsx
```

### 🔧 3. AST 기반 코드 변환 강제

```mermaid
graph LR
    A[리팩토링 필요] -->|❌ 금지| B[AI가 텍스트 편집]
    A -->|✅ 강제| C[ts-morph AST 스크립트]
    B --> D[괄호 누락 / 오탈자 / 타입 오류]
    C --> E[기계가 기계 코드를 변환<br/>문법 오류 물리적 차단]
    style B fill:#1a253d,stroke:#f59e0b
    style E fill:#1a253d,stroke:#10b981
```

2개 이상 파일에 걸친 타입/Props/시그니처 변경은 반드시 `ts-morph` 스크립트로만.

### 🔄 4. State Machine — 배치 상태 영속화

모든 작업을 10~15개 파일 단위 원자적 배치(Atomic Batch)로 분절하고 `.md` 상태 파일로 영속화.

```yaml
---
batch_id: 21A
domain: Expert
status: COMPLETED
assigned_persona: Backend
files_touched:
  - apps/web/app/actions/experts.ts
  - apps/web/lib/spanner/where-builder.ts
dynamic_rules:
  - "expert.full_name 은 SELECT 시 항상 포함"
ddl_changes:
  - "CREATE INDEX idx_expert_status_created ON Expert(status, created_at DESC) STORING (full_name, email, tier)"
---
```

→ AI 컨텍스트가 소실되어도 상태 파일을 읽으면 이전 작업의 결정사항·컨벤션을 **100% 복원**.

### ⚡ 5. Circuit Breaker — 무한 루프 차단

동일한 에러에 대한 AI 자체 수정 시도를 **3회로 물리적 제한**. 초과 시 작업을 즉시 중단하고 구조화된 핸드오버 보고서를 출력합니다.

```
[🚨 CIRCUIT BREAKER TRIGGERED — HUMAN HANDOVER REQUIRED]
시도 횟수      : 3/3
실패 단계      : [build/lint/test/e2e]
에러 메시지    : [full error text]
영향 파일      : [list]
근본 원인 추정 : [analysis]
권장 조치      : [next steps for human]

# Do not retry without explicit human instruction.
```

---

## 적용 결과 — Benchlink PMS 마이그레이션 실전 검증

```mermaid
%%{init: {'theme':'dark'}}%%
graph LR
    A[3개월 예상] -->|HDD 도입| B[1개월 완수]
    B --> C[3배 가속]
    style A fill:#1a253d,stroke:#f59e0b
    style B fill:#1a253d,stroke:#10b981
    style C fill:#1a253d,stroke:#389bff
```

| 지표 | 결과 |
|---|---|
| 가속 효과 | **3배** (3개월 → 1개월) |
| 투자 비용 | **$600** (Claude Code CLI) |
| ROI | **약 300%** |
| 처리량 | **12개 도메인 · 30건 배치** |
| 사내 영향 | Vibe Coding · HDD 방법론 표준화 및 전파 |

자세한 마이그레이션 케이스는 [Migration Case Study](./migration-case-study.md) 참고.

---

## 핵심 교훈 (3개)

| 교훈 | 의미 |
|---|---|
| **하네스 없는 AI는 자유도가 높을수록 품질 저하** | 창의성과 통제력은 트레이드오프. 프로덕션에서는 통제력이 우선. |
| **배치 분절 + 상태 영속화가 핵심 3종 중 2개** | 컨텍스트 소실은 AI 코딩의 가장 큰 적. 작업 단위를 잘게 쪼개고 상태를 파일로 영속화하면 해결됨. |
| **Circuit Breaker는 필수, 옵션이 아님** | AI가 같은 에러를 4번째 수정하기 시작하면 **반드시 인간이 개입해야 함**. 무한 루프는 비용·시간·코드 품질 모두를 파괴. |

---

## 다음 단계

이 방법론을 **외주 작업용 보일러플레이트**로 일반화한 결과물이 [AI Harness Boilerplate](./harness-introduction.md)입니다.

- 10개 정책 문서 (`harness/00_PERSONA_COWORK.md` ~ `09_AUTOMATION_PIPELINE.md`)
- 5개 템플릿 (PRD / UI_SPEC / Batch / Handover / Service Discovery)
- `.cursorrules` AI "헌법" 파일
- n8n + Claude API 외주 자동화 파이프라인

---

[← 메인 README로](../README.md) · [→ Migration Case Study](./migration-case-study.md) · [→ Harness Boilerplate](./harness-introduction.md)
