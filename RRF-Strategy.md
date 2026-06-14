# RRF 결합 전략

## 개요

> on-seoul 하이브리드 검색에서 **다중 검색 채널의 결과를 결합하는 방식**을 정의한다. Track A/B/C 벡터 검색과 BM25 검색의 결과를 Reciprocal Rank Fusion으로 통합하고, 의도별 가중치 프로파일을 적용하기 위해 Router Agent를 확장한다.

본 문서는 [임베딩 개선 전략](./Embedding-Strategy)의 색인/검색 파이프라인을 전제로 한다. 임베딩 트랙 구성(Track A/B/C)과 HyDE 적용 방식은 해당 문서를 따른다.

---

## 결합 대상

RRF로 결합하는 검색 결과는 다음 네 가지다.

| 채널 | 데이터 소스 | 설명 |
|---|---|---|
| Track A 벡터 검색 | `service_embeddings WHERE row_kind='identity'` | 시설 신원 텍스트(지역, 분류, 시설명 등) 임베딩 |
| Track B 벡터 검색 | `service_embeddings WHERE row_kind='summary'` | `extracted.summary` 임베딩 |
| Track C 벡터 검색 | `service_embeddings WHERE row_kind='question'` | LLM 생성 예상 질문 임베딩 (HyQE). 시설당 N행. |
| BM25 | `service_embeddings` BM25 partial index (`WHERE row_kind='identity'`) | `service_name` + `metadata.extracted` 색인, 원문 질의 사용 |

세 트랙 모두 동일한 `service_embeddings` 통합 테이블의 partial query다. Track C는 한 시설에 다수 row가 존재하므로 결합 전 SQL(`tools/question_search.py`)의 `DISTINCT ON (service_id)` 로 시설당 최고 유사도 1건만 유지해 중복을 제거한다.

---

## 왜 RRF인가

네 채널은 서로 다른 척도의 점수를 낸다. 벡터 검색은 코사인 유사도(0~1 부근)를, BM25는 IDF 기반 점수(상한이 없고 질의 길이/희소성에 따라 폭이 크다)를 돌려준다. 이 값들을 그대로 더하거나 평균하면 척도가 큰 채널이 결과를 지배하고, 채널마다 min-max/z-score로 정규화해도 분포가 질의마다 흔들려 안정적이지 않다.

RRF(Reciprocal Rank Fusion)는 점수의 *크기*를 버리고 각 채널 안에서의 *순위*만 쓴다. 한 service_id의 최종 점수는 채널별로 `1 / (k + rank)`를 더한 값이다(`core/rrf.py`, `k`는 `rrf_k_constant`, 기본 60). 순위만 쓰므로 척도가 다른 채널을 정규화 없이 바로 합칠 수 있고, 여러 채널에서 고르게 상위에 든 시설이 자연스럽게 위로 올라온다.

- **척도 독립**: 코사인 유사도와 BM25 점수를 같은 자로 비교하지 않아도 된다.
- **이상치에 강함**: 한 채널이 비정상적으로 큰 점수를 내도 순위로 환산되므로 융합 결과를 왜곡하지 않는다.
- **튜닝 포인트가 적다**: 채널별 정규화 파라미터 대신 상수 `k` 하나와 채널 가중치만 다룬다.
- **가중치 없이도 견고하다**: 균일 가중(1, 1, 1, 1)만으로도 안정적인 baseline을 주므로, 가중치는 그 위에서 측정으로 검증할 수 있다(아래 가중치 결정 원칙).

상수 `k`는 순위 차이를 점수 차이로 얼마나 크게 반영할지를 정한다. 작을수록 1위의 가중이 급격히 커지고, 클수록 상위권이 완만해진다. 기본 60은 RRF 원논문의 표준값으로, baseline 측정의 출발점으로 둔다.

---

## 가중치 결정 원칙

