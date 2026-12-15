# 06. 브리핑 · Context Pack · 디브리프 · Claude 연동

| 항목 | 내용 |
|---|---|
| 문서 상태 | Draft v0.1 |
| 관련 문서 | [01 UX](01-user-experience.md) §3, §6, [05 힌트 엔진](05-hint-engine.md), [07 API·프로토콜](07-api-protocol.md), [08 데이터 모델](08-data-model.md) |

---

## 1. 브리핑의 목적

라이브 힌트의 품질은 **사전 맥락의 품질**에 좌우된다. 브리핑은 사용자가 Claude와 대화하며 다음을 명확히 하는 단계다.

- 이 대화에서 **무엇을 얻어야 하는가** (목표·성공 기준)
- **정확히 말해야 하는 것** (숫자·사실·조건)
- **예상되는 질문과 반론**, 그리고 그에 대한 한 줄 답
- **절대 하면 안 되는 말** (금기·약속 금지 사항)
- 상대방은 누구인가 (역할·관심사·말투)

## 2. 브리핑 대화 설계

### 2.1 흐름

```mermaid
flowchart TD
    A[상황 한 줄 입력] --> B[Claude: 목표·상대·맥락 질문]
    B --> C{충분한가?<br/>체크리스트 §2.2}
    C -- 아니오 --> D[1~2개씩 추가 질문<br/>+ 사용자 답변/첨부]
    D --> C
    C -- 예 --> E[Claude: 요약 + Pack 생성 제안]
    E --> F[Context Pack 생성<br/>구조화 출력]
    F --> G[사용자 검토·편집]
    G --> H[(Pack 버전 저장)]
    G -. 선택 .-> I[리허설 모드<br/>Claude가 상대 역할]
```

### 2.2 충분성 체크리스트 (Claude가 내부적으로 추적)

| 항목 | 최소 기준 |
|---|---|
| 목표 | 1개 이상, 우선순위 있음 |
| 상대방 | 역할 또는 관계 1개 이상 |
| 핵심 숫자·조건 | 대화 성격상 필요한 경우 1개 이상 |
| 예상 질문 | 3개 이상 (각 한 줄 답 포함) |
| 금기 사항 | 0개 이상 (Claude가 한 번은 질문해야 함) |
| 대화 언어·시간 | 확인됨 |

### 2.3 브리핑 시스템 프롬프트 요지
- 역할: "대면 대화를 앞둔 사용자의 준비 코치". 한 번에 1~2개 질문만.
- 사용자가 말한 숫자·사실을 그대로 기록하고, 모호하면 확인 질문을 한다 ("15%는 개발비 기준인가요, 월 매출 기준인가요?").
- 사용자의 이익을 위하되, 상대를 속이는 전략은 제안하지 않는다.
- 충분성 체크리스트를 만족하면 요약과 함께 Pack 생성을 제안한다.

### 2.4 입력 수단과 자료
| 수단 | 명세 |
|---|---|
| 텍스트 / 음성 받아쓰기 | 기본. 음성은 iOS 받아쓰기(기기 내) 사용 |
| 첨부 파일 | PDF·이미지·텍스트. Relay가 Files API로 업로드 후 `document`/`image` 블록으로 참조. 파일 ID는 브리핑 단위로 관리, Pack 확정 후 삭제 옵션 |
| 웹 검색 (선택) | 사용자가 켜면 서버 웹 검색 도구(`web_search_20260318`)로 상대 회사 공개 정보 등 조사. 출처 URL은 Pack 항목의 `source`로 기록 |
| Claude 앱에서 브리핑 | MCP 연동(§7)으로 Claude 앱에서 정리한 내용을 Pack으로 전송 |

### 2.5 리허설 모드 (Phase 2)
- Claude가 Pack의 상대방 역할을 맡아 예상 질문을 던지고, 사용자는 실제처럼 AirPods를 끼고 답한다.
- 라이브와 같은 파이프라인(전사·힌트·제스처)을 그대로 사용 → **제스처 연습과 힌트 품질 사전 점검**을 겸한다.
- 리허설 결과로 Pack 보완 제안("이 질문에 답이 약했습니다 → 예상 질문 추가").

## 3. Context Pack 스키마

Context Pack은 라이브 힌트의 1차 근거이며, 모든 항목은 **안정적인 ID**를 가진다(힌트의 `source_refs`가 참조).

