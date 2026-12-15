# 04. 제스처 입력 명세 (Gesture Input)

| 항목 | 내용 |
|---|---|
| 문서 상태 | Draft v0.1 |
| 관련 문서 | [01 UX](01-user-experience.md) §5.4, [05 힌트 엔진](05-hint-engine.md), [07 API·프로토콜](07-api-protocol.md) §6~7, [ADR-0004](../adr/0004-head-tilt-as-replay-gesture.md) |

---

## 1. 설계 원칙

| # | 원칙 | 설명 |
|---|---|---|
| G1 | **머리는 되돌리기, 손은 요청하기** | 헤드 제스처는 이미 받은 힌트를 다시·자세히 듣는 데 쓰고, 새 힌트 요청은 손(워치·폰·스템)으로 한다. 헤드 제스처 오탐이 나도 피해가 "2초짜리 힌트 한 번 더 듣기"로 제한된다 |
| G2 | **의도적 동작만** | 대화 중 자연스럽게 나오는 끄덕임·고개 돌림·자세 변경과 구별되는 동작만 기본 매핑한다 |
| G3 | **상태 의존 해석** | 같은 제스처라도 힌트 유무·재생 중 여부에 따라 해석이 달라진다. 해석 규칙은 InputHub 한 곳에만 있다 |
| G4 | **소스 동등성** | 모든 소스는 동일한 표준 액션으로 정규화된다. 어떤 기기가 빠져도 다른 소스로 같은 일을 할 수 있다 |
| G5 | **즉시 확인** | 인식되면 40ms 틱(AirPods) 또는 클릭 햅틱(워치)으로 바로 알린다 |

## 2. 표준 액션 카탈로그

| 액션 | 의미 | 네트워크 필요 |
|---|---|---|
| `REQUEST_HINT` | 지금 맥락으로 새 힌트 요청 (Pull) | 예 (오프라인 시 큐 카드) |
| `REPLAY_LAST` | 마지막 힌트 `headline` 다시 재생 | 아니오 |
| `EXPAND` | 마지막 힌트 `detail` 재생. 이미 들었으면 `EXPAND_DEEP`으로 승격 | `detail`은 아니오 / `EXPAND_DEEP`은 예 |
| `PREV_HINT` | 그 이전 힌트 재생 (반복 시 더 이전) | 아니오 |
| `STOP` | 현재 재생 중단 | 아니오 |
| `FEEDBACK_UP` / `FEEDBACK_DOWN` | 마지막 힌트 평가 | 아니오 (나중에 동기화) |
| `PAUSE_LISTENING` / `RESUME_LISTENING` | 듣기(전사·힌트) 일시정지/재개 | 아니오 |
| `MARK_MOMENT` | 디브리프용 ★ 북마크 | 아니오 |
| `SET_MODE(mode)` | Silent / Assist / Active 전환 | 아니오 (서버에 상태 동기화) |

## 3. 기본 매핑

| 액션 | AirPods 헤드 | AirPods 스템 ¹ | Apple Watch | iPhone |
|---|---|---|---|---|
| `REQUEST_HINT` | — (옵션 §5.6) | 1회 누름 | **더블 탭** · 큰 버튼 | **액션 버튼** · 뒷면 탭 2회 ² · 제어 센터 · 앱 버튼 |
| `REPLAY_LAST` | **고개 기울임** (좌/우 무관) | 2회 누름 | [다시] 버튼 | Live Activity [다시 듣기] · 앱 버튼 |
| `EXPAND` | **기울인 채 1초 유지** | — | 큰 버튼 길게 누름 | Live Activity [자세히] |
| `PREV_HINT` | — (옵션: 왼쪽 기울임 분리) | 3회 누름 | 크라운으로 기록 스크롤 후 탭 | 힌트 기록 화면 |
| `STOP` | 고개 젓기 (재생 중에만, 옵션) | — | [중단] 버튼 | 앱 버튼 |
| `FEEDBACK_UP/DOWN` | 끄덕임 (힌트 직후 5초, 옵션·기본 꺼짐) | — | 👍/👎 버튼 | 힌트 기록 화면 |
| `PAUSE/RESUME_LISTENING` | — | — | 일시정지 버튼 | Live Activity · 제어 센터 · 앱 버튼 |
| `MARK_MOMENT` | — | — | ★ 버튼 | 뒷면 탭 3회 ² (옵션) |

