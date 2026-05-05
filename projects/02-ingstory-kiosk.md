# 아이엔지스토리 — 키오스크 시스템 모더나이제이션

> PHP 모놀리식을 REST API + React로 분리. 전국 2,000개 매장 · 코드 80% 직접 기여.

| 항목 | 내용 |
|---|---|
| 회사 | (주)아이엔지스토리 |
| 기간 | 2023.01 — 2024.06 |
| 역할 | 프론트엔드 리드 · 코드 80% 기여 |
| 스택 | React · TypeScript · Electron · WebSocket · MobX · MUI · Socket.io · PHP |
| 코드 | NDA · 비공개 |

---

## TL;DR

- PHP에 비즈니스 로직과 프론트엔드가 혼재된 모놀리식을 **REST API + React로 분리 재설계**
- **7개 React 프로젝트** 동시 운영 (1,947 소스 / 28만 줄 / 1,837 컴포넌트)
- **전국 2,000개 매장** 배포 (200개 시범 → 전체 확산)
- **WebSocket 다중 자동문 제어** + Electron Fail-safe 시스템 설계
- 키즈풀 예약 자체 서비스 PoC (네이버 양방향 연동 검증)

---

## Problem

```mermaid
%%{init: {'theme':'dark'}}%%
graph TD
    A[PHP 모놀리식 단일 파일에<br/>비즈니스 로직 + 프론트엔드 혼재] --> B[유지보수 불가능 수준의 결합도]
    A --> C[VAN 단말기 · 바이오 스캐너<br/>레거시 하드웨어 직접 호출]
    A --> D[7개 앱이 같은 도메인 데이터 공유]
    B & C & D --> E[모더나이제이션 필요]
```

| 문제 | 상세 |
|---|---|
| **결합도** | PHP 단일 파일에 비즈니스 로직과 프론트가 결합 — 변경 시 도미노 효과 |
| **레거시 하드웨어** | VAN 단말기·바이오 스캐너 등 직접 호출 코드를 그대로 유지하면서 프론트만 분리 필요 |
| **다중 앱** | 키오스크·POS·어드민·예약·디스플레이·출입문 제어가 각각 독립 앱이지만 같은 도메인 |
| **CS 부하** | 매장 자동문 제어를 CS팀이 매장 요청마다 수동 처리 |

---

## Action

### 1. 아키텍처 — Before / After

#### Before (PHP 모놀리식)
```mermaid
graph LR
    A[PHP 단일 파일<br/>백엔드 + 프론트 혼합] --> B[VAN 단말기 직접 호출]
    A --> C[바이오 스캐너 직접 호출]
    A --> D[브라우저]
    style A fill:#1a253d,stroke:#f59e0b
```

#### After (React + REST API 분리)
```mermaid
graph LR
    A[React 프론트엔드<br/>100% 재작성] --> B[REST API<br/>PHP 백엔드 분리]
    A --> C[Electron 데스크탑 래퍼]
    C --> D[VAN · 바이오 스캐너<br/>네이티브 인터페이스]
    A --> E[WebSocket 브로드캐스트<br/>다중 자동문]
    style A fill:#1a253d,stroke:#10b981
    style E fill:#1a253d,stroke:#389bff
```

### 2. 7개 React 프로젝트 통합 운영

| 프로젝트 | 역할 | 스택 |
|---|---|---|
| `backoffice` | 어드민 대시보드 | MobX · MUI · Socket.io |
| `pickko-kiosk-react` | 키오스크 POS · 결제 · 지문인식 · 락커 | React |
| `smart-reservation-admin` | 스터디룸/키즈풀 예약 시스템 (1,327 컴포넌트) | React |
| `space-force-electron` | Electron 출입문 제어 앱 | Electron + React |
| `nginx-single-page` | 멀티앱 모노레포 (16 TSX) | React |
| `zaksim-display` | 매장 디스플레이 앱 | React |
| (PHP API) | 백엔드 비즈니스 로직 | PHP |

총 **1,947 소스 / 28만 2천 줄 / 컴포넌트 1,837개** 규모.

---

## 원격 출입문 제어 — WebSocket 다중 브로드캐스트

### 도입 배경

> CS팀이 매장 요청마다 자동문을 수동 제어하던 비효율을, 매장 어드민에서 직접 제어하도록 전환. 매장 자동문에 릴레이를 추가 설치하고 WebSocket으로 연동.

```mermaid
sequenceDiagram
    participant 매장 as 매장 어드민
    participant Server as WebSocket 서버
    participant Door1 as 출입문 1
    participant Door2 as 출입문 2
    participant Door3 as 출입문 3

    매장->>Server: broadcastDoorControl("UNLOCK", "all")
    Server->>Door1: UNLOCK
    Server->>Door2: UNLOCK
    Server->>Door3: UNLOCK
    Note over Server: 매장 내 모든 문 동시 제어

    매장->>Server: broadcastDoorControl("LOCK", "doorId-2")
    Server->>Door2: LOCK
    Note over Server: 특정 문만 개별 제어
```

### 핵심 코드

```typescript
const wss = new WebSocketServer({ port: 8080 });

function broadcastDoorControl(command: string, target: "all" | string) {
  // target = "all"   → 매장 전체 자동문 동시 제어
  // target = doorId  → 특정 문만 개별 제어
  wss.clients.forEach((client) => {
    if (client.readyState === WebSocket.OPEN) {
      client.send(
        JSON.stringify({ type: command, target, ts: Date.now() })
      );
    }
  });
}

// 정전 감지 → 매장 전체 자동문 Fail-safe 해제
powerMonitor.on("power-off", () =>
  broadcastDoorControl("UNLOCK_ALL", "all")
);
```

---

## 키즈풀 예약 시스템 PoC

> 네이버 예약 채널 100% 의존을 자체 서비스로 이전하기 위한 양방향 연동 PoC. 자체 등록 예약이 네이버에도 자동 동기화되는지 검증. 프론트엔드 전담.

| 단계 | 내용 |
|---|---|
| 문제 | 키즈풀 매장 예약을 네이버 예약에 100% 의존 — 고객 데이터·예약 정책 통제 불가 |
| 시도 | 자체 예약 서비스 + 백엔드와 함께 네이버 양방향 연동 검증 |
| 결과 | PoC 단계 완료 후 사업 우선순위 변경으로 종료 |

---

## Result

| 지표 | 결과 |
|---|---|
| 코드 기여 | **80%** |
| 시범 매장 | **200개** |
| 전국 확산 | **2,000개 매장** |
| 코드 규모 | 1,947 소스 / 28만 줄 / 1,837 컴포넌트 |
| 자동문 제어 | CS팀 수동 → 매장 어드민 직접 제어로 전환 |

---

## 회고

- **잘한 것**: 단순 PHP→React 포팅이 아니라, **하드웨어 추상화 계층**을 만들어 VAN/스캐너 코드 변경 없이 프론트만 분리한 것.
- **배운 것**: 매장 단위 인프라(자동문·릴레이) 변경이 필요한 작업은 H/W 설치 일정과 S/W 배포 일정을 동기화하는 게 중요.
- **확장**: WebSocket 브로드캐스트 패턴은 [fompet 프로젝트](./04-fompet.md)의 BLE 메시지 디스패치에도 동일한 사고로 재사용.

---

[← 전체 프로젝트로 돌아가기](../README.md#-프로젝트-케이스-스터디)
