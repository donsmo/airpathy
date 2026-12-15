# 02. 시스템 아키텍처 (System Architecture)

| 항목 | 내용 |
|---|---|
| 문서 상태 | Draft v0.1 |
| 관련 문서 | [03 오디오](03-audio-pipeline.md), [04 제스처](04-gesture-input.md), [05 힌트 엔진](05-hint-engine.md), [07 API·프로토콜](07-api-protocol.md) |

---

## 1. 설계 목표

| ID | 목표 | 설명 |
|---|---|---|
| AG-1 | **저지연** | 요청 → 힌트 음성 시작 p50 ≤ 2.0초. 다시 듣기는 로컬에서 즉시 |
| AG-2 | **로컬 우선** | 오디오·모션 처리는 기기 내. 서버로는 텍스트만 |
| AG-3 | **입력 소스 독립성** | 어떤 기기·제스처로 들어와도 동일한 액션으로 정규화 |
| AG-4 | **프로바이더 교체 가능** | Claude가 기본이자 기준 구현. LLM 호출부는 인터페이스 뒤에 둔다 |
| AG-5 | **우아한 저하** | 네트워크·워치·헤드 모션 중 무엇이 빠져도 핵심 기능(요청·다시 듣기)은 유지 |
| AG-6 | **append-only 대화** | LLM 대화 이력은 추가만 한다. 캐시 적중과 사고 블록 보존을 위해 이전 턴을 수정하지 않는다 |

## 2. 전체 구성도

```mermaid
flowchart TB
    subgraph AirPods["AirPods Pro (2/3)"]
        APSPK[스피커 출력]
        APIMU[헤드 모션 IMU]
        APSTEM[스템 센서]
        APMIC[마이크<br/>프로파일 B에서만]
    end

    subgraph Watch["watchOS 앱"]
        WUI[Live UI]
        WGES[제스처: 더블 탭 · 버튼 · 크라운]
        WHAP[햅틱 출력]
        WBR[WatchBridge Client]
    end

    subgraph Phone["iOS 앱"]
        direction TB
        SC[SessionCoordinator]
        subgraph Audio["오디오 파이프라인"]
            CAPT[AudioCaptureService]
            VAD[VoiceActivityDetector]
            STT[TranscriptionService]
            DIA[DiarizationService]
            TURN[TurnSegmenter + QuestionDetector]
        end
        TS[(TranscriptStore)]
        subgraph Input["입력"]
            HG[HeadGestureRecognizer]
            STEM[StemCommandAdapter]
            WB[WatchBridge Host]
            AI[App Intents<br/>액션 버튼 · Live Activity · 제어 센터]
            HUB[InputHub]
        end
        HSCH[HintScheduler]
        HC[HintClient<br/>WebSocket]
        OFF[OfflineCueEngine]
        OUT[SpeechOutputService<br/>TTS · 이어콘 · 재생 캐시]
        LA[LiveActivityController]
        DB[(로컬 저장소<br/>SwiftData)]
        TEL[Telemetry]
    end

    subgraph Relay["Airpathy Relay (서버)"]
        GW[API Gateway<br/>Auth · Rate limit]
        LSM[LiveSessionManager]
        PA[PromptAssembler]
        HP[HintProvider 인터페이스]
        CA[ClaudeAdapter]
        SP[StreamParser<br/>부분 JSON → headline]
        BRF[BriefingService]
        DBF[DebriefService]
        MCP[MCP Server]
        PG[(PostgreSQL)]
        RD[(Redis)]
    end

    CLAUDE[(Claude API<br/>/v1/messages)]
    CLIENTS[Claude 앱 등<br/>MCP 클라이언트]

    APMIC -.-> CAPT
    CAPT --> VAD --> STT --> DIA --> TURN --> TS
    TURN --> HSCH
    APIMU --> HG --> HUB
    APSTEM --> STEM --> HUB
    WGES --> WBR <--> WB --> HUB
    AI --> HUB
    HUB --> HSCH
    HSCH <--> HC <-->|WSS| GW
    HSCH <--> OFF
    HSCH --> OUT --> APSPK
    HSCH --> WB
    WBR --> WHAP
    WBR --> WUI
    HSCH --> LA
    SC --- HSCH
    SC --- DB
    GW --> LSM --> PA --> HP --> CA <-->|HTTPS stream| CLAUDE
    CA --> SP --> LSM
    GW --> BRF --> HP
    GW --> DBF --> HP
    LSM --- RD
    BRF --- PG
    CLIENTS <-->|MCP| MCP --- PG
```

