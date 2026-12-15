# 08. 데이터 모델 (Data Model)

| 항목 | 내용 |
|---|---|
| 문서 상태 | Draft v0.1 |
| 관련 문서 | [06 Context Pack 스키마](06-briefing-debrief.md) §3, [07 API·프로토콜](07-api-protocol.md), [09 개인정보·보안](09-privacy-security-ethics.md) |

---

## 1. 엔터티 관계

```mermaid
erDiagram
    USER ||--o{ DEVICE : owns
    USER ||--|| SETTINGS : has
    USER ||--o{ BRIEFING : creates
    BRIEFING ||--o{ BRIEFING_MESSAGE : contains
    BRIEFING ||--o{ ATTACHMENT : has
    BRIEFING ||--o| CONTEXT_PACK : produces
    CONTEXT_PACK ||--o{ CONTEXT_PACK_VERSION : versions
    CONTEXT_PACK_VERSION ||--o{ CUE_CARD : derives
    CONTEXT_PACK_VERSION ||--o{ LIVE_SESSION : grounds
    LIVE_SESSION ||--o{ TRANSCRIPT_SEGMENT : records
    LIVE_SESSION ||--o{ HINT_REQUEST : issues
    HINT_REQUEST ||--o| HINT : yields
    HINT ||--o{ HINT_PLAYBACK : played_as
    HINT ||--o{ FEEDBACK : rated_by
    LIVE_SESSION ||--o{ ACTION_EVENT : logs
    LIVE_SESSION ||--o{ BOOKMARK : marks
    LIVE_SESSION ||--o| DEBRIEF : summarized_by
    LIVE_SESSION ||--o{ USAGE_RECORD : bills
    USER ||--o| VOICE_PROFILE : enrolls
    USER ||--o| GESTURE_CALIBRATION : calibrates
```

## 2. 엔터티 정의

### 2.1 사용자·설정

| 엔터티 | 필드 | 저장 위치 |
|---|---|---|
| **User** | `id`, `apple_sub`(해시), `created_at`, `plan`, `locale`, `consent_policy_version`, `consent_at` | 서버 |
| **Device** | `id`, `user_id`, `app_attest_key_id`, `platform`(iOS/watchOS), `last_seen_at` | 서버 |
| **Settings** | `hint_mode`(silent/assist/active), `delivery`(voice/haptic_first/text_only), `capture_profile`(A/B/C), `voice_id`, `speech_rate`, `hint_gain_db`, `earcons_on`, `gesture`(→ GesturePrefs), `privacy`(→ PrivacyPrefs), `low_latency_mode` | 기기 (서버에 백업 선택) |
| **GesturePrefs** | `head_enabled`, `arming`(after_hint/always/only_after_hint), `arming_window_s`, `tilt_requests_when_empty`, `split_sides`, `tilt_hold_expand`, `shake_stop`, `nod_feedback`, `watch_double_tap_action`, `stem_mapping_enabled`, `tick_sound` | 기기 |
| **PrivacyPrefs** | `keep_transcripts_days`(0=저장 안 함 / 7 / 30 / 무기한), `sync_transcripts_to_server`(기본 false), `pii_redaction`(기본 true), `show_hint_on_lock_screen` | 기기 |
| **VoiceProfile** | `embedding`(Float32[192~256]), `model_version`, `created_at` — 원음 미저장 | 기기 전용 (Keychain 보호 영역) |
| **GestureCalibration** | `theta_on_armed`, `theta_on_unarmed`, `omega_min`, `p99_natural_roll`, `airpods_model`, `created_at` | 기기 전용 |

### 2.2 브리핑·Context Pack

| 엔터티 | 필드 | 저장 위치 |
|---|---|---|
| **Briefing** | `id`, `user_id`, `title`, `situation`, `status`(open/packed/archived), `created_at` | 서버 |
| **BriefingMessage** | `id`, `briefing_id`, `role`(user/assistant), `content`(블록 배열 그대로), `created_at` | 서버 (암호화) |
| **Attachment** | `id`, `briefing_id`, `provider_file_id`, `mime`, `name`, `summary`, `deleted_at` | 서버 (원본은 LLM 파일 저장소, Pack 확정 후 삭제 옵션) |
| **ContextPack** | `id`, `user_id`, `title`, `status`(draft/ready/archived), `origin`(app/mcp), `current_version` | 서버 + 기기 캐시 |
| **ContextPackVersion** | `pack_id`, `version`, `body`(JSON, [06](06-briefing-debrief.md) §3), `rendered_hash`, `token_estimate`, `created_at` | 서버 (암호화) + 기기 |
| **CueCard** | `id`, `pack_id`, `version`, `source_item_id`(Q-03 등), `headline`, `match_texts[]`, `embedding`, `audio_cache_key` | 기기 전용 |

### 2.3 라이브 세션

