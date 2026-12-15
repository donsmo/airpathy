# 07. API · 프로토콜 명세 (API & Protocols)

| 항목 | 내용 |
|---|---|
| 문서 상태 | Draft v0.1 |
| 관련 문서 | [02 아키텍처](02-architecture.md), [05 힌트 엔진](05-hint-engine.md), [08 데이터 모델](08-data-model.md) |

---

## 1. 개요

| 항목 | 값 |
|---|---|
| Base URL | `https://relay.airpathy.example/v1` (예시 도메인) |
| 형식 | JSON (UTF-8). 스트리밍 응답은 SSE(`text/event-stream`) |
| 라이브 채널 | WebSocket `wss://relay.airpathy.example/v1/live`, 서브프로토콜 `airpathy.live.v1` |
| 시각 | 절대 시각은 ISO 8601. 세션 내 시각은 세션 시작 기준 초(float, `t`) |
| ID | 접두사 + 랜덤: `usr_`, `brf_`, `cp_`, `ses_`, `h_`, `seg_` |
| 버전 | 경로 버전(`/v1`). 하위 호환이 깨지면 `/v2` |
| 인증 | `Authorization: Bearer <access_token>` + `X-App-Attest: <assertion>` |

## 2. 인증

```mermaid
sequenceDiagram
    participant App as iOS 앱
    participant R as Relay
    participant Apple as Apple ID 서버
    App->>Apple: Sign in with Apple
    Apple-->>App: identityToken
    App->>R: POST /v1/auth/apple {identityToken, attestation}
    R->>Apple: 토큰 검증 (공개키)
    R-->>App: {access_token (15분), refresh_token (30일, 회전)}
    App->>R: POST /v1/auth/refresh {refresh_token}
    R-->>App: 새 토큰 쌍
```

- **App Attest**: 최초 키 증명(attestation) 후 요청마다 assertion. 탈취된 토큰을 다른 클라이언트에서 쓰는 것을 막는다.
- **라이브 세션 토큰**: `POST /v1/sessions` 응답의 `session_token`(세션 전용, 4시간)으로 WebSocket을 연다.
- **개발자 모드(BYOK)**: Relay 인증 없이 앱이 Claude API를 직접 호출 (§8).

## 3. REST 엔드포인트

| 메서드 · 경로 | 설명 | 응답 |
|---|---|---|
| `POST /auth/apple` | Apple 로그인 교환 | 토큰 쌍 |
| `POST /auth/refresh` | 토큰 갱신 | 토큰 쌍 |
| `POST /briefings` | 브리핑 생성 `{title, situation}` | `{briefing_id}` |
| `POST /briefings/{id}/messages` | 브리핑 메시지 전송 `{text, file_ids[]}` | **SSE**: `delta`, `tool_status`(웹 검색 중 등), `done` |
| `POST /files` | 첨부 업로드 (multipart) | `{file_id}` |
| `DELETE /files/{id}` | 첨부 삭제 | 204 |
| `POST /briefings/{id}/context-pack` | Pack 생성 | **SSE**: `progress`, `done {pack}` |
| `GET /context-packs` | 목록 | `[{id, title, version, status}]` |
| `GET /context-packs/{id}` | 조회 (`?version=`) | Pack |
| `PUT /context-packs/{id}` | 저장 (전체 교체, `If-Match: <version>`) | 새 `version` |
| `POST /sessions` | 라이브 세션 생성 `{pack_id, pack_version, mode, locale, settings}` | `{session_id, session_token, ws_url, expires_at}` |
| `POST /sessions/{id}/end` | 세션 종료 | 204 |
| `POST /sessions/{id}/debrief` | 디브리프 생성 `{transcript[], hints[], bookmarks[], deferred: bool}` | **SSE** `done {debrief}` 또는 `202 {job_id}` (deferred) |
| `GET /sessions/{id}/debrief` | 디브리프 조회 | Debrief |
| `GET /me/usage` | 이번 달 사용량·한도 | `{sessions, live_minutes, cost_units, limit}` |
| `GET /me/export` | 서버 보관 데이터 내보내기 | ZIP 링크 |
| `DELETE /me/data` | 서버 보관 데이터 전체 삭제 | 202 |

