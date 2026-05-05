# Migration Case Study — Firebase → GCP Spanner

> Benchlink PMS의 12개 도메인 프로덕션 마이그레이션. **왜 옮겼는가** · **무엇을 남겼는가** · **DDL 결정** 의 기록.

---

## TL;DR

- **마이그레이션 트리거**: AI 기능(임베딩/응답 생성) 도입을 위해 Elasticsearch 연계가 필요했고, 이를 위해 Raw SQL · 정밀 인덱스 제어가 필수였음
- **결과**: 12개 도메인 / 460M rows / 30건 배치 / 3배 가속 / $600 ROI 300%
- **핵심**: Spanner는 ORM 부재 → 도메인별 SQL 빌더와 공통 모듈을 직접 설계

---

## 왜 Spanner인가 (실제 배경)

기술 부채 정리나 단순 성능 이슈가 아니라, **AI 파이프라인 도입의 데이터 계층 병목**이 직접적인 원인이었습니다.

```mermaid
%%{init: {'theme':'dark'}}%%
graph TD
    A[AI 기능 추진<br/>임베딩 처리 / 응답 생성] --> B{Firebase Data Connect로<br/>Elasticsearch 연계 가능?}
    B -->|❌| C[GraphQL 자동생성 스키마 한계]
    B -->|❌| D[마이크로 쿼리 설계 불가]
    B -->|❌| E[Raw SQL 작성 어려움]
    B -->|❌| F[인덱스 정밀 제어 불가]
    C & D & E & F --> G[Spanner 전환 결정]
    G --> H[정밀 SQL + 강력한 인덱싱<br/>+ 트랜잭션 + AI 파이프라인 통합]
    style G fill:#1a253d,stroke:#10b981
    style H fill:#1a253d,stroke:#10b981
```

| 우리가 흔히 듣는 잘못된 추정 | 실제 이유 |
|---|---|
| "460M rows라 Firebase가 느려서" | ❌ — 460M rows에서도 Firebase는 충분히 빠름 |
| "비용 절감" | ❌ — Spanner는 오히려 더 비쌈 |
| "GCP 통합" | △ — 부수적인 효과일 뿐 |
| **AI 임베딩/응답 파이프라인 도입을 위한 정밀 SQL · 인덱스 · ES 연계 필요** | ✅ — 진짜 이유 |

---

## 무엇을 남겼나 (선택적 마이그레이션)

```mermaid
graph TB
    subgraph "Before"
        F1[Firebase Auth] --> X1[❌ 제거]
        F2[Firebase Data Connect] --> X2[❌ Spanner로 전환]
        F3[Firebase Storage<br/>클라이언트 업로드] --> Y1[⚠️ 서버사이드<br/>Admin SDK 전환]
        F4[Firestore] --> Z1[✅ 일부 유지<br/>분산 락 / 아웃리치]
        F5[Firebase Analytics] --> Z2[✅ 그대로 유지]
        F6[Cloud Functions] --> Z3[✅ 그대로 유지]
    end
    
    style X1 fill:#1a253d,stroke:#f59e0b
    style X2 fill:#1a253d,stroke:#f59e0b
    style Y1 fill:#1a253d,stroke:#7c3aed
    style Z1 fill:#1a253d,stroke:#10b981
    style Z2 fill:#1a253d,stroke:#10b981
    style Z3 fill:#1a253d,stroke:#10b981
```

| 컴포넌트 | 처리 | 이유 |
|---|---|---|
| Firebase Auth | ❌ 제거 → JWT 자체 인증 | 토큰 정책 직접 통제, 의존성 제거 |
| Firebase Data Connect | ❌ Spanner로 전환 | Raw SQL 필요 |
| Firebase Storage | ⚠️ Admin SDK 서버 업로드 | 클라이언트 직접 업로드 → 보안 강화 |
| Firestore | ✅ 분산 락·아웃리치 제한용 유지 | NoSQL 강점 (TTL, 카운터)만 활용, 비용 최적화 |
| Firebase Analytics | ✅ 유지 | 분석 기능 호환 |
| Cloud Functions | ✅ 유지 | 서버리스 비즈니스 로직은 변경 불필요 |

→ **모놀리식 마이그레이션이 아닌 컴포넌트별 선택적 마이그레이션**.

---

## DDL · 쿼리 핵심 결정

### 1. Spanner는 ORM 부재 → SQL 빌더 직접 설계

| Firebase Data Connect | Spanner |
|---|---|
| GraphQL 스키마 자동 생성 | DDL 직접 작성 |
| 클라이언트 SDK 자동 호출 | `db.run({ sql, params })` 명시 |
| 조인/서브쿼리 표현 한계 | SQL 표현력 풀 |
| 인덱스 자동 | 인덱스 명시 설계 |

