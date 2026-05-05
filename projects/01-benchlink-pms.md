# Benchlink PMS — admin v1 → v2 → v3

> Firebase에서 GCP Spanner로 12개 도메인을 마이그레이션. AI 코딩 워크플로우(HDD)를 직접 설계해 3개월 분량을 1개월에 완수.

| 항목 | 내용 |
|---|---|
| 회사 | 주식회사 벤치링크 |
| 기간 | 2024.07 — 2026.04 |
| 역할 | 테크 리드 · 마이그레이션 설계 · AI 워크플로우 도입 |
| 스택 | Next.js 14 · TypeScript · GCP Spanner · Firebase · Cloud Functions · Cloud Tasks · AWS · Claude Code |
| 코드 | NDA · 비공개 (핵심 코드 스니펫 아래 공개) |

---

## TL;DR

- **12개 도메인 / 460M rows / 30건 배치** 마이그레이션
- **3개월 예상 → 1개월 완수 (3배 가속)**, $600 투자로 ROI 약 300%
- Firebase Data Connect (GraphQL 자동생성) → Spanner Raw SQL (직접 설계)로 전환
- 본인이 설계한 [HDD 방법론](../ai-engineering/harness-introduction.md)으로 모든 배치 처리

---

## Problem — 왜 마이그레이션해야 했나

```mermaid
%%{init: {'theme':'dark'}}%%
graph TD
    A[AI 기능 개발 추진<br/>임베딩 처리 / 응답 생성] --> B[Elasticsearch 연계 필요]
    B --> C{Firebase Data Connect로<br/>가능한가?}
    C -->|No| D[GraphQL 자동생성 스키마 한계]
    C -->|No| E[마이크로 쿼리 설계 불가]
    C -->|No| F[Raw SQL 작성 불가]
    D & E & F --> G[Spanner 전환 결정]
    style G fill:#1a253d,stroke:#10b981
    style C fill:#1a253d,stroke:#f59e0b
```

| 문제 | 상세 |
|---|---|
| **AI 파이프라인 도입 한계** | AI 기능(임베딩/응답 생성) 개발 추진 중 Firebase의 JSON 기반 DB 핸들링으로는 Elasticsearch 연계가 어려움 — 마이크로 쿼리 설계, Raw SQL 작성, 인덱스 정밀 제어 모두 불가 |
| **GraphQL 스키마 표현 한계** | Firebase Data Connect는 복잡한 조인·서브쿼리·조건부 필터링을 표현할 수 없음 |
| **460M rows 규모** | Expert 테이블의 대규모 데이터에 대한 인덱스 정밀 제어가 필수 |
| **컴포넌트 결합도** | Firebase Storage·Firestore·Cloud Functions·Auth 의존도가 높아 마이그레이션 시 도미노 효과 우려 |

---

## Action — 어떻게 해결했나

### 1. Before / After 아키텍처

#### Before — Firebase Data Connect 기반

```mermaid
graph LR
    A[Next.js App Router] --> B[Firebase Data Connect<br/>GraphQL 자동 생성]
    B --> C[Cloud SQL<br/>PostgreSQL]
    A --> D[Cloud Functions]
    A --> E[Firestore<br/>분산 락 / 아웃리치]
    A --> F[Firebase Auth]
    A --> G[Firebase Storage<br/>클라이언트 업로드]
```

#### After — GCP Cloud Spanner 기반

```mermaid
graph LR
    A[Next.js App Router] --> B[Cloud Spanner<br/>인터리브 인덱스 + STORING 절]
    A --> C[Cloud Functions]
    A --> D[Cloud Tasks<br/>비동기 파이프라인]
    A --> E[Firestore<br/>분산 락 / 아웃리치 유지]
    A --> F[JWT 자체 인증]
    A --> G[Firebase Storage<br/>Admin SDK 서버 업로드]
    style B fill:#1a253d,stroke:#10b981
    style F fill:#1a253d,stroke:#10b981
    style G fill:#1a253d,stroke:#10b981
```

### 2. 컴포넌트별 마이그레이션 전략

| 컴포넌트 | Before | After | 이유 |
|---|---|---|---|
| **DB** | Firebase Data Connect + Cloud SQL | GCP Spanner | Raw SQL · 인덱스 제어 · AI 파이프라인 통합 |
| **Auth** | Firebase Auth | JWT 기반 자체 인증 | 의존성 제거, 토큰 정책 직접 통제 |
| **Storage** | 클라이언트 업로드 | 서버사이드 Admin SDK | 보안 강화 |
| **Firestore** | 전 기능 사용 | 분산 락 · 아웃리치 제한용 유지 | NoSQL 강점만 활용, 비용 최적화 |
| **Functions** | 그대로 | 그대로 | 서버리스 비즈니스 로직 유지 |
| **Analytics** | 그대로 | 그대로 | 분석 기능 호환 유지 |

### 3. AI 코딩 워크플로우(HDD) 도입

12개 도메인을 30건 배치로 분할해 [HDD 방법론](../ai-engineering/harness-introduction.md)으로 처리:

```mermaid
graph TD
    A[배치 분할<br/>10~15 파일/배치] --> B[Persona Isolation<br/>Backend 페르소나]
    B --> C[Dependency Blinding<br/>영향 파일만 컨텍스트]
    C --> D[Raw SQL 작성<br/>SQL 빌더 + 공통 모듈]
    D --> E[State Machine<br/>batch_N.md 영속화]
    E --> F{Circuit Breaker<br/>에러 3회?}
    F -->|No| G[다음 배치]
    F -->|Yes| H[인간에게 핸드오버]
```