## 4. 라이브 WebSocket 프로토콜

### 4.1 연결
```
GET /v1/live?session_id=ses_123
Authorization: Bearer <session_token>
Sec-WebSocket-Protocol: airpathy.live.v1
```

### 4.2 메시지 봉투 (공통)

```json
{
  "type": "hint.request",
  "id": "c-000042",
  "seq": 42,
  "ts": "2026-12-16T05:12:05.231Z",
  "payload": { }
}
```

| 필드 | 설명 |
|---|---|
| `type` | 메시지 종류 |
| `id` | 송신 측 고유 ID. 응답·이벤트는 `reply_to`로 참조 |
| `seq` | 송신 측 단조 증가 번호 (방향별 독립). 재연결 재동기화에 사용 |
| `ts` | 송신 시각 |

### 4.3 클라이언트 → 서버

| type | payload | 설명 |
|---|---|---|
| `session.start` | `{pack_version, mode, delivery, locale, client_caps}` | 첫 메시지. 서버는 대화 상태 생성 + `session_start` 트리거로 예열 요청 |
| `session.resume` | `{last_server_seq, transcript_acked_seq}` | 재연결 시 |
| `transcript.append` | `{segments: [TranscriptSegment…], from_seq, to_seq}` | 확정 전사 세그먼트 묶음 (≤ 50개). 트리거 없이도 주기적으로(3초) 전송해 서버 버퍼를 최신으로 유지 |
| `hint.request` | `{trigger: {type, source, score?, matched?, at}, state: {…}, transcript_through_seq, ref_hint_id?}` | 힌트 요청. `transcript_through_seq`까지의 전사를 델타로 포함하도록 서버에 지시 |
| `hint.cancel` | `{request_id, reason}` | 마감 초과·사용자 취소 |
| `hint.played` | `{hint_id, outcome: played\|interrupted\|expired\|suppressed, at}` | 재생 결과 보고 (디브리프·평가용) |
| `feedback` | `{hint_id, value: up\|down}` | 힌트 평가 |
| `mode.set` | `{mode}` | 모드 변경 (다음 user 턴의 `<state>`에 반영) |
| `pack.note` | `{text}` | 라이브 중 Pack 추가 메모 → 대화 중간 system 메시지로 반영 |
| `ping` | `{}` | 10초마다 |

### 4.4 서버 → 클라이언트

| type | payload | 설명 |
|---|---|---|
| `session.ready` | `{session_id, cache_warm: bool, opening_cue?}` | 예열 완료 |
| `session.resumed` | `{transcript_acked_seq}` | 재연결 완료. 클라이언트는 이후 세그먼트를 재전송 |
| `transcript.ack` | `{acked_seq}` | 전사 수신 확인 |
| `hint.started` | `{request_id, hint_id}` | LLM 호출 시작 |
| `hint.headline` | `{hint_id, speak: true, headline, kind}` | **재생 가능 시점**. 클라이언트는 즉시 TTS |
| `hint.skipped` | `{hint_id, reason: model_declined\|refusal\|deadline\|quota\|guardrail}` | 말하지 않음 |
| `hint.final` | `{hint_id, hint: Hint, quality_flags[], usage: {input, output, cache_read, cache_write}}` | 최종 확정 |
| `hint.error` | `{request_id, code, retryable}` | 오류 |
| `usage.update` | `{session_cost_units, remaining}` | 한도 접근 시 |
| `pong` | `{}` | |

### 4.5 대표 교환 예