¹ 스템 매핑은 PoC-05 통과 후 사용자 선택(opt-in)으로만 제공. §6 참조.
² 뒷면 탭은 iOS 손쉬운 사용 설정 → 단축어 → App Intent 경유. 잠금·주머니 상태 동작은 PoC-07.

모든 매핑은 설정 > 제스처(SC-08)에서 바꿀 수 있다(§9).

## 4. InputHub

### 4.1 이벤트 모델

```swift
enum Action: Sendable {
    case requestHint, replayLast, expand, expandDeep, prevHint, stop
    case feedbackUp, feedbackDown, pauseListening, resumeListening, markMoment
    case setMode(HintMode)
}

enum InputSource: Sendable {
    case airpodsHead(HeadGesture)          // .tilt(side), .tiltHold(side), .nod, .shake
    case airpodsStem(StemPress)            // .single, .double, .triple
    case watch(WatchInput)                 // .doubleTap, .button(id), .longPress, .crownSelect(hintID)
    case phone(PhoneInput)                 // .actionButton, .backTap(count), .liveActivity(id), .controlCenter, .inApp(id)
}

struct ActionEvent: Sendable {
    let id: UUID
    let action: Action
    let source: InputSource
    let timestamp: ContinuousClock.Instant
    let confidence: Double                 // 제스처 인식 신뢰도. 버튼은 1.0
    let targetHintID: HintID?              // 기록에서 특정 힌트를 지정한 경우
}
```

### 4.2 처리 단계

```mermaid
flowchart LR
    SRC[소스별 어댑터] --> RAW[RawInput]
    RAW --> MAP[매핑 테이블<br/>사용자 설정]
    MAP --> RES[상태 의존 해석<br/>§4.3]
    RES --> DED[중복 제거<br/>600ms 창]
    DED --> FB[확인 피드백<br/>틱 / 햅틱]
    FB --> HS[HintScheduler]
```

### 4.3 상태 의존 해석 규칙

| 입력 액션 | 상태 | 최종 액션 |
|---|---|---|
| `REPLAY_LAST` | 힌트 없음 | 무시 (설정 "힌트 없을 때 기울이면 새 힌트 요청"이 켜져 있으면 `REQUEST_HINT`) |
| `REPLAY_LAST` | 힌트 생성 중 | 무시 + 대기 틱 (곧 재생됨) |
| `REPLAY_LAST` | 재생 중 | 처음부터 다시 재생 |
| `EXPAND` | `detail` 미수신 | `hint.final`을 최대 2초 대기 후 재생, 초과 시 `fail` |
| `EXPAND` | `detail` 이미 재생함 | `EXPAND_DEEP` (서버 호출, [05](05-hint-engine.md) §2.1) |
| `REQUEST_HINT` | 이미 요청 진행 중 | 무시 + 대기 틱 (중복 과금 방지) |
| `REQUEST_HINT` | Paused | `RESUME_LISTENING` 확인 햅틱만, 요청 안 함 |
| `STOP` | 재생 중 아님 | 무시 |
| 모든 헤드 제스처 | 걷는 중(§5.8) | 무시 |

### 4.4 중복 제거
- 서로 다른 소스에서 **같은 액션이 600ms 이내**에 들어오면 첫 이벤트만 처리한다 (예: 워치 더블 탭과 액션 버튼을 동시에 누름).
- 같은 소스의 같은 액션은 각 인식기의 불응기(refractory)로 처리한다.