## 3. iOS 앱 모듈

| 모듈 | 책임 | 주요 프레임워크 | 상세 |
|---|---|---|---|
| **SessionCoordinator** | 세션 상태 기계(Idle/Live/Paused/Debrief), 모듈 수명 관리, Pre-flight 점검 | Swift Concurrency (actor) | §6 |
| **AudioCaptureService** | AVAudioSession 구성, 입력 경로 선택, 16kHz mono 변환, 링 버퍼 | AVFoundation (AVAudioEngine) | [03](03-audio-pipeline.md) §2~4 |
| **VoiceActivityDetector** | 음성 구간 검출, 사용자 발화 중 여부 신호 | Core ML (경량 VAD 모델) | [03](03-audio-pipeline.md) §5 |
| **TranscriptionService** | 스트리밍 온디바이스 STT, 임시/확정 결과 | Speech (SpeechAnalyzer / SpeechTranscriber) | [03](03-audio-pipeline.md) §6 |
| **DiarizationService** | 화자 라벨링 (S / C1 / C2…) | Core ML (화자 임베딩) | [03](03-audio-pipeline.md) §7 |
| **TurnSegmenter / QuestionDetector** | 발화 경계, 질문 후보 감지, TurnEvent 발행 | 규칙 + 경량 분류 | [03](03-audio-pipeline.md) §8 |
| **TranscriptStore** | 세션 전사문 (append-only), 서버 전송 커서 관리 | SwiftData | [08](08-data-model.md) |
| **HeadGestureRecognizer** | 헤드 모션 → 기울임/유지/끄덕임/젓기 이벤트 | CoreMotion (CMHeadphoneMotionManager) | [04](04-gesture-input.md) §5 |
| **StemCommandAdapter** | AirPods 스템 누름 → 액션 (PoC 결과에 따라) | MediaPlayer (MPRemoteCommandCenter), AVAudioApplication | [04](04-gesture-input.md) §6 |
| **WatchBridge Host** | 워치와 양방향 메시지 | WatchConnectivity | [04](04-gesture-input.md) §7, [07](07-api-protocol.md) §6 |
| **App Intents** | 액션 버튼, 뒷면 탭(단축어), Live Activity 버튼, 제어 센터 컨트롤 | AppIntents, ActivityKit, WidgetKit | [04](04-gesture-input.md) §8 |
| **InputHub** | 모든 입력을 표준 `ActionEvent`로 정규화, 중복 제거, 상태 의존 해석 | — | [04](04-gesture-input.md) §4 |
| **HintScheduler** | 트리거 정책(Pull/Push), 힌트 수명주기, 전달 타이밍(바지인), 쿨다운 | — | [05](05-hint-engine.md) §2 |
| **HintClient** | Relay WebSocket 연결, 재연결·재동기화, 스트림 이벤트 수신 | URLSessionWebSocketTask | [07](07-api-protocol.md) §4 |
| **OfflineCueEngine** | 오프라인 시 예상 질문 매칭 → 큐 카드 재생 | Foundation Models (온디바이스 LLM), NaturalLanguage | [05](05-hint-engine.md) §11 |
| **SpeechOutputService** | TTS 합성 → 버퍼 캐시, 이어콘, 재생/중단/페이드, 재생 큐 | AVSpeechSynthesizer, AVAudioPlayerNode | [03](03-audio-pipeline.md) §10~11 |
| **LiveActivityController** | 잠금 화면/다이내믹 아일랜드 상태 갱신 | ActivityKit | [04](04-gesture-input.md) §8.3 |
| **Telemetry** | 지연 구간 타임스탬프, 제스처 통계 (내용 없음) | OSLog, MetricKit | [10](10-quality-nfr-testing.md) §3 |

## 4. watchOS 앱 모듈

| 모듈 | 책임 |
|---|---|
| **LiveView** | 마지막 힌트, 큰 기본 버튼(`.handGestureShortcut(.primaryAction)`), 상태 아이콘 |
| **WatchBridge Client** | `WCSession.sendMessage`로 액션 전송(저지연), 힌트 텍스트·상태 수신 |
| **HapticPlayer** | 힌트 준비/Push/오류/확인 햅틱 패턴 |
| **HistoryView** | 디지털 크라운 스크롤, 탭 → iPhone에 특정 힌트 재생 요청 |

워치는 **상태를 소유하지 않는다**. 모든 판단은 iPhone의 InputHub/HintScheduler가 한다. 워치는 입력 장치이자 보조 디스플레이다.

