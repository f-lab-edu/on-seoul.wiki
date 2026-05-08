# AI 에이전트 설계

> ⚠️ 현재는 LangChain LCEL 기반 순차 워크플로우이다. 곧 **LangGraph**로 전환하며, 그 시점에 본 문서도 본격적으로 업데이트될 예정이다.

---

## 1. 개요

`on-seoul-agent`는 사용자의 자연어 질문을 받아, 의도를 분류하고 적절한 검색 도구를 호출한 뒤, 자연어 답변과 시설 카드를 생성하는 **멀티 에이전트** 서비스이다.
여러 에이전트와 도구, 스킬로 구성된다.

| 구성 요소 | 위치 | 역할 |
|---|---|---|
| **에이전트** (Agent) | `agents/` | 의도 분류, 파라미터 추출, 답변 생성 |
| **도구** (Tool) | `tools/` | DB 조회 추상화 (SQL / 벡터 / 지도) |
| **워크플로우** | `agents/workflow.py` | 에이전트·도구를 조합해 파이프라인 실행 |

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

각 에이전트는 공유 상태인 **`AgentState`** (TypedDict) 를 입력받아 필드를 채운 새 상태를 반환한다. 상태 변이는 하지 않고 `{**state, key: value}` 스프레드 패턴을 사용한다.

---

## 3. 에이전트 (Agents)

### 3-1. Router Agent — 의도 분류

LCEL `prompt | llm.with_structured_output` 으로 사용자 메시지를 `IntentType` 4종 중 하나로 분류한다.

| 입출력 | 필드 |
|---|---|
| **in** | `message` |
| **out** | `intent` |

### 3-2. SQL Agent — 정형 데이터 조회

LLM이 SQL을 직접 생성하지 않는다. 메시지에서 필터 파라미터만 구조화 출력으로 추출한 뒤 `sql_search` 도구를 호출한다.

| 입출력 | 필드 |
|---|---|
| **in** | `message` |
| **out** | `sql_results` |

### 3-3. Vector Agent — 의미 기반 검색

LLM으로 질의를 벡터 검색용 문장으로 정제 → Gemini 임베딩 → `vector_search` 도구 호출.

| 입출력 | 필드 |
|---|---|
| **in** | `message` |
| **out** | `refined_query`, `vector_results` |

### 3-4. Answer Agent — 답변 생성

검색 결과를 자연어 답변 + 시설 카드로 가공한다.

| 입출력 | 필드 |
|---|---|
| **in** | `message`, `intent`, `sql_results`, `vector_results`, `map_results`, `title_needed` |
| **out** | `answer`, `title` (`title_needed=True` 일 때) |

특이사항:

- `sql_results` / `vector_results` / `map_results` 를 단일 목록으로 합쳐 LLM에 전달한다.
- `service_url` 이 없으면 `https://yeyak.seoul.go.kr` 로 fallback한다.
- `title_needed=True` 이면 대화 제목(10자 이내)을 별도 LLM 호출로 생성한다.

### 3-5. IntentType 분류 기준

| IntentType | 분류 기준 | 예시 |
|---|---|---|
| `SQL_SEARCH` | 카테고리·자치구·접수 상태·날짜 등 정형 조건 | "지금 접수 중인 수영장" |
| `VECTOR_SEARCH` | 키워드·의미 기반 유사 시설 탐색 | "아이랑 체험할 수 있는 곳" |
| `MAP` | 지도·위치·반경 탐색 | "내 주변 500m 이내 체육관" |
| `FALLBACK` | 인사·기능 문의 등 그 외 | "어떤 서비스를 제공하나요?" |

---

## 4. 도구 (Tools)

에이전트는 SQL을 직접 작성하거나 벡터 연산을 직접 다루지 않는다. DB 조회는 아래 세 도구로 위임된다.

### 4-1. `sql_search` — 정형 필터 조회

`on_data.public_service_reservations` 테이블을 파라미터화 SQL로 조회한다. 모든 필터 값은 bind 파라미터로 전달하므로 SQL Injection 위험이 없다.

| 파라미터 | 설명 |
|---|---|
| `max_class_name` | 대분류 카테고리 (체육시설·문화행사·시설대관·교육·진료) |
| `area_name` | 서울 자치구 (예: 마포구) |
| `service_status` | 예약 상태 (접수중·접수예정·마감·대기) |
| `keyword` | 시설명·장소명 키워드 (`%keyword%` ILIKE) |
| `top_k` | 최대 반환 건수 (기본값: 10) |

### 4-2. `vector_search` — 의미 기반 유사도 검색 (post-filter)

전체 임베딩에서 유사도 상위 `scan_k`(`top_k × 5`)를 먼저 뽑은 뒤, 서브쿼리 외부에서 `max_class_name`, `area_name`, `service_status` 를 post-filter로 적용한다.

**Post-filter를 채택한 이유**: pgvector는 WHERE 조건과 HNSW 인덱스를 동시에 활용하지 못한다. pre-filter를 적용하면 인덱스를 우회해 sequential scan으로 빠지므로, 전체를 HNSW로 먼저 검색하고 후처리로 필터링하는 쪽이 현재 데이터 규모(수만 건)에서 인덱스 효율과 검색 품질 모두 유리하다. `scan_k`를 충분히 크게 잡아 필터 탈락으로 인한 결과 부족 문제를 완충한다.