세 트랙의 벡터 검색 결과와 BM25 결과를 RRF로 결합한다. 가중치는 사전에 직관으로 정하지 않고 **평가셋 측정 후 결정**한다. RRF는 가중치 없이도 견고한 baseline을 제공하므로, 가중치 도입은 지표를 측정하여 조절해야 한다.

### 진행 순서

1. **비가중치 RRF**(1, 1, 1, 1)로 봉인 평가셋을 측정한다. 현재 운영값은 `rrf_unweighted_baseline=True`다.
2. 카테고리별 recall을 분석한다. Track C 비중을 올렸을 때 의미/맥락형 recall이 얼마나 오르고 식별형 recall이 얼마나 떨어지는지 수치로 확인한다.
3. 측정 결과를 보고 가중치를 조정한다. 검증 전 값은 코드에 박지 않고 `core/config.py`의 `rrf_weight_profiles` config로 분리한다.

---

## Router Agent 확장

평가셋 질의를 유형별로 분석한 결과([임베딩 개선 전략](./Embedding-Strategy)의 질의 패턴 참조), sub_intent에 따라 어느 임베딩 트랙이 정답을 담는지가 달랐다. 식별형은 시설명/지역이 걸리는 Track A와 BM25에, 세부정보형은 추출 요약인 Track B에, 의미/맥락형은 예상 질문인 Track C에 정답이 실리는 경향이다. 그렇다면 모든 트랙을 같은 무게로 합치기보다 의도별로 주력 트랙에 무게를 더 싣는 편이 유리할 수 있다 — 이것이 트랙 가중치를 두는 이유다.

다만 이는 어디까지나 가설이고, 균일 가중 RRF도 충분히 견고하므로(위 "왜 RRF인가"), 비가중 baseline부터 측정한 뒤 그 위에서 가중치를 검증한다. 이를 위해 기존 Router Agent를 확장한다.

### 현재 구성

기존 Router Agent는 사용자 메시지를 IntentType 5종(`SQL_SEARCH`, `VECTOR_SEARCH`, `ANALYTICS`, `MAP`, `FALLBACK`) 중 하나로 분류한다. `history`(직전 N턴 USER/ASSISTANT 이력) 컨텍스트를 활용해 follow-up 질의의 카테고리/지역을 이어받는다.

> `ANALYTICS`는 GROUP BY COUNT / DISTINCT 정형 집계 경로로, 본 문서의 RRF/벡터 검색 가중치 대상이 아니다(`vector_sub_intent` 확장과 무관). 아래 내용은 `VECTOR_SEARCH` 경로에만 적용된다.

### 확장 방향

`VECTOR_SEARCH`로 분류된 질의를 다시 **vector_sub_intent**로 세분화해 트랙 가중치 프로파일을 선택할 수 있게 한다. 별도 Enum 타입을 두지 않고, Router Agent의 `_IntentOutput`에 필드를 추가해 IntentType 분류와 같은 호출에서 산출한다(`agents/router_agent.py`).

```python
# agents/router_agent.py — _IntentOutput 일부
vector_sub_intent: Literal["identification", "detail", "semantic"] | None = None
#   identification : 시설명/지역+분류 식별형
#   detail         : 요금/취소/시간/절차 등 세부정보형 ("어떻게 예약해?" 포함)
#   semantic       : 활동/체험/맥락 의미형 (default)
```

분류 결과는 `vector_sub_intent` 슬롯으로 `VectorAgent`에 전달되어 트랙 가중치 프로파일을 결정한다(`agents/vector_agent.py`의 `_profile_for_sub_intent`). Router Agent와 VectorAgent 사이의 데이터 흐름은 다음과 같다.

```
Router Agent
    ├─ IntentType: VECTOR_SEARCH
    └─ vector_sub_intent: identification | detail | semantic
            │
            └─→ VectorAgent
                    ├─ _RefinedQuery 생성 (refined_query, hyde_document, filters)
                    └─ 트랙 가중치 프로파일 선택 (sub_intent 기반)
```