## 5. AirPods 헤드 제스처

### 5.1 데이터 소스

| 항목 | 명세 |
|---|---|
| API | `CMHeadphoneMotionManager` (CoreMotion) — device motion: attitude(쿼터니언/오일러), rotationRate, gravity, userAcceleration |
| 권한 | `NSMotionUsageDescription` ("고개 동작으로 힌트를 다시 듣기 위해 AirPods의 움직임 정보를 사용합니다") |
| 지원 확인 | `isDeviceMotionAvailable`, 연결/해제 델리게이트 (`headphoneMotionManagerDidConnect/DidDisconnect`) |
| 갱신 주기 | 약 25Hz로 알려져 있음 → **PoC-02에서 실측** (인식 파라미터는 실측 주기 기준으로 재조정) |
| 백그라운드 | 오디오 세션 활성 상태의 백그라운드·잠금 화면 수신 여부 **PoC-02에서 확인**. 불가 시 엎어두기 모드(전경 유지)를 기본값으로 |
| 좌표계 | 헤드폰 기준 좌표계. 롤/피치/요 축과 사람 머리 동작(기울임/끄덕임/돌림)의 대응은 PoC에서 확정 |

### 5.2 전처리
1. 쿼터니언 → 롤 φ(좌우 기울임), 피치 θ(끄덕임), 요 ψ(돌림)로 변환.
2. 저역 통과 필터 (1차, 차단 8Hz).
3. **기준 자세(baseline)** φ₀, θ₀, ψ₀: 최근 3초 중 각속도 < 10°/s인 구간의 중앙값. 인식기가 IDLE일 때만 갱신한다. → 자세가 서서히 바뀌어도(의자에 기댐) 오탐하지 않음.
4. Δφ = φ − φ₀, Δθ = θ − θ₀, Δψ = ψ − ψ₀, ω_roll = 롤 각속도.

### 5.3 기울임(Tilt) 인식 상태 기계

```mermaid
stateDiagram-v2
    [*] --> IDLE
    IDLE --> RISING: |Δφ| > θ_start 그리고 |ω_roll| > ω_min
    RISING --> HOLD: |Δφ| ≥ θ_on
    RISING --> IDLE: 상승 시간 > T_rise_max (느린 자세 변화)
    note right of HOLD
        유지 ≥ T_dwell → TILT_START 발행 (활성 창일 때만)
        유지 ≥ T_hold_long → TILT_HOLD 발행
    end note
    HOLD --> RETURNING: |Δφ| < θ_off
    RETURNING --> REFRACTORY: 복귀 시간 ≤ T_return_max → (TILT_START 미발행이면) TILT 발행
    RETURNING --> IDLE: 복귀 시간 초과 (자세 변경으로 간주)
    HOLD --> IDLE: 오염 (|Δθ| > θ_cross 또는 |Δψ| > ψ_cross)
    REFRACTORY --> IDLE: T_refractory 경과
```

**발행 시점 전략 (2단계)**
- **활성 창 안**(§5.6): 기울인 상태가 `T_dwell`만큼 유지되면 즉시 `TILT_START`를 발행해 `REPLAY_LAST`를 시작한다 → 지연 최소화. 계속 유지해 `T_hold_long`에 도달하면 `TILT_HOLD`를 발행해 `EXPAND`로 전환(재생을 `detail`로 크로스페이드)한다. 사용자 경험: **"기울이면 다시 듣기, 계속 기울이고 있으면 자세히"**.
- **활성 창 밖**: 오탐 억제를 위해 기울였다가 **원위치로 돌아온 뒤에야** `TILT`를 발행한다 (완결 동작 요구).

### 5.4 파라미터 (기본값)

