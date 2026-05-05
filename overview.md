# Portfolio Overview

> 도현우 · 9년차 풀스택 테크 리드 · 전체 포트폴리오 한눈에

---

## 핵심 한 문장

> Firebase에서 GCP Spanner로의 12개 도메인 프로덕션 마이그레이션을, **AI 코딩 워크플로우(HDD)를 직접 설계**해 3개월 분량을 1개월에 완수한 풀스택 테크 리드.

---

## 무엇을 잘하는가

| | 설명 | 대표 사례 |
|---|---|---|
| **AI · Vibe Coding 주도** | Claude Code/Cursor를 단순 어시스턴트가 아닌 **가상 IT 조직**으로 운용. 페르소나 격리, 의존성 차단, 배치 상태 머신 등 5가지 통제 정책 설계. | [Benchlink PMS 마이그레이션](./projects/01-benchlink-pms.md) — 3배 가속 |
| **테크 리드십** | 8인 크로스펑셔널 팀 + 17인 베트남 글로벌 개발센터 동시 운영. 코드 리뷰·기술 스펙·품질 관리 표준 수립. | [씨와이 Business Now](./projects/03-business-now.md) |
| **확장 가능한 아키텍처** | Spanner ORM 부재 환경에서 도메인별 Raw SQL 빌더 직접 설계. 460M rows 인덱스 최적화. | [Benchlink PMS](./projects/01-benchlink-pms.md) |
| **Zero-to-One 구현력** | 기획부터 배포까지 단독 진행. 하드웨어 통신(BLE)·WebSocket 다중 자동문 제어 등 비전형 요구사항 처리. | [fompet BLE](./projects/04-fompet.md), [아이엔지스토리 키오스크](./projects/02-ingstory-kiosk.md) |

---

## 임팩트 수치

```mermaid
%%{init: {'theme':'dark'}}%%
graph LR
    A[3개월 예상] -->|HDD 도입| B[1개월 완수]
    B --> C[3배 가속]
    style A fill:#1a253d,stroke:#f59e0b
    style B fill:#1a253d,stroke:#10b981
    style C fill:#1a253d,stroke:#389bff
```

| 수치 | 의미 |
|---|---|
| **3배** | AI 도입 후 개발 가속 (3개월 → 1개월) |
| **460M** | 운영 중인 Expert 테이블 rows — Raw SQL + 인덱스 최적화 |
| **12개** | Firebase → Spanner 마이그레이션 도메인 |
| **30건** | AI 마이그레이션 배치 (도메인별 원자 단위) |
| **$600** | Claude Code CLI 총 투자 비용 — ROI 약 300% |
| **80%** | 아이엔지스토리 키오스크 코드베이스 직접 기여 |
| **2,000개** | 전국 키오스크 매장 배포 규모 |
| **8 + 17명** | 동시 리드 인원 (한국 + 베트남) |

---

## 프로젝트 한눈에

### 회사 프로젝트 (NDA — 코드 비공개, 케이스 스터디 공개)