`vector_sub_intent` 분류는 별도 LLM 호출을 만들지 않고 Router Agent의 IntentType 분류 체인에 필드를 추가해 단일 호출 안에서 처리한다.

---

## 의도별 가중치 프로파일

초기 후보값은 `core/config.py`의 `rrf_weight_profiles`에 정의돼 있다. 측정 결과에 따라 조정한다.

| vector_sub_intent | Track A | Track B | Track C | BM25 | 비고 |
|---|---|---|---|---|---|
| `identification` | 0.5 | 0.25 | 0.25 | 0.5 | BM25가 식별 질의의 주력 채널 |
| `detail` | 0.2 | 0.5 | 0.3 | 0.4 | 요약/추출 정보가 핵심 |
| `semantic` (default) | 0.15 | 0.35 | 0.5 | 0.3 | HyQE가 가장 강한 영역 |

### 적용 원칙 — 단계적 활성화

가중치와 sub_intent는 두 config 플래그로 단계적으로 켠다.

- **Phase 1 (현재)**: `rrf_unweighted_baseline=True` → 위 프로파일을 무시하고 모든 채널 가중치 1.0(비가중치 RRF)로 baseline을 측정한다.
- **Phase 2**: baseline 측정 후 `scripts/eval/tune_weights.py` 그리드 서치 결과를 `rrf_weight_profiles`에 수동 반영하고 `rrf_unweighted_baseline=False`로 전환한다.
- **Phase 3**: `vector_sub_intent_enabled=False`인 동안에는 sub_intent 분류 결과를 무시하고 `vector_default_sub_intent`(`semantic`) 프로파일 한 세트만 사용한다. sub_intent 분류 정확도 ≥80%가 검증되면 `vector_sub_intent_enabled=True`로 전환해 의도별 프로파일을 활성화하고, 오분류 케이스의 recall 회귀를 측정한다. 여기서 정확도는 평가셋과 검색 결과를 비교해 기대치에 부합하는 지표가 나오는지로 확인한다. 80%는 의도별 프로파일을 신뢰하고 켜기 위한 게이트다 — 분류가 충분히 맞아야 의도별 가중치의 이득이 오분류로 인한 recall 회귀를 넘어서기 때문이며, 이 기준선은 측정 결과에 따라 조정될 수 있다.

가중치 수치는 모두 config로 분리하고 코드에 박지 않는다.

---

## 리스크와 대응

| 리스크 | 영향 | 대응 |
|---|---|---|
| vector_sub_intent 오분류 | 잘못된 가중치 프로파일 적용으로 recall 회귀 | `vector_sub_intent_enabled=False`로 분류 정확도 ≥80% 검증 전까지 default 프로파일 단일 운영 |
| 가중치 overfit | 평가셋에 맞춘 가중치가 실제 사용 분포와 어긋남 | 봉인 평가셋으로만 측정, 프롬프트/few-shot에 노출 금지 |
| BM25 채널 가중치 | 측정 전 BM25 가중치도 미검증 | `rrf_weight_profiles`에 BM25 채널 가중치를 포함(0.5/0.4/0.3)했으나 baseline 측정 후 벡터 트랙과 함께 튜닝 |

---

## 결정 사항 요약

1. **비가중치 RRF로 baseline**을 잡고(`rrf_unweighted_baseline=True`) 평가셋 측정 후 가중치를 결정한다.
2. **Router Agent `_IntentOutput`에 `vector_sub_intent` 필드**를 추가해 의도별 가중치 프로파일을 적용한다. 별도 Enum/LLM 호출은 만들지 않는다.
3. **`vector_sub_intent_enabled=False`로 분류 정확도 ≥80% 검증 전까지는 default(`semantic`) 프로파일 단일 운영**한다.
4. **가중치 수치는 `core/config.py`의 `rrf_weight_profiles` config로 분리**하고 코드에 박지 않는다. BM25 채널 가중치도 프로파일에 포함한다.