| 파라미터 | 활성 창 안 | 활성 창 밖 | 범위 | 설명 |
|---|---|---|---|---|
| `θ_start` | 6° | 8° | 4~12° | 상승 시작 감지 |
| `θ_on` | 15° | 22° | 10~30° | 기울임 인정 각도 |
| `θ_off` | 7° | 7° | 4~10° | 원위치 판정 |
| `ω_min` | 30°/s | 45°/s | 20~80°/s | 최소 롤 각속도 (느린 자세 변화 배제) |
| `T_rise_max` | 600ms | 500ms | | |
| `T_dwell` | 150ms | 250ms | 100~400ms | 최소 유지 시간 |
| `T_hold_long` | 1000ms | 1000ms | 700~1500ms | 유지 → EXPAND |
| `T_return_max` | 1000ms | 800ms | | |
| `θ_cross` | 15° | 12° | | 기울임 중 피치 변화 허용치 (끄덕임 배제) |
| `ψ_cross` | 20° | 15° | | 기울임 중 요 변화 허용치 (고개 돌림 배제) |
| `T_refractory` | 800ms | 1200ms | | 재발행 금지 |

캘리브레이션(§5.7)이 사용자별로 `θ_on`, `ω_min`을 덮어쓴다.

### 5.5 끄덕임·젓기 (옵션)

| 제스처 | 판정 | 기본 매핑 | 기본 상태 |
|---|---|---|---|
| **끄덕임 (Nod)** | 피치 진폭 > 10°, 1.2초 내 아래-위 1~2주기, 롤·요 변화 작음 | `FEEDBACK_UP` — 힌트 재생 종료 후 5초 안에서만 | **꺼짐** (대화 중 맞장구 끄덕임이 매우 잦음) |
| **젓기 (Shake)** | 요 진폭 > 15°, 1.0초 내 방향 전환 ≥ 2회 | `STOP` — 힌트 재생 중에만 | 켜짐 |

> 끄덕임·젓기를 기본 매핑에서 제외한 근거는 [ADR-0004](../adr/0004-head-tilt-as-replay-gesture.md).

### 5.6 활성 창 (Arming Window)

| 설정 | 동작 |
|---|---|
| **힌트 후 활성 (기본)** | 힌트 재생 종료 후 120초 동안 "활성 창 안" 파라미터 적용. 이후엔 "밖" 파라미터 |
| 항상 활성 | 항상 "안" 파라미터. 오탐 증가를 감수하고 반응성 우선 |
| 힌트 후에만 | 활성 창 밖에서는 헤드 제스처를 완전히 무시 |

추가 옵션 (기본 꺼짐):
- **힌트 없을 때 기울이면 새 힌트 요청** — G1 원칙의 예외. 손을 쓸 수 없는 사용자용.
- **좌우 구분** — 오른쪽 기울임 = `REPLAY_LAST`, 왼쪽 기울임 = `PREV_HINT`.

### 5.7 캘리브레이션 (온보딩 O-6, 설정에서 재실행)
1. **의도 동작 수집**: "고개를 오른쪽으로 살짝 기울였다 돌아오세요" ×5, 왼쪽 ×5. 각 시도의 최대 |Δφ|, 최대 |ω_roll|, 지속 시간 측정.
2. **자연 동작 수집**: 30초 동안 화면의 질문에 소리 내어 답하기(말하며 자연스럽게 움직이도록 유도). 자연 동작 중 |Δφ|의 99백분위 `p99_nat` 측정.
3. 값 결정:
   - `θ_on(안) = clamp(0.6 × 의도 최대각 중앙값, 10°, 25°)`
   - `θ_on(밖) = max(θ_on(안) + 5°, p99_nat + 4°)`
   - `ω_min = clamp(0.5 × 의도 최대 각속도 중앙값, 20°/s, 80°/s)`
4. 검증: 같은 화면에서 5회 테스트 → 4회 이상 인식되면 완료. 아니면 각도를 낮춰 재시도.
5. 결과는 기기 내 저장. 원시 모션 데이터는 저장하지 않고 통계값만 남긴다.