| 엔터티 | 필드 | 저장 위치 |
|---|---|---|
| **LiveSession** | `id`, `user_id`, `pack_id`, `pack_version`, `started_at`, `ended_at`, `mode_timeline[]`, `capture_profile`, `locale`, `provider`, `model`, `prompt_version`, `status` | 기기 + 서버(메타데이터만) |
| **TranscriptSegment** | `seg_id`, `session_id`, `seq`, `t0`, `t1`, `speaker`, `speaker_conf`, `text`, `text_raw`(정규화 전), `lang` | **기기** (보존 설정에 따름). 서버는 라이브 중 메모리/Redis에만 |
| **HintRequest** | `id`, `session_id`, `trigger`(type, source, score, matched[], at), `state_snapshot`, `transcript_through_seq`, `sent_at`, `outcome`(ok/skipped/cancelled/error), `latency`(구간별 ms) | 기기 + 서버(내용 제외 메타데이터) |
| **Hint** | `id`, `request_id`, `speak`, `headline`, `kind`, `detail`, `source_refs[]`, `confidence`, `reason`, `quality_flags[]`, `usage` | 기기. 서버는 세션 동안만 (대화 상태의 일부) |
| **HintPlayback** | `hint_id`, `variant`(headline/detail), `trigger_action`, `outcome`(played/interrupted/expired/suppressed), `started_at`, `ended_at` | 기기 |
| **Feedback** | `hint_id`, `value`(up/down), `source`, `at` | 기기 → 서버 (내용 없이 ID·값만, 품질 지표용) |
| **ActionEvent** | `id`, `session_id`, `action`, `source`, `confidence`, `resolved_action`, `at` | 기기 (집계 통계만 텔레메트리) |
| **Bookmark** | `session_id`, `at`, `source` | 기기 |
| **Debrief** | `session_id`, `body`(JSON, [06](06-briefing-debrief.md) §6.3), `created_at`, `model`, `prompt_version` | 기기 + 서버 (암호화, 사용자 삭제 가능) |
| **UsageRecord** | `session_id`, `route`(live/briefing/pack/debrief), `input_tokens`, `output_tokens`, `cache_read`, `cache_write`, `speed`, `cost_units`, `at` | 서버 |

### 2.4 서버 라이브 대화 상태 (휘발성)

```ts
interface LiveConversationState {
  sessionId: string;
  packVersion: number;
  promptVersion: string;                       // "hint-policy@0.1"
  system: SystemBlock[];                       // [S1, S2] — 세션 동안 불변
  messages: MessageParam[];                    // append-only. assistant 턴은 응답 content 블록 전체
  transcriptBuffer: TranscriptSegment[];       // 아직 user 턴에 포함되지 않은 확정 전사
  transcriptAckedSeq: number;
  lastSentTranscriptSeq: number;
  inflight?: { requestId: string; abort: AbortController; deadline: number };
  threadPreviousMessageId?: string;            // Message Threads 사용 시
}
```
- 저장: 프로세스 메모리 + Redis(재연결용, 30분 TTL, 암호화). 세션 종료 시 즉시 삭제.

## 3. 저장 위치 매트릭스

| 데이터 | 기기 | Relay 메모리/Redis | Relay DB | LLM 제공자 | 비고 |
|---|---|---|---|---|---|
| 원시 오디오 | 메모리 30초 | ✗ | ✗ | ✗ | 저장·전송 금지 |
| 헤드 모션 원시값 | 메모리 수 초 | ✗ | ✗ | ✗ | 캘리브레이션 통계만 기기 저장 |
| 본인 음성 임베딩 | ✓ | ✗ | ✗ | ✗ | |
| 전사문 | ✓ (보존 설정) | 라이브 중만 | ✗ (기본) | 요청 처리용 | 서버 동기화는 사용자 opt-in |
| 힌트 | ✓ | 라이브 중만 | ✗ | 요청 처리용 | |
| Context Pack | ✓ (캐시) | 라이브 중 | ✓ (암호화) | 요청 처리용 | |
| 브리핑 대화 | 선택 캐시 | — | ✓ (암호화) | 요청 처리용 | |
| 디브리프 | ✓ | — | ✓ (암호화) | 생성 요청용 | |
| 사용량·지연 지표 | 집계 | — | ✓ | — | 내용 없음 |

LLM 제공자 측 데이터 보존은 계약·조직 설정(보존 기간, 무보존 옵션 등)에 따른다. 무보존이 필요한 조직은 해당 조건에서 사용할 수 없는 기능(예: Message Threads)을 끈다. [09](09-privacy-security-ethics.md) §2.

## 4. 보존 기본값

| 데이터 | 기본 보존 | 사용자 선택 |
|---|---|---|
| 전사문 (기기) | 30일 | 저장 안 함 / 7일 / 30일 / 무기한 |
| 힌트·재생 기록 (기기) | 전사문과 동일 | |
| 디브리프 | 무기한 (삭제 가능) | |
| Context Pack | 무기한 (삭제 가능) | |
| 브리핑 대화 (서버) | 90일 후 Pack만 남기고 삭제 | 즉시 삭제 |
| 첨부 원본 (LLM 파일 저장소) | Pack 확정 후 7일 | 즉시 삭제 |
| 라이브 대화 상태 (서버) | 세션 종료 즉시 | — |
| 지연·사용량 지표 | 13개월 | — |

## 5. 로컬 저장 (iOS)

- **SwiftData** 모델 컨테이너, 파일 보호 `NSFileProtectionComplete` (잠금 시 접근 불가). 단, 라이브 중 잠금 상태에서 전사 기록이 필요하므로 **전사 쓰기 버퍼는 `completeUntilFirstUserAuthentication`** 영역에 두고, 세션 종료 후 잠금 해제 시점에 보호 영역으로 이관한다.
- 오디오 캐시(TTS 버퍼)는 메모리 전용. 큐 카드 음성은 앱 캐시 디렉터리(삭제 가능 데이터).
- 워치는 최근 힌트 20개 텍스트만 메모리에 보관.

## 6. 스키마 버전 관리
- 모든 JSON 바디(Context Pack, Hint, Debrief)에 `schema_version` 필드를 둔다 (현재 `1`).
- 프롬프트 버전(`hint-policy@x.y`)과 스키마 버전을 세션 메타데이터에 기록해, 평가·회귀 분석 시 어떤 버전으로 생성됐는지 추적한다.
