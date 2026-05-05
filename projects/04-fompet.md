# fompet — 반려동물 인바디 측정 서비스

> Flutter 네이티브 셸이 BLE로 인바디 장비와 통신하고, WebView로 Vue 측정 UI를 호스팅하는 4-프로젝트 통합.

| 항목 | 내용 |
|---|---|
| 회사 | 주식회사 벤치링크 |
| 기간 | 2024 |
| 역할 | 프론트엔드 + Flutter 통합 개발 |
| 스택 | Flutter · Dart · Vue 3 · Vite · Tailwind · BLE |
| 코드 | NDA · 비공개 (BLE 핵심 코드 아래 공개) |

---

## TL;DR

- **하드웨어 개발사가 BLE 프로토콜만 제공** → Flutter가 통신 어댑터 역할
- **Vue(WebView) ↔ Flutter ↔ 장비** 3-tier 메시지 디스패치 구조
- **4개 프로젝트** 통합 운영 (Flutter 앱 + Vue 태블릿/병원/어드민)
- 카카오/구글/애플 로그인은 Flutter 네이티브, 측정 UI는 Vue로 분리

---

## Problem

| 문제 | 상세 |
|---|---|
| **BLE 통신 어댑터 필요** | 측정 장비는 하드웨어 개발사가 BLE 프로토콜만 제공 — 모바일에서 직접 통신 어댑터 필요 |
| **UI/네이티브 분리** | 측정 UI는 Vue로 작성, 카카오/구글/애플 로그인은 네이티브 SDK 필요 |
| **다중 사용자 역할** | 고객용/병원용/어드민이 각각 다른 UI/플로우 — 같은 측정 백엔드 공유 |

---

## Action — 아키텍처

```mermaid
graph TB
    subgraph "Flutter 앱 (fompetmobileapp)"
        A[네이티브 셸<br/>Dart] --> B[BLE 어댑터<br/>flutter_reactive_ble]
        A --> C[WebView 컨테이너]
        A --> D[소셜 로그인<br/>카카오/구글/애플]
    end
    
    subgraph "BLE"
        B <-->|하드웨어 개발사<br/>제공 프로토콜| E[인바디 장비]
    end
    
    subgraph "WebView 내부"
        C --> F[fompet-mobile-tablet<br/>Vue 3 · 측정 플로우]
    end
    
    subgraph "별도 Vue 앱"
        G[fompet-hospital<br/>병원 전용 UI]
        H[fompet-mobile-admin<br/>어드민 대시보드]
    end
    
    F <-.양방향 메시지.-> A
    
    style A fill:#1a253d,stroke:#389bff
    style F fill:#1a253d,stroke:#10b981
    style G fill:#1a253d,stroke:#f59e0b
    style H fill:#1a253d,stroke:#7c3aed
```

### 4-프로젝트 구성

| 프로젝트 | 역할 | 스택 |
|---|---|---|
| `fompetmobileapp` | Flutter 네이티브 셸 — BLE 통신 + WebView 호스팅 + 소셜 로그인 | Dart · BLE · WebView |
| `fompet-mobile-tablet` | Flutter WebView 내부 동작 측정 플로우 UI | Vue 3 · Vite |
| `fompet-hospital` | 병원 전용 측정 인터페이스 · 장비 연동 결과 관리 | Vue 3 · Vite |
| `fompet-mobile-admin` | 전체 관리 대시보드 (사용자/반려동물/병원/측정 로그) | Vue 3 · TypeScript |

### 3-tier 메시지 디스패치 패턴

```mermaid
sequenceDiagram
    participant Vue as Vue WebView
    participant Flutter as Flutter Shell
    participant Device as 인바디 장비

    Vue->>Flutter: dispatch({action: "scanDevices"})
    Flutter->>Flutter: checkBluetoothStatus()
    Flutter-->>Device: BLE Scan
    Device-->>Flutter: Discovered Devices
    Flutter->>Vue: dispatch("scannedDevices", deviceList)

    Vue->>Flutter: dispatch({action: "connectDevice", id})
    Flutter-->>Device: connectToDevice(id)
    Device-->>Flutter: ConnectionState.connected
    Flutter->>Vue: dispatch("connectionStatus", true)

    Device->>Flutter: 측정 데이터 (BLE notification)
    Flutter->>Vue: sendBluetoothData(payload)
    Vue->>Vue: 측정 결과 화면 렌더
```

