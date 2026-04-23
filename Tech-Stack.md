# 기술 스택

## 선정 기준

| 기준 | 내용 |
|---|---|
| 라이선스 | 오픈소스 (상업적 이용 제한 없는 라이선스) |
| 지원 정책 | LTS 또는 장기 안정 버전 우선 |
| 버전 | 최신 Stable 기준 |
| 이식성 | Cloud 전환 가능성 고려 (벤더 종속 최소화) |

---

## API Service (Spring Boot)

인증, 사용자 관리, 대화 이력, AI Service와의 통신을 담당합니다.

| 기술 | 버전 | 선택 이유 |
|---|---|---|
| Java | 21 (LTS) | Virtual Thread 지원, LTS |
| Spring Boot | 3.5.x (Spring 6.2) | Spring 최신 Stable, Virtual Thread 친화적 |
| Gradle | - | 빌드 도구 |
| Spring WebMVC | - | Virtual Thread 기반 동기식 처리에 적합. Webflux 대비 JPA·OAuth 연동 제약 없음 |
| Spring Data JPA + Hibernate | - | ORM |
| Spring Security | - | OAuth 2.0 Client / Resource Server |
| WebClient | - | AI Service SSE 스트리밍 수신용 논블로킹 HTTP 클라이언트 |
| PostgreSQL Driver | - | RDB 연결 |
| Lombok | - | 보일러플레이트 제거 |

> **Webflux vs WebMVC 결정 근거**
> SSE 수신은 WebClient로 처리하므로 WebMVC에서도 논블로킹 처리 가능.
> JPA, Spring Security OAuth2, 일반적인 생태계 호환성을 고려해 WebMVC + Virtual Thread 채택.

---

## AI Service (FastAPI)

데이터 수집 파이프라인, 에이전트 오케스트레이션, 벡터 검색을 담당합니다.

| 기술 | 버전 | 선택 이유 |
|---|---|---|
| Python | 3.13+ | 최신 Stable, 성능 개선(GIL 완화) |
| FastAPI | 0.115.x | 비동기 지원, 자동 스키마 생성, LangChain 생태계 친화적 |
| uv | - | 패키지·가상환경 관리. pip 대비 빠른 의존성 해결 |
| LangChain (LCEL) | - | Phase 1 절차식 체인 구현 |
| LangGraph | - | Phase 2 Agent 오케스트레이션 전환 예정 |
| langchain-google-genai | - | Gemini 2.0 Flash (기본 LLM + 임베딩) |
| langchain-openai | - | GPT-4o-mini, LLM Fallback 용도 |
| SQLAlchemy (async) + asyncpg | - | 비동기 PostgreSQL 연결 |
| pgvector | - | 벡터 유사도 검색 (PostgreSQL 확장) |
| pydantic-settings | - | 환경변수 기반 설정 관리 |
| aiolimiter | - | LLM API 호출 Rate Limit 제어 |
| APScheduler | - | 수집 스케줄링, 알림 트리거 감지 |

---

## Data Layer

| 기술 | 버전 | 라이선스 | 선택 이유 |
|---|---|---|---|
| PostgreSQL | 18 | PostgreSQL (BSD 계열) | pgvector·earthdistance·cube 확장 통합, Cloud 호환 (RDS·Cloud SQL 등) |
| Redis | 7.2 | BSD 3-Clause | 알림 템플릿 캐싱, 멀티턴 에이전트 상태 캐싱 (LangGraph Checkpointer) |

> 멀티턴 에이전트 상태 캐싱 (LangChain 에서) LangGraph 전환시에, 알림 템플릿 캐싱은 Post-MVP 단계에서 도입예정입니다.

---

## Infrastructure

| 기술 | 용도 | 선택 이유 |
|---|---|---|
| Docker | 컨테이너화, 로컬 개발 환경 통일 | Kubernetes는 1인 개발 범위 초과로 제외 |
| Nginx | Reverse Proxy | SSE 지원 (`proxy_buffering off`), 설정 복잡도 낮음 |

---

## Frontend

| 기술 | 상태 |
|---|---|
| WebApp | **미확정** — 기술 선정 후 업데이트 예정 |

---

## 미확정 항목

| 항목 | 현황 |
|---|---|
| Frontend 기술 | 미결정 |
| LLM 모델 확정 | Gemini 2.0 Flash 기본, GPT-4o-mini Fallback (비용 모니터링 후 조정) |