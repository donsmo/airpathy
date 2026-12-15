# Airpathy — 귀로 받는 텔레파시

> AirPods Pro를 낀 채 대면 대화를 하는 동안, 사전에 Claude와 정리한 맥락을 바탕으로
> **Claude가 대화를 듣고 귀에 짧은 힌트를 속삭여 주는** iOS · watchOS 앱.
> 고개를 갸우뚱하면 방금 힌트를 다시 들려준다.

**현재 상태: 명세(Specification) 단계 — 이 저장소에는 설계 문서만 있으며 코드는 없습니다.**

---

## 한눈에 보기

```
① 브리핑          ② 라이브                                   ③ 디브리프
Claude와 미리  →  대화를 기기에서 받아쓰기 → 요청·질문 감지 →   요약 · 약속 ·
문제를 논의       Claude가 1줄 힌트 → AirPods로 재생            놓친 질문 · 후속 메일
(Context Pack)
```

| 하고 싶은 것 | 방법 |
|---|---|
| 힌트 요청 | Apple Watch **더블 탭** · iPhone **액션 버튼** · 앱/Live Activity 버튼 |
| 방금 힌트 다시 듣기 | **고개 기울이기 (갸우뚱)** — 네트워크 없이 즉시 |
| 자세히 듣기 | 고개를 기울인 채 1초 유지 · 워치 길게 누름 |
| 재생 중단 | 고개 젓기 (재생 중에만) · 워치 [중단] |

## 문서 목차

### 명세 (`docs/spec/`)

| # | 문서 | 내용 |
|---|---|---|
| 00 | [제품 개요](docs/spec/00-overview.md) | 비전, 문제, 원칙, 페르소나, 사용 시나리오, 범위, 성공 지표, 용어집 |
| 01 | [사용자 경험](docs/spec/01-user-experience.md) | 세션 라이프사이클, 온보딩, 브리핑, Pre-flight, 라이브 UX, 힌트 음성 규칙, 화면 목록, 시나리오 워크스루, 예외 UX |
| 02 | [시스템 아키텍처](docs/spec/02-architecture.md) | 구성도, iOS/watchOS/Relay 모듈, 데이터 흐름 시퀀스, 동시성, 연결 모드, 기술 스택 |
| 03 | [오디오 파이프라인](docs/spec/03-audio-pipeline.md) | 캡처 프로파일, 오디오 세션, VAD, 온디바이스 STT, 화자 분리, 질문 감지, TTS·이어콘, 바지인 |
| 04 | [제스처 입력](docs/spec/04-gesture-input.md) | 액션 카탈로그, 기본 매핑, InputHub, **AirPods 헤드 제스처 인식 알고리즘**, 스템, Apple Watch, iPhone |
| 05 | [힌트 엔진 · Claude 연동](docs/spec/05-hint-engine.md) | 트리거 정책, 힌트 스키마, append-only 대화 구성, 시스템 프롬프트, Claude API 호출 사양, 캐싱, 지연 예산, 비용, 오프라인 |
| 06 | [브리핑 · Context Pack · 디브리프](docs/spec/06-briefing-debrief.md) | 브리핑 대화 설계, Context Pack 스키마, 큐 카드, 디브리프, **Claude 앱 연동(MCP)** |
| 07 | [API · 프로토콜](docs/spec/07-api-protocol.md) | 인증, REST, 라이브 WebSocket 프로토콜, 오류 코드, Watch 메시지, App Intents, BYOK 모드 |
| 08 | [데이터 모델](docs/spec/08-data-model.md) | 엔터티, 저장 위치 매트릭스, 보존 기본값 |
| 09 | [개인정보 · 보안 · 윤리](docs/spec/09-privacy-security-ethics.md) | 데이터 분류, 동의·고지, 이용 정책, 위협 모델, 프롬프트 인젝션 방어, 심사 고려 |
| 10 | [NFR · 품질 · 테스트](docs/spec/10-quality-nfr-testing.md) | 지연·정확도·자원 목표, 텔레메트리, 테스트 전략, 힌트 품질 평가, MVP 수용 기준 |
| 11 | [로드맵 · 리스크](docs/spec/11-roadmap-risks.md) | 단계 계획, PoC 검증 항목, 리스크 등록부, 미결 사항 |

### 설계 결정 기록 (`docs/adr/`)

| ADR | 결정 |
|---|---|
| [0001](docs/adr/0001-on-device-stt-text-only-upload.md) | 온디바이스 STT, 서버로는 텍스트만 전송 |
| [0002](docs/adr/0002-relay-server-for-llm-access.md) | LLM 접근은 Relay 서버 경유 (+ 개발자용 BYOK 직접 모드) |
| [0003](docs/adr/0003-pull-first-hint-policy.md) | Pull(사용자 요청) 우선 힌트 정책 |
| [0004](docs/adr/0004-head-tilt-as-replay-gesture.md) | 고개 기울임 = 다시 듣기, 끄덕임·젓기는 기본 매핑에서 제외 |
| [0005](docs/adr/0005-iphone-mic-capture-airpods-output.md) | 기본 캡처: iPhone 마이크 입력 + AirPods 출력 |

## 역할별 읽는 순서

| 역할 | 순서 |
|---|---|
| 제품·디자인 | 00 → 01 → 04 §1~3 → 06 → 09 §3~4 → 11 |
| iOS / watchOS | 02 → 03 → 04 → 07 §4, §6~8 → 08 → 10 |
| 서버·AI | 02 → 05 → 06 → 07 → 08 §2.4 → 09 §5 → 10 §5 |
| 법무·보안 | 09 → 08 §3~4 → ADR-0001 |

## 문서 규칙

| 접두사 | 의미 | 정의 문서 |
|---|---|---|
| `FR-AUD-` | 오디오 기능 요구사항 | 03 |
| `FR-GES-` | 제스처 기능 요구사항 | 04 |
| `FR-HNT-` | 힌트 엔진 기능 요구사항 | 05 |
| `FR-BRF-` / `FR-DBF-` / `FR-MCP-` | 브리핑 / 디브리프 / MCP | 06 |
| `NFR-` | 비기능 요구사항 | 10 |
| `SEC-` | 보안 요구사항 | 09 |
| `PoC-` | 기술 검증 항목 | 11 |
| `R-` / `OQ-` | 리스크 / 미결 사항 | 11 |

우선순위: **P0** = MVP 필수, **P1** = MVP 목표(일정 압박 시 Phase 2로 이동 가능), **P2** = Phase 2 이후.

## 기술 요약

- **iOS 26+ / watchOS 26+**, Swift 6 · SwiftUI · AVFoundation · Speech(SpeechAnalyzer) · CoreMotion(`CMHeadphoneMotionManager`) · WatchConnectivity · AppIntents · ActivityKit · Foundation Models
- **Relay**: TypeScript · Node.js · 공식 Anthropic TypeScript SDK · WebSocket · PostgreSQL · Redis
- **LLM**: Claude (기본 `claude-opus-5-5`, 라이브 힌트는 effort `low` + 스트리밍 + 구조화 출력 + 프롬프트 캐싱), `HintProvider` 인터페이스로 다른 프로바이더 확장 가능
- **연동**: Relay가 원격 MCP 서버를 제공해 Claude 앱에서 Context Pack 생성·디브리프 조회 가능

## 다음 단계

Phase 0 PoC — [11 로드맵](docs/spec/11-roadmap-risks.md) §2의 P0 항목(오디오 경로, 헤드 모션 백그라운드 수신, 한국어 온디바이스 STT, 워치 전달 지연, Claude 힌트 지연, 배터리)부터 검증한다.