```jsonc
// C → S
{"type":"transcript.append","id":"c-41","seq":41,"ts":"…","payload":{
  "from_seq":118,"to_seq":119,
  "segments":[
    {"seg_id":"seg_118","t0":720.1,"t1":723.0,"speaker":"S","speaker_conf":0.9,"text":"네, 반응형으로 새로 만드는 걸로 생각하고 있습니다.","lang":"ko","is_final":true},
    {"seg_id":"seg_119","t0":723.4,"t1":727.9,"speaker":"C1","speaker_conf":0.82,"text":"그럼 유지보수는 어떻게 되는 거예요? 월 단위로 따로 내야 하나요?","lang":"ko","is_final":true}
  ]}}

// C → S
{"type":"hint.request","id":"c-42","seq":42,"ts":"…","payload":{
  "trigger":{"type":"push_question","source":"question_detector","score":0.91,"matched":["Q-03"],"at":725.0},
  "state":{"mode":"assist","self_speaking":false,"last_hint_at":655.2,"pushes_last_10m":1},
  "transcript_through_seq":119}}

// S → C
{"type":"hint.started","id":"s-77","seq":77,"reply_to":"c-42","payload":{"request_id":"c-42","hint_id":"h_0007"}}
{"type":"hint.headline","id":"s-78","seq":78,"payload":{"hint_id":"h_0007","speak":true,"headline":"월 15%, 장애 2영업일 내","kind":"number"}}
{"type":"hint.final","id":"s-79","seq":79,"payload":{"hint_id":"h_0007","hint":{
  "speak":true,"headline":"월 15%, 장애 2영업일 내","kind":"number",
  "detail":"유지보수는 개발비의 월 15%이고 장애 시 2영업일 안에 대응합니다. 연 계약이면 조정 여지가 있다고 덧붙이세요.",
  "source_refs":["N-01","Q-03"],"confidence":"high","reason":"Q-03과 같은 질문"},
  "quality_flags":[],"usage":{"input":612,"output":284,"cache_read":10840,"cache_write":612}}}
```

### 4.6 순서 보장 · 재연결
- 서버의 라이브 대화 상태(메시지 배열, 전사 버퍼, 커서)는 메모리 + Redis(30분 TTL)에 둔다. 전사 원문은 Redis에도 암호화해 저장하고 세션 종료 시 삭제한다.
- 연결이 끊기면 클라이언트는 지수 백오프(0.5s, 1s, 2s, 최대 5s)로 재연결 후 `session.resume`을 보낸다.
- 서버는 `transcript_acked_seq`를 알려 주고, 클라이언트는 그 이후 세그먼트를 재전송한다. 중복 `seg_id`는 서버가 무시한다.
- 재연결 중 발생한 `hint.request`는 클라이언트가 보류하다가 마감 안이면 재전송, 아니면 폐기한다.
- 같은 세션에서 동시에 진행되는 LLM 요청은 **최대 1개**. 진행 중 새 Pull이 오면 진행 중 Push 요청을 취소하고 Pull을 처리한다(대화 이력 일관성: 취소된 요청은 대화에 추가하지 않는다).

### 4.7 한도
| 항목 | 값 |
|---|---|
| 메시지 최대 크기 | 64KB |
| `transcript.append` 세그먼트 수 | ≤ 50 |
| 세션당 힌트 요청 | 분당 ≤ 12, 시간당 ≤ 240 |
| 하트비트 | `ping` 10초, 25초 무응답 시 끊김 처리 |

## 5. 오류 코드

| 코드 | HTTP/WS | 재시도 | 의미 |
|---|---|---|---|
| `AUTH_EXPIRED` | 401 | 토큰 갱신 후 | 액세스 토큰 만료 |
| `ATTEST_FAILED` | 403 | 아니오 | App Attest 검증 실패 |
| `QUOTA_EXCEEDED` | 402 | 아니오 | 월 한도 초과 |
| `RATE_LIMITED` | 429 | `retry_after` 후 | 요청 빈도 초과 |
| `SESSION_NOT_FOUND` | 404 | 아니오 | 세션 만료/없음 → 새 세션 |
| `PACK_NOT_READY` | 409 | 아니오 | Pack이 초안 상태(검토 전) |
| `VERSION_CONFLICT` | 412 | 재조회 후 | Pack 동시 편집 |
| `CURSOR_GAP` | WS | 재전송 | 전사 `seq` 누락 |
| `DEADLINE_EXCEEDED` | WS | 아니오 | 힌트 마감 초과 |
| `PROVIDER_UNAVAILABLE` | 503 | 마감 안 1회 | LLM 과부하·장애 |
| `PROVIDER_REFUSAL` | WS | 아니오 | 폴백 후에도 거절 |
| `INVALID_MESSAGE` | 400 | 아니오 | 스키마 위반 |