→ 도메인별 SQL 빌더 + 공통 `whereClause` · `params` 모듈을 만들어 중복 제거.

### 2. 인터리브 인덱스로 조인 없이 계층 쿼리

```sql
CREATE TABLE Expert (
  id STRING(36) NOT NULL,
  full_name STRING(200),
  email STRING(200),
  status STRING(20),
  created_at TIMESTAMP,
) PRIMARY KEY (id);

-- expert_experience를 Expert 안에 인터리브
CREATE TABLE expert_experience (
  expert_id STRING(36) NOT NULL,
  experience_id STRING(36) NOT NULL,
  company_name STRING(200),
  start_date DATE,
  end_date DATE,
) PRIMARY KEY (expert_id, experience_id),
  INTERLEAVE IN PARENT Expert ON DELETE CASCADE;
```

→ 같은 분산 키(`expert_id`) 안에 부모/자식이 물리적으로 함께 저장 → 조인 비용이 거의 없음.

### 3. STORING 절로 커버링 인덱스

```sql
CREATE INDEX idx_expert_status_created
  ON Expert(status, created_at DESC)
  STORING (full_name, email, tier);
```

| 조항 | 효과 |
|---|---|
| `(status, created_at DESC)` | 필터링(status) + 정렬(created_at) |
| `STORING (full_name, email, tier)` | 자주 SELECT되는 컬럼을 인덱스에 함께 저장 → 본 테이블 read 불필요 |

→ Read amplification 최소화.

### 4. 실제 운영 코드 — Expert 검색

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
        ORDER BY ee.start_date DESC LIMIT 1) AS latestCompany
    FROM expert e
    LEFT JOIN recruited_by rb ON rb.expert_id = e.id
    LEFT JOIN \`user\` u ON u.id = rb.user_id
    ${whereClause}
    LIMIT @limit OFFSET @offset
  `,
  params: spannerParams,
});
```

> Spanner에서 `user` 같은 예약어 테이블명은 백틱 필수.

---

## AI 마이그레이션 배치 전략

12개 도메인을 30건 배치로 분할. 각 배치는 평균 10~15개 파일 단위.

```mermaid
graph LR
    A[배치 분할<br/>10-15 파일] --> B[Backend 페르소나 활성화]
    B --> C[Dependency Blinding<br/>영향 파일만 컨텍스트 주입]
    C --> D[Raw SQL 작성<br/>SQL 빌더 활용]
    D --> E[ts-morph로 타입 마이그레이션]
    E --> F[State Machine<br/>batch_N.md 영속화]
    F --> G{Circuit Breaker<br/>에러 3회?}
    G -->|No| H[다음 배치]
    G -->|Yes| I[인간 핸드오버]
    style F fill:#1a253d,stroke:#10b981
```

자세한 방법론은 [AI Engineering Methodology](./methodology.md) 참고.

### 12개 도메인

| 도메인 | 비고 |
|---|---|
| Auth | JWT 자체 인증으로 전환 |
| Lookup | 정적 코드 테이블 |
| PmsUser | PMS 사용자 |
| Client | 고객사 |
| Expert | **460M rows · 핵심 테이블** |
| Project | 프로젝트 |
| Topic / Query | 컨설팅 주제 |
| Interview | 인터뷰 일정 |
| Invoice | 청구서 |
| Expert Payments | 전문가 페이먼트 |
| Interpreter Payments | 통역사 페이먼트 |
| Interpreter | 통역사 |

---

## 회고

| 잘한 것 | 배운 것 | 다음에 한다면 |
|---|---|---|
| 컴포넌트별 선택적 마이그레이션 (모든 걸 한꺼번에 옮기지 않음) | Firebase Storage는 **클라이언트 업로드 = 보안 위험**. 시작부터 Admin SDK가 정답. | DDL 변경은 모든 환경(dev/staging/prod) 동시 동기화 자동화 우선 |
| Spanner ORM 부재를 부담이 아닌 **정밀 통제 기회**로 활용 | 인터리브 인덱스는 **데이터 모델링 단계에서 결정**해야 — 이후 변경 비용이 큼 | Vector 컬럼 등 AI 친화 기능을 처음부터 스키마에 반영 |
| AI 도구를 단순 어시스턴트가 아닌 **시스템적 통제 대상**으로 본 관점 | 배치 상태 영속화는 **컨텍스트 소실에 대한 가장 강력한 방어** | 페르소나별 권한을 OS 레벨 디렉토리 권한으로 강제하는 방안 검토 |

---

[← Methodology](./methodology.md) · [→ Harness Boilerplate](./harness-introduction.md) · [메인 README](../README.md)
