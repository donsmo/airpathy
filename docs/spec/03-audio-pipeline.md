# 03. 오디오 파이프라인 명세 (Audio Pipeline)

| 항목 | 내용 |
|---|---|
| 문서 상태 | Draft v0.1 |
| 관련 문서 | [02 아키텍처](02-architecture.md), [05 힌트 엔진](05-hint-engine.md), [ADR-0001](../adr/0001-on-device-stt-text-only-upload.md), [ADR-0005](../adr/0005-iphone-mic-capture-airpods-output.md) |

---

## 1. 목표와 제약

| 구분 | 내용 |
|---|---|
| 입력 목표 | 사용자(S)와 상대방(C)의 발화를 모두 전사하고 화자를 구분한다 |
| 출력 목표 | 힌트를 AirPods로만, 짧고 또렷하게 재생한다. 상대 목소리를 덮지 않는다 |
| 개인정보 | 원시 오디오는 메모리 링 버퍼(최대 30초)에만 존재하며 저장·전송하지 않는다 |
| 하드웨어 제약 | AirPods 마이크는 착용자 음성에 최적화(빔포밍·소음 억제)되어 **상대방 음성 수음이 약하다**. Bluetooth 마이크(HFP)를 쓰면 출력 음질도 낮아진다 |
| OS 제약 | 백그라운드 녹음은 전경에서 시작한 오디오 세션이 유지될 때만 가능. 헤드 모션 수신의 백그라운드 동작은 PoC로 확인 필요 ([11](11-roadmap-risks.md) PoC-02) |

## 2. 캡처 프로파일

| 프로파일 | 입력 | 출력 | 장점 | 단점 | 기본값 |
|---|---|---|---|---|---|
| **A. 테이블 마이크** | iPhone 내장 마이크 (테이블 위, 엎어두기 가능) | AirPods (A2DP) | 양쪽 화자 고르게 수음, 고음질 출력 | 화자 분리가 순수 음성 특징에 의존, 휴대폰을 테이블에 둬야 함 | ✅ |
| **B. 이어폰 마이크** | AirPods 마이크 (HFP) | AirPods (HFP) | 휴대폰을 주머니에 둘 수 있음, 본인 음성 매우 깨끗 | 상대 음성 약함 → 상대 질문 감지 품질 저하, 출력 음질 저하 | |
| **C. 외장 마이크** | 유선/USB-C 마이크 (예: 클립형) | AirPods (A2DP) | 최고 수음 품질 | 별도 장비, 눈에 띔 | |

결정 근거: [ADR-0005](../adr/0005-iphone-mic-capture-airpods-output.md).

> 검증 항목: iOS 26에서 AirPods(H2 칩) 고품질 녹음 옵션이 서드파티 앱에 제공되는 경우, 프로파일 B의 상대 음성 수음 개선 여부를 PoC-03에서 측정한다.

## 3. 오디오 세션 구성

### 3.1 AVAudioSession 설정

| 프로파일 | category | mode | options | 입력 지정 |
|---|---|---|---|---|
| A | `.playAndRecord` | `.default` | `.allowBluetoothA2DP`, `.duckOthers` | `setPreferredInput(builtInMic)`. 데이터 소스는 후면(엎어두기) 또는 하단(세워두기) 자동 선택 |
| B | `.playAndRecord` | `.voiceChat` | Bluetooth HFP 허용 옵션, `.duckOthers` | AirPods (Bluetooth HFP) |
| C | `.playAndRecord` | `.default` | `.allowBluetoothA2DP`, `.duckOthers` | 외장 입력 포트 |

- 선호 샘플레이트 48kHz, I/O 버퍼 10ms. 내부 처리용으로 16kHz mono Float32로 변환한다.
- `.allowBluetoothA2DP`만 켜고 HFP를 허용하지 않으면 출력은 AirPods(A2DP), 입력은 내장 마이크로 잡히는 것이 프로파일 A의 전제다 → **PoC-01에서 경로 확정**.
- 출력 경로가 AirPods가 아니게 되면(분리·연결 끊김) 즉시 재생을 멈추고 듣기를 일시정지한다. **스피커 재생 금지**는 어떤 경우에도 지켜야 하는 불변 조건이다.

### 3.2 인터럽션·경로 변경 처리

| 알림 | 처리 |
|---|---|
| `interruptionNotification` (began) | 전화·Siri 등 → 듣기 일시정지, 진행 중 힌트 요청 취소, 상태 `Paused(reason: interruption)` |
| `interruptionNotification` (ended, shouldResume) | 사용자 확인(워치 진동 + 버튼) 후 재개. 자동 재개는 설정 옵션 |
| `routeChangeNotification` (oldDeviceUnavailable) | AirPods 분리 → 즉시 정지 + 워치/알림 경고 |
| `routeChangeNotification` (newDeviceAvailable) | AirPods 재연결 → 재개 제안 |
| `mediaServicesWereResetNotification` | 오디오 엔진·세션 전체 재구성, STT 재시작 |