### 5.8 오탐 억제
- **걷기 감지**: userAcceleration 크기의 2초 RMS > 0.15g 또는 1.5~2.5Hz 주기성 → 헤드 제스처 전부 무시.
- **고개 돌림 중**: |Δψ| > 30°인 동안은 기준 자세 갱신만 하고 인식 안 함.
- **자세 변경**: 상승 시간 초과·복귀 시간 초과는 자세 변경으로 간주(§5.3).
- **오탐 추정 지표**: `REPLAY_LAST` 직후 2초 안에 `STOP`(젓기 또는 버튼)이 오면 오탐 후보로 집계 → 세션당 3회 이상이면 디브리프에서 재캘리브레이션 제안.

### 5.9 참조 의사코드

```swift
actor HeadGestureRecognizer {
    private var state: TiltState = .idle
    private var baseline = BaselineTracker(window: .seconds(3), stillThreshold: 10) // °/s
    var params: TiltParams                       // 캘리브레이션 반영
    var isArmed: () -> Bool                      // HintScheduler가 제공

    func ingest(_ s: MotionSample) -> [HeadGesture] {
        if WalkDetector.isWalking(s) { state = .idle; return [] }
        if state == .idle { baseline.update(s) }
        let d = baseline.delta(s)                // Δφ, Δθ, Δψ, ω_roll
        let p = isArmed() ? params.armed : params.unarmed
        var out: [HeadGesture] = []

        switch state {
        case .idle:
            if abs(d.roll) > p.thetaStart, abs(d.rollRate) > p.omegaMin {
                state = .rising(start: s.t, side: d.roll > 0 ? .right : .left)
            }
        case let .rising(start, side):
            if abs(d.roll) >= p.thetaOn { state = .hold(since: s.t, side: side, emitted: []) }
            else if s.t - start > p.riseMax { state = .idle }
        case .hold(let since, let side, var emitted):
            if abs(d.pitch) > p.pitchCross || abs(d.yaw) > p.yawCross { state = .idle; break }
            let held = s.t - since
            if isArmed(), held >= p.dwell, !emitted.contains(.start) { out.append(.tiltStart(side)); emitted.insert(.start) }
            if held >= p.holdLong, !emitted.contains(.hold) { out.append(.tiltHold(side)); emitted.insert(.hold) }
            state = abs(d.roll) < p.thetaOff ? .returning(at: s.t, side: side, emitted: emitted)
                                             : .hold(since: since, side: side, emitted: emitted)
        case let .returning(at, side, emitted):
            if s.t - at <= p.returnMax {
                if emitted.isEmpty { out.append(.tilt(side)) }
                state = .refractory(until: s.t + p.refractory)
            } else { state = .idle }
        case let .refractory(until):
            if s.t >= until { state = .idle }
        }
        return out
    }
}
```

### 5.10 테스트 모드
설정 > 제스처 > 테스트: 실시간 각도 게이지(Δφ/Δθ/Δψ), 임계선, 인식 이벤트 로그를 표시해 사용자가 감도를 체감·조정한다.

## 6. AirPods 스템 (PoC 후 opt-in)

| 후보 메커니즘 | 동작 | 불확실성 |
|---|---|---|
| **원격 명령** (`MPRemoteCommandCenter`: play/pause · next · previous) | 1회 = `REQUEST_HINT`, 2회 = `REPLAY_LAST`, 3회 = `PREV_HINT` | 녹음 중심(`.playAndRecord`) 상태에서 앱이 "지금 재생 중" 앱으로 인정되어 명령을 받는지 불확실. 무음 재생으로 억지로 유지하는 방식은 심사 리스크로 **채택하지 않음** |
| **입력 음소거 제스처** (`AVAudioApplication` 입력 음소거 상태 변경) | 누름 = 입력 음소거 토글 → `PAUSE/RESUME_LISTENING`으로 매핑 (의미 일치) | AirPods 마이크를 쓰는 프로파일 B에서만 의미 있음 |

