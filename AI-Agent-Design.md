# AI 에이전트 설계

> 이 페이지는 사용자 질문이 어떤 과정을 거쳐 응답을 생성하는지, `on-seoul-agent`의 에이전트,도구,그래프 구조를 중심으로 설명한다. 

---

## 1. 개요

`on-seoul-agent`는 사용자의 자연어 질문을 받아, 의도를 분류하고 적절한 검색 도구를 호출한 뒤, 자연어 답변과 시설 카드를 생성하는 **멀티 에이전트** 서비스이다. LangGraph 위에서 노드와 조건부 엣지로 조립된다.

| 구성 요소 | 역할 |
|---|---|
| **에이전트** (Agent) | 의도 분류, 파라미터 추출, 답변 생성 |
| **도구** (Tool) | DB 조회 추상화 (SQL / 벡터 / BM25 / 지도) |
| **그래프** | 노드,엣지 조립 및 실행 |

---

## 2. 전체 흐름

```mermaid
flowchart TD
    START(["사용자 메시지"])
    ROUTER["router_node<br/>(Router Agent)"]
    SQL["sql_node<br/>(SQL Agent)"]
    VECTOR["vector_node<br/>(Vector Agent)<br/>BM25 + vector RRF"]
    MAP["map_node<br/>(map_search)"]
    FALLBACK["fallback_node"]
    ANSWER["answer_node<br/>(Answer Agent)"]
    SELF_CORR{{"self_correction<br/>answer 비고 retry=0?"}}
    TRACE(["trace_node<br/>chat_agent_traces 적재"])

    START --> ROUTER
    ROUTER -- "SQL_SEARCH" --> SQL
    ROUTER -- "VECTOR_SEARCH" --> VECTOR
    ROUTER -- "MAP (lat/lng 있음)" --> MAP
    ROUTER -- "MAP (lat/lng 없음)" --> FALLBACK
    ROUTER -- "FALLBACK" --> FALLBACK
    ROUTER -- "예외 (fallback_answer 주입)" --> ANSWER

    SQL --> ANSWER
    VECTOR --> ANSWER
    MAP --> ANSWER
    FALLBACK --> ANSWER

    ANSWER --> SELF_CORR
    SELF_CORR -- "Yes (최대 1회)" --> ROUTER
    SELF_CORR -- "No" --> TRACE
```

각 노드는 공유 상태인 **`AgentState`** 를 입력받아 부분 업데이트를 반환한다. LangGraph가 상태 병합을 담당하므로 노드 내부에서 직접 변이하지 않는다. 그래프 전체에는 재귀 제한이 적용되어 무한 사이클을 방지한다.

---

## 3. 에이전트 (Agents)

### 3-1. Router Agent — 의도 분류

사용자 메시지를 `IntentType` 4종 중 하나로 분류한다. LLM의 구조화 출력 기능을 사용해 정해진 enum 값만 반환받는다.

| 입출력 | 필드 |
|---|---|
| **in** | `message` |
| **out** | `intent` |

**예외 처리**: 분류 중 예외가 발생하면 fallback 안내 메시지를 답변으로 주입하고 오류 정보를 함께 기록한다. 후속 self-correction 단계는 답변이 이미 채워진 상태이므로 즉시 trace 단계로 종료된다 (무한루프 방지).

### 3-2. SQL Agent — 정형 데이터 조회

LLM이 SQL을 직접 생성하지 않는다. 메시지에서 필터 파라미터만 추출한 뒤 `sql_search` 도구를 호출한다.

| 입출력 | 필드 |
|---|---|
| **in** | `message` |
| **out** | `sql_results` |

### 3-3. Vector Agent — 의미 기반 검색 (BM25 + vector 하이브리드)

> Phase 14에서 BM25 경로가 신설되어 **하이브리드 검색**으로 동작한다.