## 5. Relay 서버 모듈

| 모듈 | 책임 |
|---|---|
| **API Gateway** | Sign in with Apple 토큰 교환, JWT 검증, App Attest 검증, 사용자별 rate limit · 월 사용량 한도 |
| **LiveSessionManager** | 라이브 세션별 대화 상태(append-only 메시지 배열), 전사 델타 버퍼, 진행 중 요청 취소, 세션 TTL. 상태는 메모리 + Redis(재연결용, 짧은 TTL) |
| **PromptAssembler** | 시스템 프롬프트 + Context Pack + 전사 델타 + 트리거를 요청으로 조립. **결정적 직렬화**(캐시 접두사 안정성) |
| **HintProvider (인터페이스)** | LLM 호출 추상화. 구현: `ClaudeAdapter`(기준), 기타 어댑터 |
| **ClaudeAdapter** | Anthropic TypeScript SDK로 Messages API 스트리밍 호출, 폴백, 오류 매핑, usage 기록 |
| **StreamParser** | 구조화 출력(JSON) 스트림을 부분 파싱해 `speak` · `headline` 확정 즉시 클라이언트로 전송 |
| **BriefingService** | 브리핑 채팅(SSE), 첨부 파일 처리, Context Pack 생성 |
| **DebriefService** | 세션 종료 후 디브리프 생성 |
| **MCP Server** | Claude 앱 등 외부 MCP 클라이언트에 Context Pack 생성·세션 조회 도구 제공 ([06](06-briefing-debrief.md) §7) |
| **Observability** | OpenTelemetry 트레이스(구간 지연), 내용 없는 로그, 비용 지표 |

Relay가 필요한 이유와 대안은 [ADR-0002](../adr/0002-relay-server-for-llm-access.md).

## 6. 핵심 데이터 흐름

### 6.1 Pull 힌트 (사용자 요청)

```mermaid
sequenceDiagram
    autonumber
    participant W as Apple Watch
    participant H as InputHub
    participant S as HintScheduler
    participant R as Relay
    participant C as Claude API
    participant O as SpeechOutput
    participant A as AirPods

    W->>H: doubleTap (WCSession)
    H->>S: ActionEvent(REQUEST_HINT, source=watch)
    S-->>A: 확인 틱 (40ms)
    S->>R: hint.request {trigger:pull, cursor} + 미전송 전사 델타
    R->>C: POST /v1/messages (stream, 캐시된 접두사 + 새 user 턴)
    C-->>R: 스트림 이벤트 (thinking … text JSON 조각)
    R-->>S: hint.headline {speak:true, headline, kind}
    S->>O: synthesize(headline) — 재생 캐시에 저장
    O->>A: 이어콘 + 힌트 음성
    C-->>R: 나머지 (detail, source_refs, …) + message_stop
    R-->>S: hint.final {hint 전체}
    S->>O: synthesize(detail) — 자세히 듣기 대비 선합성
    S-->>W: hint 텍스트 표시
```

### 6.2 Push 힌트 (질문 감지)

```mermaid
sequenceDiagram
    autonumber
    participant T as TurnSegmenter
    participant S as HintScheduler
    participant R as Relay
    participant C as Claude API
    participant O as SpeechOutput

    T->>S: TurnEvent(speaker=C1, isQuestionCandidate=true)
    S->>S: 정책 검사 (모드 · 쿨다운 · 진행 중 힌트)
    S->>R: hint.request {trigger:push_question}
    R->>C: stream
    C-->>R: {"speak": false, ...}
    R-->>S: hint.skipped {reason:"user_can_handle"}
    Note over S: 아무 것도 재생하지 않음
    T->>S: TurnEvent(speaker=C1, isQuestionCandidate=true)
    S->>R: hint.request {trigger:push_question}
    R->>C: stream
    C-->>R: {"speak": true, "headline": ...}
    R-->>S: hint.headline
    S->>S: 사용자 발화 중? → 보류 (최대 6초 유효)
    S->>O: 재생
```

### 6.3 다시 듣기 (로컬 전용)

```mermaid
sequenceDiagram
    participant AP as AirPods 헤드 모션
    participant HG as HeadGestureRecognizer
    participant H as InputHub
    participant S as HintScheduler
    participant O as SpeechOutput
    AP->>HG: attitude 스트림 (~25Hz)
    HG->>H: GestureEvent(tilt, side=right, confidence=0.93)
    H->>S: ActionEvent(REPLAY_LAST)
    S->>O: play(cachedAudio[lastHint])
    Note over S,O: 네트워크 호출 없음. 목표 p90 ≤ 300ms
```