- 길게 누르기(소음 제어)·Siri 호출 등 시스템 기능과 겹치는 동작은 사용하지 않는다.
- 사용자는 "스템 누름 = 음악 일시정지"를 기대하므로, 켤 때 매핑을 명확히 안내한다.

## 7. Apple Watch

### 7.1 화면과 입력

| 요소 | 동작 |
|---|---|
| 큰 [힌트] 버튼 | 탭 / **더블 탭**(`.handGestureShortcut(.primaryAction)`) → `REQUEST_HINT` |
| 큰 버튼 길게 누름 | `EXPAND` |
| [다시] 버튼 | `REPLAY_LAST` |
| [중단] 버튼 | `STOP` (재생 중에만 표시) |
| ★ 버튼 | `MARK_MOMENT` |
| 👍 / 👎 | 마지막 힌트 평가 (힌트 후 30초간 표시) |
| 디지털 크라운 | 힌트 기록 스크롤 → 탭하면 해당 힌트를 AirPods로 재생 (`targetHintID`) |
| 일시정지 | `PAUSE/RESUME_LISTENING` |

더블 탭 동작은 설정으로 "상황에 따라"(힌트 후 10초 안 = `REPLAY_LAST`, 그 외 = `REQUEST_HINT`)로 바꿀 수 있다. 기본은 G1 원칙에 따라 항상 `REQUEST_HINT`.

### 7.2 햅틱 패턴

| 이벤트 | 패턴 (`WKHapticType`) |
|---|---|
| 제스처 인식 확인 | `.click` |
| 힌트 준비됨 (햅틱 우선 모드) | `.notification` |
| Push 힌트 곧 재생 | `.directionUp` |
| 생성 실패 | `.failure` |
| 오프라인 전환 | `.retry` |
| 듣기 일시정지 / 재개 | `.stop` / `.start` |

### 7.3 통신
- 워치 → iPhone: `WCSession.sendMessage` (도달 가능할 때). 응답 핸들러로 수신 확인. 목표 지연 p90 ≤ 400ms (PoC-06).
- iPhone → 워치: 힌트 텍스트·상태·햅틱 명령. 메시지 형식은 [07](07-api-protocol.md) §6.
- 도달 불가 시: 워치는 버튼을 비활성 표시하고, iPhone은 워치 햅틱 대신 AirPods 이어콘만 사용.

### 7.4 실행 유지
- 더블 탭과 화면 표시는 워치 앱이 전면일 때 동작한다. 손목을 내려도 "시계로 돌아가기" 시간 동안 앱이 전면에 남으므로, 온보딩에서 Airpathy 앱의 해당 시간을 **1시간**으로 설정하도록 안내한다.
- 확장 런타임 세션(`WKExtendedRuntimeSession`)은 허용된 세션 유형에 이 용도가 해당하지 않으므로 사용하지 않는다.

## 8. iPhone

### 8.1 액션 버튼 (iPhone 15 Pro 이후)
- `AppShortcutsProvider`로 `RequestHintIntent`를 노출. 사용자가 설정 > 액션 버튼에서 지정.
- `openAppWhenRun = false`. 라이브 중에는 앱이 오디오 백그라운드로 실행 중이므로 같은 프로세스의 HintScheduler에 바로 전달.
- 라이브가 아닐 때 누르면 "라이브 세션이 없습니다" 햅틱/알림만.
- 목표 지연: 누름 → InputHub 도달 p90 ≤ 500ms (PoC-07).

### 8.2 뒷면 탭 (Back Tap)
- 손쉬운 사용 > 터치 > 뒷면 탭 > 이중 탭 → 단축어 "Airpathy 힌트"(= `RequestHintIntent`). 삼중 탭 → "Airpathy 표시"(= `MarkMomentIntent`).
- 화면 꺼짐·주머니 속 동작 여부는 PoC-07. 오작동(주머니 속 마찰) 빈도도 측정.