```json
{
  "schema_version": 1,
  "id": "cp_8f2",
  "version": 3,
  "language": "ko",
  "title": "쇼핑몰 리뉴얼 첫 미팅",
  "meeting": { "starts_at": "2026-12-16T14:00:00+09:00", "duration_min": 60, "place": "고객사 회의실", "format": "in_person" },
  "opening_cue": "목표: 범위 확정. 단가는 첫 미팅에서 확답하지 않기.",
  "counterparts": [
    { "id": "P-1", "name": "김 팀장", "role": "마케팅팀장 · 의사결정자", "notes": "속도 중시, 기술 용어 싫어함" }
  ],
  "goals": [
    { "id": "G-1", "text": "리뉴얼 범위(필수/선택 기능) 확정", "priority": 1 },
    { "id": "G-2", "text": "다음 미팅 일정 확보", "priority": 2 }
  ],
  "facts": [
    { "id": "F-01", "text": "현재 쇼핑몰은 2019년 구축, 모바일 비중 78%", "source": "user" }
  ],
  "numbers": [
    { "id": "N-01", "label": "월 유지보수", "value": "개발비의 15%", "condition": "장애 대응 2영업일", "negotiable_to": "12%", "source": "user" }
  ],
  "anticipated_questions": [
    {
      "id": "Q-03",
      "question": "유지보수 비용은 어떻게 되나요?",
      "paraphrases": ["유지보수 따로 내야 해요?", "운영 비용은요?", "월 관리비가 있나요?"],
      "answer_headline": "월 15%, 장애 2영업일 내",
      "answer_detail": "유지보수는 개발비의 월 15%이며 장애 시 2영업일 안에 대응합니다. 연 계약 시 조정 여지가 있습니다.",
      "refs": ["N-01"]
    }
  ],
  "objections": [
    {
      "id": "O-01",
      "objection": "경쟁사는 10%라던데요",
      "response_headline": "가격보다 SLA 차이 강조",
      "response_detail": "경쟁사 조건의 장애 대응 시간을 확인해 보시라고 제안하고, 2영업일 SLA를 강조합니다.",
      "refs": ["N-01"]
    }
  ],
  "must_say": [
    { "id": "M-01", "text": "결제 모듈 교체는 별도 견적" }
  ],
  "red_lines": [
    { "id": "R-01", "text": "오픈 일정 확답 금지 (디자인 확정 전)", "severity": "high" }
  ],
  "glossary": [
    { "term": "PG", "reading": "피지", "note": "결제대행사" }
  ],
  "success_criteria": ["필수 기능 목록 합의", "다음 미팅 날짜"],
  "hint_style": { "language": "ko", "max_headline_chars": 25 }
}
```

### 3.1 규칙
- ID 접두사: `P` 상대방, `G` 목표, `F` 사실, `N` 숫자, `Q` 예상 질문, `O` 반론, `M` 꼭 말할 것, `R` 금기. ID는 편집해도 유지되며 삭제된 ID는 재사용하지 않는다.
- **크기 예산**: 렌더링 기준 6k 토큰 이하 권장, 12k 초과 시 경고(첫 요청 지연·주의 분산). 첨부 원문은 Pack에 넣지 않고 요약만 넣는다.
- **렌더링**: 라이브 프롬프트에는 고정 순서·고정 키 순서의 XML 유사 텍스트로 렌더링한다(캐시 안정성, [05](05-hint-engine.md) §7).
- **버전**: 사용자가 저장할 때마다 `version` 증가. 라이브 세션은 시작 시점 버전에 고정. 라이브 중 추가 메모는 Pack을 바꾸지 않고 대화 중간 system 메시지로 전달 후, 세션 종료 시 Pack 반영 여부를 묻는다.
- `glossary`는 STT 문맥 문자열과 TTS 발음 사전에 함께 쓰인다.

## 4. Context Pack 생성

| 항목 | 명세 |
|---|---|
| 입력 | 브리핑 대화 전체 + 첨부 요약 |
| 호출 | `claude-opus-5-5`, effort `high`, 스트리밍, 구조화 출력(§3 스키마) |
| 후처리 | ID 부여·검증, 숫자 항목과 예상 질문 `refs` 연결 검사, 크기 측정 |
| 결과 | Pack 편집 화면(SC-03)으로 이동. 모든 항목 수정 가능, "음성 미리 듣기"로 `answer_headline` TTS 확인 |

## 5. 큐 카드 (오프라인 대비)

Pack 저장 시 기기에서 자동 생성한다.

| 큐 원천 | 큐 내용 | 매칭 키 |
|---|---|---|
| `opening_cue` | 그대로 | 오프라인 Pull 기본값 |
| `anticipated_questions[]` | `answer_headline` | `question` + `paraphrases` 임베딩 |
| `objections[]` | `response_headline` | `objection` 임베딩 |
| `red_lines[]` | "주의: " + `text` | 키워드 |

- 각 큐의 음성은 라이브 시작 전(Pre-flight)에 미리 합성해 캐시한다.
- 오프라인 매칭 로직은 [05](05-hint-engine.md) §11.

## 6. 디브리프

### 6.1 입력
- 전사문 전체(기기 → Relay, 디브리프 생성 후 서버에서 즉시 폐기)
- 힌트 기록(트리거, 재생 여부, 중단 여부, 평가)
- ★ 북마크 시각
- Context Pack (세션 버전)

### 6.2 호출
- `claude-opus-5-5`, effort `high`, 스트리밍, 구조화 출력(§6.3).
- 사용자가 "나중에 받기"를 선택하면 Message Batches로 제출(비용 절감, 결과는 비동기). 기본은 즉시 생성.

### 6.3 출력 스키마 (요약)