## 6. iPhone ↔ Apple Watch (WatchConnectivity)

`WCSession.sendMessage(_:replyHandler:)` 사용. 딕셔너리 키 `t`(type), `p`(payload).

| 방향 | `t` | `p` | 설명 |
|---|---|---|---|
| W → P | `action` | `{a: "requestHint"\|"replayLast"\|"expand"\|"stop"\|"markMoment"\|"pause"\|"resume", src: "doubleTap"\|"button"\|"longPress", hint?: "h_…", at}` | 액션 |
| W → P | `feedback` | `{hint, v: "up"\|"down"}` | 평가 |
| P → W | `state` | `{live: bool, mode, status: "listening"\|"generating"\|"speaking"\|"paused"\|"offline"}` | 상태 동기화 |
| P → W | `hint` | `{id, headline, kind, detail?}` | 힌트 텍스트 |
| P → W | `haptic` | `{k: "click"\|"notification"\|"directionUp"\|"failure"\|"retry"\|"start"\|"stop"}` | 햅틱 명령 |

- 도달 불가(`isReachable == false`) 시 메시지를 큐잉하지 않는다(실시간성 없는 메시지는 의미 없음). 상태만 `updateApplicationContext`로 최신화.

## 7. App Intents

| Intent | 파라미터 | 노출 | 동작 |
|---|---|---|---|
| `RequestHintIntent` | — | 액션 버튼, 단축어(뒷면 탭), 제어 센터, Siri 단축어 목록 | `REQUEST_HINT` |
| `ReplayHintIntent` | — | Live Activity, 단축어 | `REPLAY_LAST` |
| `ExpandHintIntent` | — | Live Activity | `EXPAND` |
| `ToggleListeningIntent` | `on: Bool?` | Live Activity, 제어 센터 토글 | `PAUSE/RESUME_LISTENING` |
| `MarkMomentIntent` | — | 단축어(뒷면 탭 3회) | `MARK_MOMENT` |
| `StartLiveSessionIntent` | `pack: ContextPackEntity` | 단축어 | Pre-flight 화면 열기 (`openAppWhenRun = true`) |

- 라이브 관련 Intent는 `openAppWhenRun = false`, 라이브 세션이 없으면 오류 대화 대신 짧은 햅틱/알림으로 응답.
- Live Activity 버튼은 `LiveActivityIntent`를 채택해 앱 프로세스에서 실행.

## 8. 개발자 모드 (BYOK Direct)

| 항목 | 명세 |
|---|---|
| 목적 | 개인 사용·개발·서버 없는 테스트 |
| 키 보관 | 사용자 Claude API 키를 Keychain(`kSecAttrAccessibleWhenUnlockedThisDeviceOnly`)에 저장 |
| 호출 | iOS 앱이 `POST https://api.anthropic.com/v1/messages`를 직접 HTTPS 스트리밍 호출 (공식 Swift SDK가 없으므로 HTTP 직접 구현). 헤더 `x-api-key`, `anthropic-version`, `anthropic-beta` |
| 동일성 | PromptAssembler·StreamParser·Guardrail 규칙을 Swift로 동일하게 구현. 공용 테스트 벡터(입력 → 기대 요청 JSON)로 Relay 구현과 일치 검증 |
| 제한 | MCP 연동·서버 디브리프 보관·사용량 대시보드 없음. 브리핑·디브리프도 기기에서 직접 호출 |
| 경고 | 설정 화면에 "키가 이 기기에 저장되며 사용 요금은 본인 계정에 청구됩니다" 표시 |