## 7. 동시성 모델 (iOS)

| 실행 컨텍스트 | 담당 | 규칙 |
|---|---|---|
| 실시간 오디오 스레드 | 입력 탭 콜백, 링 버퍼 쓰기 | 할당·락·로그 금지. 버퍼 복사만 |
| `AudioActor` | VAD, STT 입력 공급, 화자 분리 | 링 버퍼에서 소비 |
| `MotionActor` | 헤드 모션 수신·인식 | 전용 `OperationQueue`에서 콜백 → actor로 전달 |
| `HintActor` (HintScheduler) | 트리거 정책·힌트 상태 | 모든 액션·턴 이벤트는 이 actor로 직렬화 |
| `NetworkActor` (HintClient) | WebSocket 송수신 | 재연결 백오프 |
| `MainActor` | UI, Live Activity 갱신 | 상태 스냅샷만 구독 |

## 8. 연결 모드

| 모드 | 경로 | 용도 | 비고 |
|---|---|---|---|
| **Relay (기본)** | iOS → Relay → Claude API | 일반 사용자 | 키는 서버에만. 사용량 한도·과금 관리 |
| **Direct (BYOK, 개발자 모드)** | iOS → Claude API (HTTPS) | 개인 사용·개발 | 사용자 API 키를 Keychain에 보관. PromptAssembler 규칙을 Swift로 동일 구현. 공식 Swift SDK가 없으므로 Messages API를 HTTP로 직접 호출 |
| **Offline** | iOS 단독 | 네트워크 단절 | 큐 카드 + 온디바이스 매칭만 ([05](05-hint-engine.md) §11) |

## 9. 기술 스택

| 영역 | 선택 | 비고 |
|---|---|---|
| iOS | iOS 26+, Swift 6, SwiftUI, Swift Concurrency, SwiftData | SpeechAnalyzer · Foundation Models 사용을 위해 iOS 26 최소 |
| watchOS | watchOS 26+ | 더블 탭 `.handGestureShortcut`은 watchOS 11+ 이지만 iOS와 맞춤 |
| 대상 하드웨어 | AirPods Pro 2 / Pro 3 (1차), 헤드 모션 지원 AirPods·Beats (최선 노력), Apple Watch Series 9+/Ultra 2+ (더블 탭), iPhone 15 Pro+ (액션 버튼) | 액션 버튼·더블 탭 없는 기기는 다른 입력으로 대체 |
| Relay 런타임 | TypeScript, Node.js 22 LTS | |
| LLM SDK | `@anthropic-ai/sdk` (공식 TypeScript SDK) | 스트리밍, 구조화 출력, 타입 사용 |
| Relay 프레임워크 | Fastify + `ws` | REST + WebSocket + SSE |
| 저장소 | PostgreSQL (계정·Context Pack·디브리프, 필드 단위 암호화), Redis (라이브 세션 단기 상태) | 전사문은 서버에 기본 비저장 |
| 배포 | 컨테이너 (예: Cloud Run / Fly.io), 리전: 사용자 근접 | WebSocket 지원 필수 |
| 관측 | OpenTelemetry, 구조화 로그(내용 제외) | |
| 인증 | Sign in with Apple, 자체 JWT (짧은 수명), App Attest | |

## 10. 주요 설계 결정 (ADR)

| ADR | 결정 | 요지 |
|---|---|---|
| [0001](../adr/0001-on-device-stt-text-only-upload.md) | 온디바이스 STT, 텍스트만 전송 | 개인정보·대역폭·지연 |
| [0002](../adr/0002-relay-server-for-llm-access.md) | Relay 서버 경유 LLM 접근 | 키 보호, 프롬프트 개선 배포, 사용량 관리 |
| [0003](../adr/0003-pull-first-hint-policy.md) | Pull 우선 힌트 정책 | 대화 방해 최소화, 신뢰 |
| [0004](../adr/0004-head-tilt-as-replay-gesture.md) | 고개 기울임 = 다시 듣기 | 끄덕임·젓기는 대화 중 자연 발생이 잦아 기본 매핑에서 제외 |
| [0005](../adr/0005-iphone-mic-capture-airpods-output.md) | iPhone 마이크 캡처 + AirPods 출력 기본 | AirPods 마이크는 상대 음성 수음이 약함 |
