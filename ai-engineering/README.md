# AI Engineering — 차별화 포인트

> 9년차 풀스택 개발자가 AI를 어떻게 가상 IT 조직처럼 운용하는가에 대한 실전 기록.

---

## 인덱스

| # | 문서 | 주제 |
|---|---|---|
| 1 | [Methodology](./methodology.md) | AI 엔지니어링 방법론 — 5가지 통제 정책 + 도입 결과 |
| 2 | [Migration Case Study](./migration-case-study.md) | Firebase → GCP Spanner 아키텍처 의사결정 기록 |
| 3 | [AI Harness Boilerplate (HDD)](./harness-introduction.md) | 1인 개발자용 AI 통제 프레임워크 — 본인 설계 |

---

## 어떤 순서로 읽으면 좋은가?

### 🔍 "이게 뭔지 빠르게 알고 싶다"
→ [methodology.md](./methodology.md) (5분) — 왜·어떻게·결과

### 💼 "실제 프로젝트에서 어떻게 썼나?"
→ [migration-case-study.md](./migration-case-study.md) (10분) — Firebase → Spanner 12개 도메인 마이그레이션의 진짜 이유와 DDL 결정

### 🛠️ "직접 써보고 싶다"
→ [harness-introduction.md](./harness-introduction.md) (15분) → [Live Site Downloads](https://jmaes-portfolio.vercel.app/downloads)에서 보일러플레이트 zip 받기

---

## 핵심 인용

> **"AI의 출력 품질은 프롬프트의 길이가 아니라, 시스템이 가하는 제약(Harness)의 강도에 비례한다."**

자유도가 높을수록 AI는 창의적이지만, 동시에 환각과 에이전트 표류의 가능성도 기하급수적으로 높아집니다. 진정한 통제는 프롬프트가 아니라 **물리적 제약**으로 만듭니다.

---

[← 메인 README로](../README.md)