### 3.3 백그라운드·화면

- `UIBackgroundModes`: `audio`. 라이브 시작은 반드시 전경에서 한다.
- 잠금 상태에서도 녹음·재생·전사는 계속된다.
- **엎어두기 모드**: 라이브 화면에서 `isProximityMonitoringEnabled = true`로 설정하면, 휴대폰을 엎어 두었을 때 디스플레이가 꺼지고 앱은 전경을 유지한다. 헤드 모션 수신이 백그라운드에서 제한될 경우의 대책이다 (PoC-02 결과에 따라 기본값 결정).

## 4. 파이프라인

```mermaid
flowchart LR
    MIC[입력 노드<br/>48kHz] --> CONV[변환<br/>16kHz mono]
    CONV --> RB[(링 버퍼<br/>30초, 메모리 전용)]
    RB --> VAD[VAD<br/>20ms 프레임]
    RB --> STT[SpeechAnalyzer<br/>스트리밍 전사]
    VAD -->|음성 구간| DIA[화자 임베딩<br/>+ 라벨링]
    STT -->|임시/확정 결과<br/>+ 시간 범위| ALIGN[정렬<br/>전사 ↔ 화자]
    DIA --> ALIGN
    ALIGN --> TURN[TurnSegmenter<br/>QuestionDetector]
    TURN --> TS[(TranscriptStore)]
    TURN --> HS[HintScheduler]
    VAD -->|selfSpeaking 신호| HS
```

## 5. 음성 구간 검출 (VAD)

| 파라미터 | 기본값 | 설명 |
|---|---|---|
| 프레임 | 20ms | |
| 모델 | 경량 신경망 VAD (Core ML 변환, < 2MB) | 에너지 기반 사전 필터 후 적용 |
| 음성 판정 임계값 | 0.5 | |
| 최소 음성 길이 | 200ms | 짧은 잡음 무시 |
| 행오버 | 300ms | 단어 사이 짧은 쉼 흡수 |

출력 신호:
- `speechActive(t)` — 누군가 말하는 중
- `selfSpeaking(t)` — 사용자 본인이 말하는 중. 화자 검증(§7) 결과와 결합하며 판정 지연 목표 ≤ 500ms. 프로파일 B에서는 AirPods 마이크 에너지로 빠르게 판정 가능.

## 6. 음성 인식 (STT)

### 6.1 엔진

| 순위 | 엔진 | 조건 |
|---|---|---|
| 1 | **SpeechAnalyzer + SpeechTranscriber** (iOS 26, 온디바이스) | 대상 로케일 모델 설치 완료. 온보딩에서 자산 다운로드 |
| 2 | **SFSpeechRecognizer** (`requiresOnDeviceRecognition = true`) | 1번이 해당 로케일을 지원하지 않거나 실패 시 |
| (보류) | 클라우드 STT | 원시 음성이 기기를 떠나므로 기본 비활성. 별도 명시 동의 시에만 고려 ([ADR-0001](../adr/0001-on-device-stt-text-only-upload.md)) |

`TranscriptionProvider` 프로토콜 뒤에 두어 교체 가능하게 한다.

```swift
protocol TranscriptionProvider: Sendable {
    func start(locale: Locale, contextualStrings: [String]) async throws
    func feed(_ buffer: AVAudioPCMBuffer, at hostTime: UInt64)
    var results: AsyncStream<TranscriptionResult> { get }   // volatile / final
    func stop() async
}
```

### 6.2 동작 규칙
- **임시(volatile) 결과**: 기기 내에서만 사용 (질문 조기 감지, 화면 표시). 서버로 보내지 않는다.
- **확정(final) 결과**만 TranscriptStore에 기록하고 서버로 전송한다.
- 각 결과에 오디오 시간 범위(`t0`, `t1`)를 포함해 화자 라벨과 정렬한다.
- **문맥 강화**: Context Pack의 용어집(고객사명, 제품명, 인명, 전문 용어)을 인식기의 문맥 문자열로 주입한다.
- **숫자 정규화**: "십오 퍼센트" → "15%", "삼백만 원" → "300만 원". 확정 결과 후처리에서 수행하고 원문은 보존한다.
- 로케일: 세션 시작 시 Context Pack 언어로 결정 (ko-KR 기본). 혼용 대화 자동 전환은 Phase 3.