### 8.3 Live Activity
- 잠금 화면·다이내믹 아일랜드: 경과 시간, 상태, 마지막 힌트 1줄.
- 버튼: `Button(intent:)` + `LiveActivityIntent` → [다시 듣기] [자세히] [일시정지].
- 힌트 텍스트 표시는 설정으로 끌 수 있다 (화면을 남이 볼 수 있는 상황).

### 8.4 제어 센터 / 잠금 화면 컨트롤
- `ControlWidgetButton`: "Airpathy 힌트" (`RequestHintIntent`), `ControlWidgetToggle`: "Airpathy 듣기" (일시정지/재개).

### 8.5 앱 화면
- 라이브 화면(SC-05) 큰 버튼 4개: 힌트 / 다시 / 자세히 / 일시정지.
- 엎어두기 모드에서는 터치 입력 없음.

### 8.6 제외한 입력
| 입력 | 제외 이유 |
|---|---|
| 볼륨 버튼 가로채기 | 공개 API 없음, 심사 리스크 |
| 음성 명령 (Siri) | 상대에게 들림 — 제품 원칙 P3 위배 |
| 기기 흔들기 | 오탐, 눈에 띔 |

## 9. 사용자 설정 (SC-08)

| 설정 | 기본값 |
|---|---|
| 헤드 제스처 사용 | 켜짐 (지원 기기) |
| 기울임 감도 (캘리브레이션 값 기준 ±) | 0 |
| 활성 창 | 힌트 후 120초 |
| 힌트 없을 때 기울이면 새 힌트 요청 | 꺼짐 |
| 좌우 구분 | 꺼짐 |
| 기울여 유지 → 자세히 | 켜짐 |
| 젓기 → 재생 중단 | 켜짐 |
| 끄덕임 → 좋아요 | 꺼짐 |
| 워치 더블 탭 동작 | 힌트 요청 |
| 스템 매핑 | 꺼짐 (PoC 후 제공) |
| 확인 틱 소리 | 켜짐 |

## 10. 요구사항

| ID | 요구사항 | 우선순위 |
|---|---|---|
| FR-GES-001 | 모든 입력은 InputHub에서 표준 액션으로 정규화되어야 한다 | P0 |
| FR-GES-002 | 고개 기울임은 `REPLAY_LAST`로 매핑되며, 네트워크 없이 재생되어야 한다 | P0 |
| FR-GES-003 | 기울인 채 유지하면 `EXPAND`로 전환되어야 한다 | P1 |
| FR-GES-004 | 활성 창 안/밖에 서로 다른 인식 파라미터를 적용해야 한다 | P0 |
| FR-GES-005 | 캘리브레이션 결과를 사용자별로 적용해야 하며 원시 모션 데이터는 저장하지 않아야 한다 | P0 |
| FR-GES-006 | 걷는 중에는 헤드 제스처를 무시해야 한다 | P1 |
| FR-GES-007 | Apple Watch 더블 탭으로 `REQUEST_HINT`를 보낼 수 있어야 한다 | P0 |
| FR-GES-008 | iPhone 액션 버튼에 `RequestHintIntent`를 지정할 수 있어야 한다 | P0 |
| FR-GES-009 | Live Activity에서 다시 듣기·자세히·일시정지를 실행할 수 있어야 한다 | P1 |
| FR-GES-010 | 서로 다른 소스의 같은 액션은 600ms 내 중복 제거되어야 한다 | P0 |
| FR-GES-011 | 인식된 모든 제스처에 즉시 확인 피드백(틱/햅틱)을 제공해야 한다 | P0 |
| FR-GES-012 | 스템 매핑은 PoC-05 통과 전에는 노출하지 않아야 한다 | P0 |
| FR-GES-013 | 헤드 제스처 인식 지연(동작 시작 → 액션 발행)은 활성 창 안 p90 ≤ 450ms여야 한다 | P1 |