| 파라미터 | 설명 |
|---|---|
| `query_vector` | 쿼리 임베딩 벡터 (1536차원) |
| `max_class_name`, `area_name`, `service_status` | post-filter (None이면 미적용) |
| `top_k` | 최종 반환 건수 (기본값: 10) |
| `min_similarity` | 코사인 유사도 하한, 기본값 0.6(튜닝 가능) |

### 4-3. `map_search` — 위치 기반 반경 검색

PostgreSQL `earthdistance` + `cube` 확장으로 사용자 위치(위도·경도) 기준 반경 내 시설을 거리 오름차순으로 조회하고 GeoJSON FeatureCollection으로 반환한다. lat/lng 미전송 시 FALLBACK으로 대체된다.

| 파라미터 | 설명 |
|---|---|
| `lat`, `lng` | 기준점 위도·경도 |
| `radius_m` | 검색 반경 (미터, 기본값: 1000) |
| `top_k` | 최대 반환 건수 (기본값: 20) |

반환값: `GeoJSON FeatureCollection` — 각 Feature의 `properties` 에 시설 정보와 `distance_m` 포함.

### 4-4. 도구 선택 기준

| 상황 | 도구 |
|---|---|
| 카테고리·지역·상태·키워드로 정형 필터링 | `sql_search` |
| 자연어 의미 기반 유사도 검색 | `vector_search` |
| 사용자 위치 기준 반경 내 시설 탐색 | `map_search` |

---

## 5. 공유 상태 — AgentState

에이전트 간 데이터는 `AgentState` (TypedDict)로 흐른다.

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

## 6. DB 세션 라우팅

| 에이전트 / 작업 | 세션 | DB | 대상 테이블 |
|---|---|---|---|
| SQL Agent → `sql_search` | `data_session` | `on_data` | `public_service_reservations` |
| Vector Agent → `vector_search` | `ai_session` | `on_ai` | `service_embeddings` |
| `map_search` | `data_session` | `on_data` | `public_service_reservations` (earthdistance) |
| Trace 적재 | `ai_session` | `on_ai` | `chat_agent_traces` |

---

## 7. 워크플로우 실행

`AgentWorkflow.run(state, *, data_session, ai_session)` 한 번 호출로 Router → Branch → Answer → Trace 적재가 끝난다. 각 에이전트는 생성자 주입으로 교체 가능하여 단위 테스트에서 Mock으로 대체한다.

---

## 8. 오류 처리

운영 시점에 사용자 응답 품질과 디버깅에 직결되는 정책이므로 별도 섹션으로 정리한다.

### 8-1. `error` 필드의 의미

- 에이전트 실행 중 발생한 예외 메시지를 문자열로 저장한다.
- `None` 이면 정상 완료, 값이 있으면 워크플로우 어딘가에서 예외가 발생했음을 의미한다.
- `trace.error` 에도 동일한 값이 기록되어 `chat_agent_traces` 테이블로 영구 보존된다.

### 8-2. Fallback 메시지 정책

| 상황 | 처리 |
|---|---|
| 에이전트 실행 중 예외 발생 | `answer` 에 안내 메시지 설정, `error` 에 예외 메시지 기록, `node_path` 에 `"error"` append |
| `MAP` intent 인데 `lat`/`lng` 미제공 | 검색 생략 후 Answer Agent 호출. `node_path` 에 `"map_fallback"` append |
| Answer Agent 결과의 `service_url` 누락 | `https://yeyak.seoul.go.kr` 로 fallback |

예외 발생 시 사용자에게 노출되는 메시지:

> 죄송합니다, 일시적인 오류가 발생했습니다. 잠시 후 다시 시도해 주세요.

### 8-3. Trace best-effort 정책

`chat_agent_traces` 적재는 `finally` 블록에서 실행되며, 다음 원칙을 따른다.

- **저장 실패는 워크플로우 결과에 영향을 주지 않는다.** 사용자 응답이 trace 저장 실패 때문에 손실되지 않도록 보장한다.
- 저장 실패 시 `logger.warning` 으로만 기록하고 세션을 rollback한다.
- 워크플로우 본문에서 예외가 발생하더라도 `finally` 에서 trace 적재가 시도되므로, 실패한 실행도 분석 가능하다.

---

## 9. LangGraph 전환 계획

| 항목 | 현재 (LCEL) | 전환 후 (LangGraph) |
|---|---|---|
| 진입 파일 | `agents/workflow.py` | `agents/graph.py` |
| 분기 | `_dispatch()` if/elif | `StateGraph` 조건부 엣지 |
| 에이전트 재사용 | — | 각 Agent 메서드를 노드로 그대로 등록 |
| 상태 규약 | `AgentState` TypedDict | 동일 유지 |

`AgentState` 기반 입출력 규약을 유지하므로 **각 Agent 클래스는 수정 없이 재사용**한다. 본 Wiki는 전환 시점에 그래프 다이어그램과 노드별 상세 설명으로 재작성된다.