```json
{
  "summary": ["…", "…", "…"],
  "decisions": [{ "text": "필수 기능 5개 합의", "at": "23:10" }],
  "commitments": {
    "mine":   [{ "text": "견적서 금요일까지 송부", "due": "2026-12-19", "at": "48:02" }],
    "theirs": [{ "text": "기존 디자인 자산 공유", "due": null, "at": "51:30" }]
  },
  "open_questions": [{ "text": "PG사 변경 여부", "at": "31:12" }],
  "missed_must_say": ["M-01"],
  "red_line_incidents": [{ "id": "R-01", "at": "40:05", "what": "오픈 일정을 3월이라고 언급" }],
  "hint_review": [{ "hint_id": "h_0007", "used": "yes", "evidence_at": "12:08", "comment": "숫자를 그대로 사용" }],
  "bookmarks": [{ "at": "35:40", "context": "경쟁사 비교 언급 직후" }],
  "follow_up_email": { "subject": "…", "body": "…" },
  "next_prep_suggestions": ["예상 질문에 '데이터 이전 비용' 추가"]
}
```

### 6.4 후속 동작
- 약속 → 미리 알림으로 내보내기 (EventKit, 사용자 확인 후).
- 후속 이메일 → 공유 시트.
- `next_prep_suggestions` → 같은 상대와의 다음 Pack 초안에 반영 제안.

## 7. Claude 앱 연동 (MCP)

"Claude 등에 연결 가능"을 위한 확장 지점. Relay가 **원격 MCP 서버**를 제공해, Claude 앱(claude.ai · Claude Desktop · Claude Code 등 MCP 클라이언트)에서 Airpathy를 도구로 쓸 수 있게 한다. (Phase 2)

### 7.1 시나리오
- **Claude 앱에서 브리핑**: 사용자가 Claude 앱에서 미팅 준비를 상의한 뒤 "Airpathy로 보내줘" → Claude가 `create_context_pack` 호출 → iPhone에 "새 Context Pack 도착" 알림.
- **사후 분석**: Claude 앱에서 "어제 미팅 디브리프 가져와서 제안서 초안 써줘" → `get_debrief` 호출.

### 7.2 도구 목록

| 도구 | 입력 | 출력 | 권한 범위 |
|---|---|---|---|
| `create_context_pack` | `title`, Pack 필드(부분 허용) | `pack_id`, 편집 링크 | `packs:write` |
| `update_context_pack` | `pack_id`, 변경 사항 | 새 `version` | `packs:write` |
| `list_context_packs` | 기간·검색어 | 목록 | `packs:read` |
| `get_context_pack` | `pack_id` | Pack | `packs:read` |
| `list_sessions` | 기간 | 세션 메타데이터 | `sessions:read` |
| `get_debrief` | `session_id` | 디브리프 | `sessions:read` |
| `get_session_transcript` | `session_id` | 전사문 | `transcripts:read` (별도 동의, 사용자가 전사문 동기화를 켠 경우만) |

### 7.3 규칙
- 전송: Streamable HTTP, 인증: OAuth 2.1 (Airpathy 계정). 범위(scope)는 최소 권한으로 개별 동의.
- MCP로 생성된 Pack은 iPhone에서 **사용자 검토 전까지 라이브에 사용할 수 없다**(초안 상태).
- 도구 응답에 포함된 전사문·Pack 내용은 호출 측 모델에게 데이터일 뿐이며, Airpathy는 도구 설명에 그 점을 명시한다.

## 8. 요구사항

| ID | 요구사항 | 우선순위 |
|---|---|---|
| FR-BRF-001 | 브리핑 채팅은 스트리밍으로 응답해야 한다 | P0 |
| FR-BRF-002 | 브리핑에서 PDF·이미지 첨부를 지원해야 한다 | P1 |
| FR-BRF-003 | Context Pack은 §3 스키마를 따르고 항목 ID가 편집 후에도 유지되어야 한다 | P0 |
| FR-BRF-004 | 사용자는 Pack의 모든 항목을 편집·삭제·추가할 수 있어야 한다 | P0 |
| FR-BRF-005 | 웹 검색은 사용자가 명시적으로 켠 경우에만 사용하고 출처를 기록해야 한다 | P1 |
| FR-BRF-006 | Pack 저장 시 큐 카드를 생성하고 라이브 전 음성을 미리 합성해야 한다 | P1 |
| FR-BRF-007 | 리허설 모드 | P2 |
| FR-DBF-001 | 라이브 종료 후 §6.3 구조의 디브리프를 생성해야 한다 | P0 (요약·약속·질문), P1 (나머지) |
| FR-DBF-002 | 디브리프 생성에 쓴 전사문은 서버에서 생성 직후 폐기해야 한다 | P0 |
| FR-DBF-003 | 약속 항목을 미리 알림으로 내보낼 수 있어야 한다 | P2 |
| FR-MCP-001 | Relay는 §7.2 도구를 제공하는 원격 MCP 서버를 노출해야 한다 | P2 |
| FR-MCP-002 | MCP로 생성된 Pack은 사용자 검토 전 라이브에 사용할 수 없어야 한다 | P2 |
