# AI 에이전트 설계

> ⚠️ 현재는 LangChain LCEL 기반 순차 워크플로우입니다. 곧 **LangGraph**로 전환하며, 그 시점에 본 문서도 본격적으로 업데이트될 예정입니다.

---

## 1. 개요

`on-seoul-agent`는 사용자의 자연어 질문을 받아, 의도를 분류하고 적절한 검색 도구를 호출한 뒤, 자연어 답변과 시설 카드를 생성하는 **멀티 에이전트** 서비스입니다.

- **언어/프레임워크**: Python 3.13+ / FastAPI / LangChain (LCEL)
- **저장소**: PostgreSQL + pgvector (`on_data` 정형 / `on_ai` 벡터)
- **응답 방식**: SSE 스트리밍 (`POST /chat/stream`)

---

## 2. 전체 흐름

```
사용자 메시지
  └─ Router Agent  (의도 분류)
       ├─ SQL_SEARCH    → SQL Agent     → sql_search       → on_data DB
       ├─ VECTOR_SEARCH → Vector Agent  → vector_search    → on_ai DB
       ├─ MAP           → map_search (lat/lng)             → on_data DB
       └─ FALLBACK      → (검색 생략)
            └─ Answer Agent  (자연어 답변 + 시설 카드 + 대화 제목)
                 └─ chat_agent_traces 적재 (best-effort)
```

각 에이전트는 공유 상태인 **`AgentState`** (TypedDict) 를 입력받아 필드를 채운 새 상태를 반환합니다. 상태 변이는 하지 않고 `{**state, key: value}` 스프레드 패턴을 사용합니다.

---

## 3. 에이전트별 역할

| 에이전트 | 책임 | 핵심 동작 |
|---|---|---|
| **Router Agent** | 의도 분류 | LCEL `prompt \| llm.with_structured_output` 으로 `IntentType` 4종(SQL_SEARCH / VECTOR_SEARCH / MAP / FALLBACK) 중 하나 반환 |
| **SQL Agent** | 정형 데이터 조회 | LLM이 SQL을 직접 생성하지 않음. 메시지에서 필터 파라미터(`max_class_name`, `area_name`, `service_status`, `keyword`)만 구조화 출력으로 추출 → 고정 SQL 템플릿에 바인드 (Injection-free) |
| **Vector Agent** | 의미 기반 검색 | 질의를 벡터 검색용 문장으로 LLM 정제 → Gemini 임베딩 → `service_embeddings` 코사인 유사도 상위 K개 |
| **Answer Agent** | 답변 생성 | `sql_results` / `vector_results` / `map_results` 를 합쳐 자연어 답변 + 시설 카드 생성. `service_url` 미존재 시 `https://yeyak.seoul.go.kr` fallback. `title_needed=True` 면 대화 제목(10자 이내) 별도 생성 |

### IntentType 분류 기준

| IntentType | 분류 기준 | 예시 |
|---|---|---|
| `SQL_SEARCH` | 카테고리·자치구·접수 상태·날짜 등 정형 조건 | "지금 접수 중인 수영장" |
| `VECTOR_SEARCH` | 키워드·의미 기반 유사 시설 탐색 | "아이랑 체험할 수 있는 곳" |
| `MAP` | 지도·위치·반경 탐색 | "내 주변 500m 이내 체육관" |
| `FALLBACK` | 인사·기능 문의 등 그 외 | "어떤 서비스를 제공하나요?" |

---

## 4. 공유 상태 — AgentState

| 필드 | 작성 주체 | 설명 |
|---|---|---|
| `room_id`, `message_id`, `message`, `title_needed` | 호출자 | 입력 |
| `intent` | Router | 분류된 의도 |
| `refined_query` | Vector | 벡터 검색용 정제 질의 |
| `sql_results` | SQL | SQL 조회 결과 |
| `vector_results` | Vector | 유사도 검색 결과 |
| `map_results` | workflow | 반경 검색 GeoJSON |
| `answer`, `title` | Answer | 최종 답변 / 대화 제목 |
| `trace` | Workflow | `intent`, `node_path`, `elapsed_ms` |
| `error` | Workflow | 오류 메시지 |

---

## 5. DB 세션 라우팅

| 에이전트 / 작업 | 세션 | DB | 대상 테이블 |
|---|---|---|---|
| SQL Agent | `data_session` | `on_data` | `public_service_reservations` |
| Vector Agent | `ai_session` | `on_ai` | `service_embeddings` |
| Map Search | `data_session` | `on_data` | `public_service_reservations` (earthdistance) |
| Trace 적재 | `ai_session` | `on_ai` | `chat_agent_traces` |

---

## 6. 워크플로우 실행

`AgentWorkflow.run(state, *, data_session, ai_session)` 한 번 호출로 Router → Branch → Answer → Trace 적재가 끝납니다. 각 에이전트는 생성자 주입으로 교체 가능하여 단위 테스트에서 Mock으로 대체합니다.

**오류 처리**: 에이전트 실행 중 예외 발생 시 `answer` 에 fallback 안내 메시지를 설정하고 `error` 필드에 원인을 기록합니다. trace 적재는 `finally`에서 best-effort로 실행되어, 저장 실패가 워크플로우 결과에 영향을 주지 않습니다.

---

## 7. LangGraph 전환 계획

| 항목 | 현재 (LCEL) | 전환 후 (LangGraph) |
|---|---|---|
| 진입 파일 | `agents/workflow.py` | `agents/graph.py` |
| 분기 | `_dispatch()` if/elif | `StateGraph` 조건부 엣지 |
| 에이전트 재사용 | — | 각 Agent 메서드를 노드로 그대로 등록 |
| 상태 규약 | `AgentState` TypedDict | 동일 유지 |

`AgentState` 기반 입출력 규약을 유지하므로 **각 Agent 클래스는 수정 없이 재사용**됩니다. 본 Wiki는 전환 시점에 그래프 다이어그램과 노드별 상세 설명으로 재작성됩니다.