---

## Result — 임팩트

```mermaid
%%{init: {'theme':'dark'}}%%
pie title 12개 마이그레이션 도메인
    "Auth" : 1
    "Lookup" : 1
    "PmsUser" : 1
    "Client" : 1
    "Expert" : 1
    "Project" : 1
    "Topic/Query" : 1
    "Interview" : 1
    "Invoice" : 1
    "Expert Payments" : 1
    "Interpreter Payments" : 1
    "Interpreter" : 1
```

| 지표 | 결과 |
|---|---|
| 마이그레이션 도메인 | **12개** 100% 완료 |
| Expert 테이블 규모 | **460M rows** |
| AI 마이그레이션 배치 | **30건** |
| 가속 효과 | **3배** (3개월 → 1개월) |
| 투자 비용 | **$600** (Claude Code CLI) |
| ROI | **약 300%** |
| 사내 영향 | Vibe Coding · HDD 방법론 표준화 및 전파 |

---

## 핵심 코드 (실제 운영)

### Spanner Raw SQL — Expert 검색

> **Spanner는 ORM 부재** → 도메인별 SQL 빌더와 공통 `whereClause` · `params` 모듈을 직접 설계.

```typescript
// experts.ts — 서버 액션
const [rows] = await db.run({
  sql: `
    SELECT
      e.id,
      e.full_name,
      e.email AS primaryEmail,
      e.tier,
      (SELECT COUNT(*) FROM interview i
        WHERE i.expert_id = e.id
          AND i.interview_status = 'Completed') AS completedInterviews,
      (SELECT ee.company_name FROM expert_experience ee
        WHERE ee.id = e.id
        ORDER BY ee.start_date DESC LIMIT 1) AS latestCompany,
      (SELECT CAST(ee.start_date AS STRING) FROM expert_experience ee
        WHERE ee.id = e.id
        ORDER BY ee.start_date DESC LIMIT 1) AS latestStartDate
    FROM expert e
    LEFT JOIN recruited_by rb ON rb.expert_id = e.id
    LEFT JOIN \`user\` u ON u.id = rb.user_id
    ${whereClause}
    LIMIT @limit OFFSET @offset
  `,
  params: spannerParams,
});
```

### 인덱스 설계 — STORING 절로 커버링 인덱스

```sql
CREATE INDEX idx_expert_status_created
  ON Expert(status, created_at DESC)
  STORING (full_name, email, tier);
```

→ 필터링 + 정렬 + 자주 SELECT되는 컬럼을 인덱스에 함께 저장 (read amplification 최소화).

### AI 마이그레이션 배치 상태 영속화

> 컨텍스트 소실에도 100% 복원 가능한 배치 상태 파일.

```yaml
---
batch_id: 21A
domain: Expert
status: COMPLETED
assigned_persona: Backend
files_touched:
  - apps/web/app/actions/experts.ts
  - apps/web/lib/spanner/where-builder.ts
  - apps/web/api/expert-suggestion-results/[id]/route.ts
dynamic_rules:
  - "expert.full_name 은 SELECT 시 항상 포함"
  - "Spanner는 \`user\` 테이블명 백틱 필수"
ddl_changes:
  - "CREATE INDEX idx_expert_status_created ON Expert(status, created_at DESC) STORING (full_name, email, tier)"
---
```

자세한 방법론: [AI Engineering Methodology](../ai-engineering/methodology.md)

---

## 관련 프로젝트 (벤치링크 내 다른 작업)

| 프로젝트 | 스택 | 핵심 |
|---|---|---|
| **Benchlink 전문가 등록 웹폼** | Next.js · Firebase · SendGrid · Twilio | PMS 링크 발급 → 글로벌 전문가가 자동 국가 감지 / OTP 인증 / 한국·해외 결제 분기로 셀프 등록 |
| **Benchlink RN WebView 웹앱** | React 18 · Redux Toolkit · Vite | RN WebView 안에서 동작 — postMessage 25개 지점, Drawer 19종 동기화, Pull-to-Refresh 등 네이티브급 UX |
| **BenchFind Chrome Extension** | MV3 · Plasmo · React | LinkedIn Sales Navigator 자동 수집 — 항목당 900~1,000ms 랜덤 딜레이, 클릭 체인 시뮬레이션으로 봇 감지 회피 |
| **fompet (별도 페이지)** | Flutter · Vue 3 · BLE | [fompet 케이스 스터디](./04-fompet.md) |

---

## 회고

- **잘한 것**: AI 도구를 단순 어시스턴트가 아닌 **시스템적 통제 대상**으로 본 관점. 프롬프트가 아니라 정책 문서 + AST 강제 + 상태 머신으로 품질을 보장한 게 핵심.
- **배운 것**: Spanner ORM 부재는 단점이라기보다, **공통 SQL 빌더 모듈**을 잘 설계하면 오히려 정밀 통제가 쉬움.
- **확장**: 같은 HDD 방법론을 외주 작업용 [보일러플레이트](../ai-engineering/harness-introduction.md)로 일반화해 오픈소스화 준비 중.

---

[← 전체 프로젝트로 돌아가기](../README.md#-프로젝트-케이스-스터디)