### 6.3 품질 목표
- 조용한 회의실, 프로파일 A, 1~1.5m 거리에서 한국어 WER ≤ 15% (PoC-04에서 측정).
- 발화 종료 → 확정 결과 지연 p50 ≤ 600ms.

## 7. 화자 분리 (Diarization)

### 7.1 목표
- 1차: **본인(S) vs 그 외**를 정확히. 힌트 정책(바지인, 상대 질문 감지)에 직접 영향.
- 2차: 상대방이 여럿일 때 C1, C2… 구분 (최대 3인 권장).

### 7.2 방법
1. **본인 목소리 등록** (온보딩 O-7): 문장 3개(약 15초) → 화자 임베딩 평균 `e_S` 저장 (기기 내, 원음 미저장).
2. 라이브 중 VAD 음성 구간을 0.8초 창 / 0.4초 간격으로 임베딩.
3. `cos(e, e_S) ≥ τ_S` (초기 0.65, 캘리브레이션) → **S**.
4. 나머지는 온라인 군집화 (임계값 기반) → **C1, C2, …**
5. STT 확정 세그먼트와 시간 겹침 가중 다수결로 라벨 부여. 신뢰도 < 0.6이면 `C1?`처럼 불확실 표기.

### 7.3 대체 경로
- 등록을 건너뛴 경우: 2인 대화로 가정하고 군집 2개로 나눈 뒤, 라벨을 `X`/`Y`로 보내고 **역할 추론은 Claude에 맡긴다** (시스템 프롬프트에 지시).
- 라벨 정정이 필요하면, LLM 대화가 append-only이므로 이미 보낸 줄을 고치지 않고 **정정 줄을 추가**한다: `[정정] 12:03 발화의 화자는 S`.

## 8. 발화 경계와 질문 감지

### 8.1 턴 분할
- 턴 = 같은 화자의 연속 세그먼트.
- 턴 종료: 화자 변경 또는 무음 ≥ 700ms (설정 500~1200ms).

### 8.2 질문 후보 감지 (기기 내, ≤ 50ms)
다음 중 하나면 `isQuestionCandidate = true`, 점수 `questionScore ∈ [0,1]` 산출:

| 신호 | 예 |
|---|---|
| STT 구두점 `?` | "월 단위로 내야 하나요?" |
| 한국어 의문 종결 | -까요, -나요, -ㄹ까, -죠(상승), -습니까, -어때요, -인가요, -거예요, -는지 |
| 의문사 + 종결 | 뭐, 무엇, 어떻게, 왜, 언제, 얼마, 어디, 누구, 몇 |
| 영어 | wh-로 시작, 조동사 도치, `?` |
| Context Pack 예상 질문과 유사 | 기기 내 문장 임베딩 유사도 ≥ 0.75 → `matchedPackItems`에 항목 ID 추가 |

- 오탐은 Claude가 `speak=false`로 걸러내지만, 비용·지연을 위해 기기 단에서 1차 거른다.
- Phase 2: 경량 분류기(온디바이스)로 수사 의문문("그렇죠?")과 실제 질문을 구분.

### 8.3 TurnEvent

```json
{
  "turn_id": "t-0042",
  "speaker": "C1",
  "speaker_conf": 0.82,
  "t0": 723.42,
  "t1": 727.90,
  "text": "그럼 유지보수는 어떻게 되는 거예요? 월 단위로 따로 내야 하나요?",
  "is_question_candidate": true,
  "question_score": 0.91,
  "matched_pack_items": ["Q-03"]
}
```

### 8.4 전사 세그먼트 (저장·전송 단위)

```json
{
  "seg_id": "seg_000123",
  "t0": 723.42,
  "t1": 727.90,
  "speaker": "C1",
  "speaker_conf": 0.82,
  "text": "그럼 유지보수는 어떻게 되는 거예요?",
  "lang": "ko",
  "is_final": true
}
```

LLM 입력으로는 `[12:03] C1: 그럼 유지보수는 어떻게 되는 거예요?` 형태로 렌더링한다 ([05](05-hint-engine.md) §4).

## 9. 음성 출력 — TTS

| 항목 | 명세 |
|---|---|
| 엔진 | `AVSpeechSynthesizer`. 한국어 향상(Enhanced/Premium) 음성 권장 — 온보딩에서 설치 안내 |
| 합성 방식 | `write(_:toBufferCallback:)`로 PCM 버퍼 합성 → **재생 캐시**(`hint_id → buffers`)에 저장 → 같은 AVAudioEngine의 플레이어 노드로 재생 |
| 첫 버퍼 지연 | ≤ 150ms 목표 |
| 선합성 | `hint.final` 수신 시 `detail`을 미리 합성해 "자세히 듣기"를 즉시 재생 |
| 발음 | 숫자·단위·영문 약어 정규화. SSML로 속도·쉼 제어 |
| 캐시 수명 | 세션 동안 최근 20개 힌트. 세션 종료 시 폐기 |
| 공간감 (옵션) | 힌트를 중앙/좌/우로 패닝해 실제 주변음과 구분되게 함. 기본 중앙 |

