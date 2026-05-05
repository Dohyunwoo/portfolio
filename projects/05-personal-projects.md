# 개인 프로젝트 모음

> 본인이 단독 기획·개발했거나 공모전에 출품한 프로젝트들. 풀 소스 코드는 [Live Site의 Downloads](https://jmaes-portfolio.vercel.app/downloads)에서 받을 수 있습니다.

---

## 인덱스

1. [Quant Compass — 투자 성향 분석 + 시장 심리 비교](#quant-compass)
2. [Nomad — 프로젝트 핸들링 서비스](#nomad)
3. [한국전쟁 역사 지도 — 국방부 공모전 출품작](#한국전쟁-역사-지도)
4. [AI Harness Boilerplate](../ai-engineering/harness-introduction.md) — 별도 페이지

---

## Quant Compass

> 투자 성향 분석으로 다른 투자자와 비교하고 시장 심리(강세/약세)를 확인하는 서비스. 기획부터 개발까지 단독 진행.

| 항목 | 내용 |
|---|---|
| 기간 | 2025 |
| 역할 | 기획 · 디자인 · 개발 (단독) |
| 스택 | React · Firebase · Firestore · Vite · Tailwind CSS |
| Live | [quant-compass.web.app](https://quant-compass.web.app) |
| 다운로드 | [Live Site Downloads](https://jmaes-portfolio.vercel.app/downloads) |

### Problem
- 내 투자 성향이 시장 평균과 어떻게 다른지 직관적으로 비교할 도구 부재
- 강세/약세 같은 시장 심리 지표를 개인 페르소나와 함께 보여주는 UI 드뭄

### Action
- 투자 성향 설문 → 가중치 합산 → 페르소나 분류 알고리즘 설계
- Firestore `onSnapshot` 기반 실시간 집계 + 최근 100명 투자자 비교 쿼리
- Vite + React + Tailwind로 1인 개발 효율화

### 핵심 코드 — Firestore 실시간 집계

```typescript
const personaRef = doc(db, "personas", userId);

// 실시간 페르소나 구독
const unsubscribe = onSnapshot(personaRef, (doc) => {
  const { type, marketSentiment } = doc.data();
  setPersona(type);            // 강세/약세/중립
  setSentimentScore(marketSentiment);
});

// 페르소나 분류 (설문 → 가중치 합산)
const persona = scoreSurvey(answers, weights);
await setDoc(personaRef, {
  type: persona, marketSentiment,
  updatedAt: serverTimestamp(),
});

// 전체 투자자 집계 비교 (최근 100명)
const allPersonas = await getDocs(
  query(collection(db, "personas"),
        orderBy("updatedAt", "desc"), limit(100))
);
```

---

## Nomad

> 클라이언트가 프로젝트를 등록하면 외주사 PM이 개발자/기획자/디자이너를 배정하고 일정·태스크를 매니징하는 PoC.

| 항목 | 내용 |
|---|---|
| 기간 | 2024 |
| 역할 | 기획 · 디자인 · 개발 (단독) |
| 스택 | Vue.js · Firebase Firestore · Vue Router · Vuex |
| Live | [nomad-poc.web.app](https://nomad-poc.web.app) |
| 다운로드 | [Live Site Downloads](https://jmaes-portfolio.vercel.app/downloads) |

### 역할 구성

```mermaid
graph LR
    A[클라이언트<br/>프로젝트 등록] --> B[PM<br/>담당자 배정]
    B --> C[개발자]
    B --> D[기획자]
    B --> E[디자이너]
    C & D & E --> F[일정 / 태스크 매니징]
    style B fill:#1a253d,stroke:#7c3aed
```

### 핵심 코드 — Firestore 데이터 모델

```typescript
// 컬렉션 구조
projects/ {
  id, title, status, clientId,
  deadline, description,
  members: [{ userId, role, assignedAt }]  // arrayUnion으로 추가
}
tasks/ {
  projectId, title, status,
  assigneeId, role, dueDate
}

// 역할 기반 담당자 배정
await updateDoc(doc(db, "projects", id), {
  members: arrayUnion({
    userId, role,           // dev/design/plan
    assignedAt: serverTimestamp(),
  }),
});

// 프로젝트 + 태스크 실시간 구독
onSnapshot(
  query(collection(db, "tasks"),
        where("projectId", "==", projectId)),
  (snap) => setTasks(snap.docs.map((d) => d.data()))
);
```

---

## 한국전쟁 역사 지도

> 🏆 **국방부 공모전 출품작** — Google Maps 위에 한국전쟁 전투 지역 마커 + 훈장/군인 정보 아카이브.

| 항목 | 내용 |
|---|---|
| 기간 | 2020 |
| 역할 | 기획 · 개발 |
| 스택 | Vue.js · Firebase Firestore · Google Maps API |
| 다운로드 | [Live Site Downloads](https://jmaes-portfolio.vercel.app/downloads) |

### 기능

- Google Maps 위에 한국전쟁 전투 지역 마커 표시
- 마커 클릭 → 해당 지역 전투 정보 상세 조회
- 훈장 정보 / 명망 있는 군인 정보 아카이브

### 기술 포인트

- Firebase Firestore (NoSQL) 기반 데이터 구조 (전투/훈장/군인)
- Vue.js 컴포넌트 기반 지도 UI
- 공모전 기획·개발 전담

---

## 다운로드 안내

| 프로젝트 | 파일명 | 비고 |
|---|---|---|
| AI Harness Boilerplate | `ai-harness-boilerplate.zip` | 본인 설계 프레임워크 |
| Quant Compass | `quant-compass.zip` | 개인 프로젝트 |
| Nomad | `nomad.zip` | 개인 프로젝트 |
| 한국전쟁 역사 지도 | `korean-war-map.zip` | 공모전 출품작 |

→ [Live Site Downloads](https://jmaes-portfolio.vercel.app/downloads)에서 이름·이메일 입력 후 다운로드.

---

[← 전체 프로젝트로 돌아가기](../README.md#-프로젝트-케이스-스터디)
