# AI Harness Boilerplate (HDD)

> **Harness-Driven Development** — 1인 개발자가 AI를 단순 어시스턴트가 아닌 완벽하게 통제된 가상 IT 조직(Virtual Org)으로 운용하기 위한 Vibe Coding 운영체제.

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg?style=flat-square)](https://opensource.org/licenses/MIT)
[![Methodology](https://img.shields.io/badge/Methodology-HDD-orange.svg?style=flat-square)](#)
[![AI Framework](https://img.shields.io/badge/AI%20Harness-Strict%20Mode-red.svg?style=flat-square)](#)
[![Stack](https://img.shields.io/badge/Stack-Next.js%20%7C%20Firebase%20DC-black?style=flat-square)](#)
[![Agent](https://img.shields.io/badge/Agent-Claude%20Code%20%7C%20Cursor-purple?style=flat-square)](#)

> **"AI의 출력 품질은 프롬프트의 길이가 아니라, 시스템이 가하는 제약(Harness)의 강도에 비례한다."**

---

## 한 줄 소개

`ai-harness-boilerplate`는 1인 개발자가 AI를 **완벽하게 통제된 가상 IT 조직**으로 운용하기 위한 Vibe Coding 운영체제이자, **HDD(Harness-Driven Development)** 방법론의 공식 보일러플레이트입니다.

| | |
|---|---|
| 다운로드 | [Live Site Downloads](https://jmaes-portfolio.vercel.app/downloads) |
| 라이선스 | MIT |
| 검증 사례 | [Benchlink PMS Firebase → Spanner 마이그레이션](../projects/01-benchlink-pms.md) — 3배 가속 |
| 관련 문서 | [Methodology](./methodology.md) · [Migration Case Study](./migration-case-study.md) |

---

## 프레임워크 구성

```
ai-harness-boilerplate/
├── .cursorrules                    # AI 에이전트 절대 지시서 (헌법)
├── README.md
│
├── harness/                        # 하네스 핵심 정책 문서 (10개)
│   ├── 00_PERSONA_COWORK.md        # 페르소나 격리 매트릭스
│   ├── 01_INITIATION_PROTOCOL.md   # 신규 서비스 부트스트래핑
│   ├── 02_CORE_HARNESS_POLICY.md   # 시스템 통제 정책 (족쇄 명세)
│   ├── 03_STATE_MACHINE.md         # 배치 상태 머신 + 핸드오버
│   ├── 04_GITOPS.md                # PR 자동화 + GitOps 파이프라인
│   ├── 05_TOOL_MANIFEST.md         # 툴체인 명세 (Firebase DC, ES)
│   ├── 06_TESTING_STRATEGY.md      # 테스트 전략 + 품질 보증
│   ├── 07_COLLABORATION_SETUP.md   # Claude Co-work, Slack, Jira
│   ├── 08_SERVICE_DISCOVERY.md     # 서비스 발굴 (Mode A/B)
│   └── 09_AUTOMATION_PIPELINE.md   # n8n + Claude API 자동화
│
├── templates/                      # 5개 작성 템플릿
│   ├── PRD_TEMPLATE.md
│   ├── UI_SPEC_TEMPLATE.md
│   ├── BATCH_TEMPLATE.md
│   ├── HANDOVER_TEMPLATE.md
│   └── SERVICE_DISCOVERY_TEMPLATE.md
│
├── scripts/ast/                    # ts-morph 기반 코드 변환 스크립트
├── docs/states/                    # 배치 상태 머신 (YAML frontmatter)
└── (Next.js + Firebase DC + ES 보일러플레이트 코드)
```

---

## 핵심 통제 개념 — 5가지

### 🔒 Persona Isolation (페르소나 격리)

```mermaid
graph TB
    subgraph "PM 페르소나"
        P[docs/]
    end
    subgraph "Designer 페르소나"
        D[docs/UI_SPEC.md]
    end
    subgraph "Backend 페르소나"
        B[dataconnect/<br/>functions/]
    end
    subgraph "Frontend 페르소나"
        F[src/app/<br/>src/features/<br/>src/shared/]
    end
    subgraph "QA 페르소나"
        Q[읽기 전용<br/>+ docs/]
    end
    subgraph "Marketing 페르소나"
        M[docs/marketing/]
    end
    
    style P fill:#1a253d,stroke:#7c3aed
    style D fill:#1a253d,stroke:#10b981
    style B fill:#1a253d,stroke:#389bff
    style F fill:#1a253d,stroke:#389bff
    style Q fill:#1a253d,stroke:#f59e0b
    style M fill:#1a253d,stroke:#7c3aed
```

각 페르소나는 명시적으로 허가된 파일 경로와 작업 유형만 수행할 수 있으며, 타 페르소나의 영역은 절대 침범할 수 없습니다.

### 🕶️ Dependency Blinding (시야 차단)

`dependency-cruiser` + `ast-grep`으로 영향받는 파일만 AI 컨텍스트에 주입.

```bash
# Step 1: 영향받는 파일 추출
npx depcruise src --focus "src/components/Portfolio/Card.tsx" \
  --output-type json | jq -r '.modules[].source'

# Step 2: 컨텍스트 제한 선언
[DEPENDENCY BLINDING ACTIVE]
컨텍스트에 로드된 파일:
1. src/components/Portfolio/Card.tsx  (수정 대상)
2. src/generated/graphql.ts  (타입 참조)
3. src/hooks/usePortfolio.ts  (의존 확인)
이외의 파일은 이번 작업에서 열지 않습니다.
```

### 🔧 Zero-Syntax-Error Protocol (AST 강제)

텍스트 에디터처럼 코드를 한 줄씩 타이핑하는 방식을 금지. 복잡한 리팩토링은 반드시 `ts-morph` 기반 AST 스크립트로.

```typescript
// scripts/ast/add-prop.ts
import { Project, SyntaxKind } from "ts-morph";

const project = new Project({ tsConfigFilePath: "tsconfig.json" });
const sourceFile = project.getSourceFileOrThrow(
  "src/components/Portfolio/Card.tsx"
);
// ... AST 변환
```

### 🔄 State Machine — 배치 상태 영속화

모든 작업이 10~15개 파일 단위 원자적 배치(Atomic Batch)로 분절되어 `.md` 상태 파일로 영속화.

```yaml
---
batch_id: 21A
domain: Expert
status: COMPLETED  # PENDING | IN_PROGRESS | BLOCKED | COMPLETED | CANCELLED
assigned_persona: Backend
files_touched:
  - apps/web/app/actions/experts.ts
dynamic_rules:
  - "expert.full_name 은 SELECT 시 항상 포함"
ddl_changes:
  - "CREATE INDEX idx_expert_status_created ON Expert(status, created_at DESC) STORING (full_name, email, tier)"
---
```

### ⚡ Circuit Breaker — 무한 루프 차단

동일 에러 3회 실패 시 작업 즉시 중단 + 핸드오버 보고서 출력 + 인간 제어권 반환.

```
[🚨 CIRCUIT BREAKER TRIGGERED — HUMAN HANDOVER REQUIRED]
시도 횟수      : 3/3
실패 단계      : [build/lint/test/e2e]
에러 메시지    : [full error text]
영향 파일      : [list]
근본 원인 추정 : [analysis]
권장 조치      : [next steps for human]
```

---

## 외주 A→Z 파이프라인

```mermaid
graph LR
    A[1. 외주 수주<br/>크몽/위시켓] --> B[2. PRD 작성<br/>PM 페르소나]
    B --> C[3. UI 명세<br/>Designer 페르소나]
    C --> D[4. 배치 분할<br/>PM 페르소나]
    D --> E[5. 개발 배치<br/>Dev 페르소나 + AST]
    E --> F[6. QA / GitOps<br/>QA + PR 자동화]
    F --> G[7. 납품<br/>패키징 + 인수인계]
    
    style A fill:#1a253d,stroke:#389bff
    style D fill:#1a253d,stroke:#f59e0b
    style E fill:#1a253d,stroke:#389bff
    style G fill:#1a253d,stroke:#10b981
```

| Step | 페르소나 | 산출물 |
|---|---|---|
| ① 외주 수주 | (인간) | 공고 + 구글폼 + 공수 산정 |
| ② PRD 작성 | PM | `docs/PRD.md` |
| ③ UI 명세 | Designer | `docs/UI_SPEC.md` |
| ④ 배치 분할 | PM | `docs/states/batch_N.md` |
| ⑤ 개발 배치 | Frontend / Backend | 실제 코드 + 배치 상태 갱신 |
| ⑥ QA / GitOps | QA | 자동 PR + Slack 알림 |
| ⑦ 납품 | (인간) | 소스 패키징 + 인수인계 + 환경변수 |

---

## 검증된 효과 — Benchlink PMS 마이그레이션

| 지표 | 결과 |
|---|---|
| 가속 효과 | **3배** (3개월 → 1개월) |
| 투자 비용 | **$600** (Claude Code CLI) |
| ROI | **약 300%** |
| 처리량 | **12개 도메인 / 30건 배치** |

자세한 사례: [Migration Case Study](./migration-case-study.md)

---

## 확장성

| 변경 대상 | 영향 받는 파일 |
|---|---|
| DB 변경 (Spanner → Postgres) | `harness/05_TOOL_MANIFEST.md` 수정만 |
| 프레임워크 변경 (Next → Remix) | `.cursorrules` + `harness/02_CORE_HARNESS_POLICY.md` |
| AI 에이전트 교체 (Claude → Gemini) | `.cursorrules` |

→ DB/프레임워크 교체 시 **파일 3개만 수정**하면 전이 가능.

---

## 가상 조직 권한 매트릭스

| 페르소나 | 주요 역할 | 허가된 경로 | 절대 금지 |
|---|---|---|---|
| 🧑‍💼 **PM** | PRD 작성, 배치 분할 | `docs/` | 모든 코드 파일 수정 |
| 🎨 **Designer** | UI 스펙, 컴포넌트 명세 | `docs/UI_SPEC.md` | 비즈니스 로직 관여 |
| 🗄️ **Backend** | 스키마 설계, API 설계 | `dataconnect/`, `functions/` | `src/app/`, `src/features/` |
| 💻 **Frontend** | React/Next.js 구현 | `src/app/`, `src/features/`, `src/shared/` | 스키마 수정, 타입 추론 |
| 🕵️ **QA (Triage)** | 에러 진단, 수정 계획 | 읽기 전용 + `docs/` | 모든 코드 직접 수정 |
| 🚀 **Marketing** | SEO, 기술 블로그, 릴리즈 노트 | `docs/marketing/` | 코드 및 인프라 |

---

## 받기

| 방법 | 링크 |
|---|---|
| Live Site에서 zip 다운로드 | [jmaes-portfolio.vercel.app/downloads](https://jmaes-portfolio.vercel.app/downloads) |
| 케이스 스터디 (방법론) | [AI Engineering Methodology](./methodology.md) |
| 케이스 스터디 (마이그레이션) | [Migration Case Study](./migration-case-study.md) |

---

## 라이선스

MIT — 자유롭게 fork / 변형 / 상업적 사용 가능. 출처 표기 권장.

---

[← 메인 README로](../README.md) · [Methodology](./methodology.md) · [Migration Case Study](./migration-case-study.md)