| 메시지 타입 | 방향 | 용도 |
|---|---|---|
| `scanDevices` / `stopScan` | Vue → Flutter | BLE 스캔 시작/중지 |
| `connectDevice` / `disconnectDevice` | Vue → Flutter | 장비 연결/해제 |
| `checkConnection` | Vue → Flutter | 현재 연결 상태 조회 |
| `scannedDevices` | Flutter → Vue | 발견된 장비 목록 |
| `connectionStatus` | Flutter → Vue | 연결 상태 변경 알림 |
| `bluetoothDisconnected` | Flutter → Vue | 연결 끊김 |
| `bluetoothError` | Flutter → Vue | 통신 에러 |

---

## 핵심 코드 (실제 main.dart)

### 1. WebView(Vue) → Flutter 명령 라우팅

```dart
switch (jsonData["action"]) {
  case "scanDevices":      checkBluetoothStatus();              break;
  case "connectDevice":    connectToDeviceById(jsonData["id"]); break;
  case "stopScan":         stopScan();                          break;
  case "disconnectDevice": disconnectBluetooth();               break;
  case "checkConnection":  checkIfDeviceConnected();            break;
}
```

### 2. BLE 디바이스 스캔 (10초 타임아웃)

```dart
_scanSubscription = _ble.scanForDevices(withServices: []).listen(
  (device) {
    if (device.name.isNotEmpty &&
        !deviceList.any((d) => d['id'] == device.id)) {
      deviceList.add({"name": device.name, "id": device.id});
      _dispatchToJavaScript("scannedDevices", deviceList);
    }
  },
  onError: (error) => stopScan(),
);

Future.delayed(Duration(seconds: 10), () {
  if (isScanning) stopScan();
});
```

### 3. 디바이스 연결 + 캐릭터리스틱 자동 탐색

```dart
_connectionSubscription = _ble.connectToDevice(id: deviceId).listen(
  (connectionState) {
    if (connectionState.connectionState == DeviceConnectionState.connected) {
      stopScan();
      discoverServicesAndCharacteristics(deviceId);
    } else if (connectionState.connectionState == DeviceConnectionState.disconnected) {
      _dispatchToJavaScript("bluetoothDisconnected", null);
    }
  },
  onError: (error) {
    _dispatchToJavaScript("bluetoothError", error.toString());
  },
);
```

---

## Result

| 지표 | 결과 |
|---|---|
| 통합 프로젝트 | **4개** (Flutter 1 + Vue 3) |
| 통신 표준화 | Vue ↔ Flutter ↔ 장비 양방향 메시지 표준 정립 |
| 운영 효과 | 측정 UI 변경 시 네이티브 빌드 영향 없음 (WebView 분리 효과) |
| 배포 | Jenkins CI/CD (develop 브랜치) 통합 배포 |

---

## 회고

- **잘한 것**: BLE 통신 + 소셜 로그인 + WebView 호스팅이라는 이질적 요구사항을 **단일 Flutter 앱**으로 통합. 메시지 타입을 표준화하니 Vue 팀과의 협업이 매끄러워짐.
- **배운 것**: 하드웨어 벤더가 제공하는 BLE 프로토콜은 **명세 문서가 부정확한 경우가 많음** — 실제 장비로 패킷 캡처해서 검증 필수.
- **확장**: 같은 3-tier 메시지 디스패치 패턴은 [Benchlink RN WebView](./01-benchlink-pms.md#관련-프로젝트)의 postMessage 25개 지점 설계에도 재사용.

---

[← 전체 프로젝트로 돌아가기](../README.md#-프로젝트-케이스-스터디)