1. **질의 정제** — LLM으로 사용자 질의를 벡터 검색용 문장으로 정제하고, post-filter용 파라미터(대분류,자치구,예약 상태)를 함께 추출한다.
2. **이중 경로 병렬 실행**
   - **BM25 경로**: 한국어 형태소 토크나이저로 질의를 분해 → `bm25_search` 도구 호출 → 시설 ID와 BM25 점수 목록 획득
   - **Vector 경로**: 임베딩 모델로 질의를 벡터화 → `vector_search` 도구 호출 (post-filter 적용)
3. **RRF 결합** — 두 결과의 순위를 Reciprocal Rank Fusion으로 결합하여 최종 결과로 저장한다.

| 입출력 | 필드 |
|---|---|
| **in** | `message` |
| **out** | `refined_query`, `vector_results` |

**BM25 도입 배경**: ParadeDB Lindera의 사용자 사전이 SQL API 레벨에서 지원되지 않아 커스텀 사전 적용에 소스 빌드가 필요했다. 애플리케이션 레이어에서 사전 토크나이징한 결과를 BM25 쿼리 조건으로 넘기는 방식으로 우회한다. 도메인 용어(예: "따릉이", "한강공원")는 화이트리스트로 보존된다.

### 3-4. Answer Agent — 답변 생성

검색 결과를 자연어 답변 + 시설 카드로 가공한다.

| 입출력 | 필드 |
|---|---|
| **in** | `message`, `intent`, `sql_results`, `vector_results`, `map_results`, `title_needed` |
| **out** | `answer`, `title` (`title_needed=True` 일 때) |

특이사항:

- 세 가지 검색 결과를 단일 목록으로 합쳐 LLM에 전달한다.
- 시설 URL이 없으면 예약 사이트 메인(`https://yeyak.seoul.go.kr`)으로 fallback한다.
- 대화 제목이 필요한 경우(첫 메시지 등) 10자 이내 제목을 별도 LLM 호출로 생성한다.
- 입력 상태에 이미 오류 메시지와 fallback 답변이 함께 채워진 경우(Router 예외 fast-path) 추가 LLM 호출 없이 즉시 반환한다.

### 3-5. IntentType 분류 기준

| IntentType | 분류 기준 | 예시 |
|---|---|---|
| `SQL_SEARCH` | 카테고리,자치구,접수 상태,날짜 등 정형 조건 | "지금 접수 중인 수영장" |
| `VECTOR_SEARCH` | 키워드,의미 기반 유사 시설 탐색 | "아이랑 체험할 수 있는 곳" |
| `MAP` | 지도,위치,반경 탐색 | "내 주변 500m 이내 체육관" |
| `FALLBACK` | 인사,기능 문의 등 그 외 | "어떤 서비스를 제공하나요?" |

---

## 4. 도구 (Tools)

에이전트는 SQL을 직접 작성하거나 벡터 연산을 직접 다루지 않는다. DB 조회는 아래 네 도구로 위임된다.

### 4-1. `sql_search` — 정형 필터 조회

`on_data` 데이터베이스의 공공예약 시설 테이블을 파라미터화 SQL로 조회한다. 모든 필터 값은 bind 파라미터로 전달하므로 SQL Injection 위험이 없다.

| 파라미터 | 설명 |
|---|---|
| `max_class_name` | 대분류 카테고리 (체육시설,문화행사,시설대관,교육,진료) |
| `area_name` | 서울 자치구 (예: 마포구) |
| `service_status` | 예약 상태 (접수중,접수예정,마감,대기) |
| `keyword` | 시설명,장소명 키워드 (부분 일치) |
| `top_k` | 최대 반환 건수 |

### 4-2. `vector_search` — 의미 기반 유사도 검색 (post-filter)

전체 임베딩에서 유사도 상위 후보를 먼저 뽑은 뒤, 외부에서 대분류,자치구,예약 상태를 post-filter로 적용한다.