### 9.1 이어콘

| 이름 | 용도 | 길이 |
|---|---|---|
| `tick` | 제스처 인식 확인 | 40ms |
| `wait` | 생성 1.2초 초과 알림 | 80ms |
| `hint.general` | 일반 힌트 | 220ms (2음) |
| `hint.caution` | 주의·금기 힌트 | 200ms (낮은 1음) |
| `hint.number` | 숫자·사실 힌트 | 240ms (짧은 3음) |
| `fail` | 생성 실패 | 150ms |
| `offline` | 오프라인 전환 | 300ms |
| `session.start` / `session.end` | 세션 시작·종료 | 각 400ms |

이어콘은 힌트 음성 대비 -3dB.

## 10. 재생 정책

### 10.1 재생 큐
- 동시에 최대 **재생 중 1개 + 대기 1개**.
- 새 Pull 힌트는 대기 중인 Push 힌트를 대체한다.
- 다시 듣기·자세히 듣기는 현재 재생을 즉시 중단하고 대체한다.

### 10.2 바지인·보류 규칙

| 상황 | Pull 힌트 | Push 힌트 |
|---|---|---|
| 재생 시작 시점에 **사용자가 말하는 중** | 발화 쉼(≥ 400ms)까지 보류, 최대 3초 후 강제 재생 | 발화 쉼까지 보류, 6초 유효 시간 초과 시 폐기 |
| 재생 시작 시점에 **상대가 말하는 중** | 즉시 재생 | 상대 발화 종료까지 보류 (최대 4초) |
| 재생 중 **사용자가 말하기 시작** | 150ms 페이드아웃 후 중단, `interrupted`로 기록 (다시 듣기 가능) | 동일 |
| 재생 중 **상대가 말하기 시작** | 계속 재생 | 계속 재생 |

### 10.3 음량
- 기본: 시스템 음량 대비 -6dB (사용자 설정 -12 ~ 0dB).
- 다른 앱 오디오가 있으면 `.duckOthers`로 낮춘다.

## 11. AirPods 설정 권장
- **소리 모드**: 주변음 허용 또는 적응형. 소음 차단은 Pre-flight에서 경고.
- **대화 인식(Conversation Awareness)**: 켜져 있으면 사용자가 말할 때 시스템이 재생 음량을 낮춘다. 바지인 정책과 방향이 같으므로 허용하되, PoC에서 상호작용을 확인한다.
- **공간 음향/머리 추적**: 힌트 재생에는 불필요. 앱 출력은 스테레오로 고정한다.

## 12. 요구사항

| ID | 요구사항 | 우선순위 |
|---|---|---|
| FR-AUD-001 | 시스템은 프로파일 A/B/C 중 하나로 오디오 세션을 구성하고, 실제 입·출력 경로를 Pre-flight에 표시해야 한다 | P0 |
| FR-AUD-002 | 출력 경로가 AirPods가 아니면 힌트를 재생하지 않아야 한다 | P0 |
| FR-AUD-003 | 원시 오디오는 30초 메모리 링 버퍼 외에 저장·전송되지 않아야 한다 | P0 |
| FR-AUD-004 | 온디바이스 STT 확정 결과만 서버로 전송해야 한다 | P0 |
| FR-AUD-005 | Context Pack 용어집을 STT 문맥 문자열로 주입해야 한다 | P1 |
| FR-AUD-006 | 본인 목소리 등록 시 S/C 라벨을 부여하고, 미등록 시 X/Y 라벨로 대체해야 한다 | P1 (MVP는 X/Y) |
| FR-AUD-007 | 질문 후보를 50ms 이내에 기기 내에서 판정해야 한다 | P1 |
| FR-AUD-008 | 힌트 음성은 합성 후 캐시되어 다시 듣기 시 네트워크 없이 재생되어야 한다 | P0 |
| FR-AUD-009 | §10.2 바지인·보류 규칙을 따라야 한다 | P0 |
| FR-AUD-010 | 인터럽션·경로 변경 시 §3.2에 따라 일시정지·복구해야 한다 | P0 |
| FR-AUD-011 | 엎어두기 모드에서 근접 센서로 화면을 끄고 앱을 전경으로 유지해야 한다 | P1 |