| 프로젝트 | 회사 | 기간 | 역할 | 핵심 |
|---|---|---|---|---|
| [Benchlink PMS](./projects/01-benchlink-pms.md) | 벤치링크 | 2024 — 2026 | 테크 리드 | Firebase → Spanner 12개 도메인 마이그레이션 |
| [fompet BLE](./projects/04-fompet.md) | 벤치링크 | 2024 | FE + Flutter | 인바디 장비 BLE 통신 + 4-프로젝트 통합 |
| [Benchlink RN WebView](./projects/01-benchlink-pms.md#관련-프로젝트) | 벤치링크 | 2024 | FE | postMessage 25개 지점 · Drawer 19종 |
| [BenchFind 익스텐션](./projects/01-benchlink-pms.md#관련-프로젝트) | 벤치링크 | 2024 | FE 단독 | LinkedIn 자동화 · 봇 감지 회피 |
| [아이엔지스토리 키오스크](./projects/02-ingstory-kiosk.md) | 아이엔지스토리 | 2023 | FE 리드 | PHP 모놀리식 → React 분리, 2,000개 매장 |
| [원격 출입문 제어](./projects/02-ingstory-kiosk.md#원격-출입문-제어) | 아이엔지스토리 | 2023 | FE | WebSocket 다중 자동문 제어 · Fail-safe |
| [Business Now](./projects/03-business-now.md) | 씨와이 | 2021 — 2022 | 팀장 | RN + Vue 3 멀티플랫폼 + 글로벌 개발센터 |

### 개인 프로젝트 (다운로드 가능)

| 프로젝트 | 스택 | 다운로드 / 라이브 |
|---|---|---|
| [AI Harness Boilerplate](./ai-engineering/harness-introduction.md) | Next.js · Firebase Data Connect · ts-morph | [Downloads](https://jmaes-portfolio.vercel.app/downloads) |
| [Quant Compass](./projects/05-personal-projects.md#quant-compass) | React · Firebase | [quant-compass.web.app](https://quant-compass.web.app) |
| [Nomad](./projects/05-personal-projects.md#nomad) | Vue · Firestore | [nomad-poc.web.app](https://nomad-poc.web.app) |
| [한국전쟁 역사 지도](./projects/05-personal-projects.md#한국전쟁-역사-지도) | Vue · Google Maps | 국방부 공모전 출품작 |

---

## 기술 스택 매트릭스

| 카테고리 | 5년+ 숙련 | 1~5년 경험 | 단발 경험 |
|---|---|---|---|
| **Frontend** | React.js, Next.js, TypeScript, JavaScript | Vue 2/3, React Native, Tailwind | Ember.js |
| **Mobile** | React Native | Flutter | — |
| **Backend** | Node.js, Cloud Functions, Firebase | Java Spring | PHP |
| **DB** | Firestore, MySQL, PostgreSQL | GCP Spanner | — |
| **Cloud** | Firebase | GCP, AWS | — |
| **AI** | Claude Code CLI, Cursor, Vibe Coding, HDD | LangChain (학습) | — |
| **기타** | Electron, WebSocket, REST | Chrome Extension API, n8n | C++ 임베디드 |

---

## AI 엔지니어링 차별화

이 부분이 다른 9년차와의 가장 큰 차이점입니다.

| 단계 | 일반 AI 사용 | 도현우의 HDD 방법론 |
|---|---|---|
| 컨벤션 유지 | "이 컨벤션 지켜줘" 프롬프트 | `.cursorrules` + `harness/` 정책 문서로 **물리적 강제** |
| 코드베이스 탐색 | AI가 자유롭게 검색 → 환각 발생 | `dependency-cruiser`로 **영향 파일만 컨텍스트 주입** |
| 리팩토링 | AI가 텍스트 편집 → 문법 오류 | `ts-morph` AST 스크립트로만 변경 → 문법 오류 차단 |
| 컨텍스트 소실 | "다시 처음부터…" | `batch_N.md` 상태 머신 → **100% 복원** |
| 무한 루프 | 같은 에러 반복 | **3회 실패 시 자동 중단** + 핸드오버 보고서 |

자세히: [AI Engineering Methodology](./ai-engineering/methodology.md), [AI Harness Boilerplate](./ai-engineering/harness-introduction.md)

---

## 더 깊이 보기

- 🌐 **[인터랙티브 포트폴리오 사이트](https://jmaes-portfolio.vercel.app/)** — Hero · 케이스 스터디 · 다크모드 · ⌘K 검색
- 📄 **[이력서 PDF/DOCX](./resume/README.md)**
- 💬 **[Contact](https://jmaes-portfolio.vercel.app/contact)**

---

> 모든 프로젝트는 PPT/사이트와 동일한 콘텐츠를 GitHub 마크다운에 맞게 정리한 것입니다.  
> 회사 코드는 NDA로 비공개이며, 핵심 코드 스니펫·아키텍처·성과 수치는 모두 공개합니다.