**Post-filter를 채택한 이유 (Phase 15)**: pgvector HNSW 인덱스는 WHERE 조건과 동시 동작하지 않아, pre-filter를 적용하면 인덱스를 우회해 sequential scan으로 빠진다. 전체를 HNSW로 먼저 검색하고 후처리로 필터링하는 쪽이 인덱스 효율과 검색 품질 모두 유리하다. 후보 스캔 범위를 충분히 크게 잡아 필터 탈락으로 인한 결과 부족을 완충한다.

| 파라미터 | 설명 |
|---|---|
| `query_vector` | 쿼리 임베딩 벡터 |
| `max_class_name`, `area_name`, `service_status` | post-filter (미지정 시 미적용) |
| `top_k` | 최종 반환 건수 |
| `min_similarity` | 코사인 유사도 하한 |

### 4-3. `bm25_search` — ParadeDB 전문 검색 (Phase 14 신설)

ParadeDB BM25 인덱스를 사용해 한국어 형태소 기반 키워드 매칭을 수행한다. 토큰 배열은 애플리케이션 레이어에서 사전 분해한 결과를 사용한다.

| 파라미터 | 설명 |
|---|---|
| `tokens` | 사전 분해된 토큰 배열 |
| `top_k` | 반환 건수 |

반환: 시설 ID와 BM25 점수 목록. Vector Agent에서 vector 결과와 RRF로 결합된다.

### 4-4. `map_search` — 위치 기반 반경 검색

PostgreSQL `earthdistance` + `cube` 확장으로 사용자 위치(위도,경도) 기준 반경 내 시설을 거리 오름차순으로 조회하고 GeoJSON FeatureCollection으로 반환한다. 위치 좌표 미전송 시 FALLBACK으로 대체된다.

| 파라미터 | 설명 |
|---|---|
| `lat`, `lng` | 기준점 위도,경도 |
| `radius_m` | 검색 반경 (미터) |
| `top_k` | 최대 반환 건수 |

반환값: GeoJSON FeatureCollection — 각 Feature에 시설 정보와 거리(`distance_m`)가 포함된다.

### 4-5. 도구 선택 기준

| 상황 | 도구 |
|---|---|
| 카테고리,지역,상태,키워드로 정형 필터링 | `sql_search` |
| 자연어 의미 기반 유사도 검색 | `vector_search` + `bm25_search` (RRF 결합) |
| 사용자 위치 기준 반경 내 시설 탐색 | `map_search` |

---

## 5. 공유 상태 — AgentState

에이전트 간 데이터는 `AgentState` 로 흐른다. LangGraph가 부분 업데이트를 자동으로 병합한다.

| 필드 | 작성 주체 | 설명 |
|---|---|---|
| `room_id`, `message_id`, `message`, `title_needed` | 호출자 | 입력 |
| `lat`, `lng` | 호출자 | MAP intent 용 위치 |
| `intent` | router_node | 분류된 의도 |
| `refined_query` | vector_node | 벡터 검색용 정제 질의 |
| `sql_results` | sql_node | SQL 조회 결과 |
| `vector_results` | vector_node | BM25 + vector RRF 결합 결과 |
| `map_results` | map_node | 반경 검색 GeoJSON |
| `answer`, `title` | answer_node | 최종 답변 / 대화 제목 |
| `trace` | trace_node | 의도,노드 경로,소요 시간 |
| `error` | 각 노드 | 오류 메시지 |
| `retry_count` | router_node | 자기 교정 재시도 횟수 (0=초기, 최대 1) |

---

## 6. DB 세션 라우팅

| 노드 / 작업 | 세션 | DB | 대상 테이블 |
|---|---|---|---|
| sql_node → `sql_search` | data_session | `on_data` | `public_service_reservations` |
| vector_node → `vector_search` | ai_session | `on_ai` | `service_embeddings` |
| vector_node → `bm25_search` | ai_session | `on_ai` | `service_embeddings` (ParadeDB BM25) |
| map_node → `map_search` | data_session | `on_data` | `public_service_reservations` (earthdistance) |
| trace_node | ai_session | `on_ai` | `chat_agent_traces` |

---

## 7. 그래프 실행

그래프는 단일 진입점(`run`)으로 router → 분기 → answer → self-correction → trace 적재까지 한 번에 실행한다. 스트리밍 진입점(`stream`)은 동일 실행을 이벤트 튜플 시퀀스로 반환하여 SSE 릴레이에 사용된다.

각 에이전트는 생성자 주입으로 교체 가능하여 단위 테스트에서 Mock으로 대체할 수 있다. 컴파일된 그래프는 캐시되어 프로세스당 1회만 컴파일된다.

### 7-1. 조건부 엣지

| 엣지 | 동작 |
|---|---|
| `router_node → ?` | `intent` 와 좌표 유무로 다음 노드를 결정. Router 예외 시 오류 + fallback 답변이 채워져 있으면 `answer_node` 로 단락한다. |
| `answer_node → ?` | 답변이 비어 있고 재시도 횟수가 0이면 `router_node` 로 재진입, 아니면 `trace_node` 로 진행. |

### 7-2. Self-Correction 사이클 (Phase 17)

LangGraph의 cycle 기능을 활용한 1회 한정 재시도 루프:

```
answer_node → [self-correction edge]
                  ├─ needs_retry → router_node (재시도 횟수 증가)
                  └─ otherwise   → trace_node (종료)
```

**재진입 감지**: 노드 실행 이력에 Router 경로 흔적이 있으면 재진입으로 간주하고 재시도 횟수를 1로 올린다.

**재시도 트리거 조건**:

- `answer`가 비어 있을 때만 재검색이 의미 있다. 오류 + fallback 답변 조합은 이미 최선의 응답이므로 재시도하지 않는다.
- 재시도 횟수가 1 이상이면 항상 `trace_node` 로 진행 — 최대 1회 보장.
- 추가로 그래프 호출 시 재귀 제한을 명시하여 어떤 경우에도 무한 사이클을 차단한다.

---

## 8. 오류 처리

운영 시점에 사용자 응답 품질과 디버깅에 직결되는 정책이므로 별도 섹션으로 정리한다.

### 8-1. `error` 필드의 의미

- 노드 실행 중 발생한 예외 메시지를 문자열로 저장한다.
- `None` 이면 정상 완료, 값이 있으면 그래프 어딘가에서 예외가 발생했음을 의미한다.
- 동일한 값이 trace 에도 기록되어 `chat_agent_traces` 테이블로 영구 보존된다.
- SSE 오류 이벤트로 전달될 때는 내부 메시지가 그대로 노출되지 않도록 사용자 안내 문구로 sanitize 된다.

### 8-2. Fallback 메시지 정책

| 상황 | 처리 |
|---|---|
| router_node 예외 발생 | 답변에 안내 메시지 주입, 오류 원인 기록, 노드 경로에 오류 표시, self-correction 우회 |
| sql/vector/map/answer 노드 예외 | 오류 기록, 노드 경로에 오류 표시, 가능하면 빈 결과로 다음 노드 진행 |
| `MAP` intent 인데 좌표 미제공 | 검색 생략 후 `fallback_node` 로 분기 |
| Answer Agent 결과의 시설 URL 누락 | 예약 사이트 메인(`https://yeyak.seoul.go.kr`)으로 fallback |

예외 발생 시 사용자에게 노출되는 메시지:

> 죄송합니다, 일시적인 오류가 발생했습니다. 잠시 후 다시 시도해 주세요.

### 8-3. Trace best-effort 정책

`chat_agent_traces` 적재는 다음 원칙을 따른다.

- **저장 실패는 그래프 결과에 영향을 주지 않는다.** 사용자 응답이 trace 저장 실패 때문에 손실되지 않도록 보장한다.
- 저장 실패 시 warning 로그만 남기고 세션을 rollback한다.
- 본문 노드에서 예외가 발생하더라도 trace 노드가 종단으로 항상 도달하므로, 실패한 실행도 분석 가능하다.