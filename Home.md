## 소개

서울 열린데이터 광장의 공공 API를 활용해 서울시 및 산하기관, 자치구의 시설대관 및 예약 정보를 수집하고, 시민이 원하는 시설 예약을 쉽게 찾고 이용할 수 있도록 돕는 서비스입니다.
단순한 데이터 조회를 넘어, 멀티 에이전트 오케스트레이션과 실시간 스트리밍(SSE) 기술을 통해 AI와 백엔드 시스템이 어떻게 유기적으로 결합될 수 있는지 증명하는 것을 목적으로 합니다.

---

## 목표
> 본 프로젝트는 단순 기능 구현보다 엔지니어링적 의사결정 과정과 확장성에 초점을 맞춥니다.

| 목표 | 내용 |
|---|---|
| 멀티에이전트 구현 경험 | LangGraph 기반 Router → SQL/Vector → Answer Agent 워크플로우 설계, SSE 스트리밍으로 에이전트 중간 과정 실시간 노출 |
| 백엔드 설계 역량 강화 | MSA(Spring Boot + FastAPI) 서비스 분리, SSE 통신 프로토콜 채택, 수집 파이프라인(전체 갱신 + diff 감지) 구현 |
| 데이터 엔지니어링 경험 | 서울시 Open API 수집, 공통 스키마 정규화, pgvector 임베딩, SQL + 벡터 복합 조회 파이프라인 구축 |
| 업무 방식 개선 | 설계 결정마다 "왜"와 트레이드오프를 명시하고, 채택하지 않은 대안도 문서에 남김 |

**포트폴리오 중심** — 상업 서비스가 아닌, 백엔드 엔지니어로서 멀티에이전트 아키텍처와 AI 서비스 통합을 어떻게 설계했는지 보여주기 위한 프로젝트입니다.

**가볍고 심플한 구현 지향** — 서울시 공공서비스 예약(1000건 미만) 도메인에 집중하여 핵심 질의 흐름(자연어 → 에이전트 → 공공데이터 → 응답)을 직접 구현하는 것이 핵심입니다.

---

## 범위 및 주요 기능

### MVP
서울시 공공서비스 예약 5종(문화행사·체육시설·시* 설대관·교육·진료) 일 1회 수집 및 공통 스키마 정규화
변경 이력 추적 — 신규·상태변경·삭제 감지 및 이력 기록
자연어 질문 → 의도 분류(SQL / Vector / Map) → 공공데이터 조회 → 자연어 답변
Fallback 안내 — 답할 수 없는 질문에 서울시 공공예약 메인 링크 제공
에이전트 실행 중간 과정 실시간 노출 (SSE 스트리밍: 에이전트 전환·도구 호출·토큰 단위 응답)
인증 (OAuth 2.0 + JWT)
대화 이력 저장

### Post-MVP
개인화 알림 발송 — 상태 변경 감지 → 고정 템플릿 → FCM 발송 (PoC)
지도 기반 탐색 — 좌표 + 반경 검색 (earthdistance + cube)
복합 의도 처리 — 벡터 검색 → SQL 필터 조합
대화 이어가기 (멀티턴)
차트 시각화

---

## 문서 바로가기 (Navigation)
[Engineering Docs (Repo internal)](https://www.google.com/search?q=https://github.com/your-repo/on-seoul/tree/main/docs&authuser=1)
[AI 에이전트 설계 상세 (Agent Design)](https://www.google.com/search?q=./docs/agent-design.md&authuser=1)

[데이터 수집](https://github.com/f-lab-edu/on-seoul/wiki/4.-Data-Management#data-pipeline)

[통신 프로토콜](https://github.com/f-lab-edu/on-seoul/wiki/6.-Communication-Protocal)

### Wiki Pages
[기술 스택](https://github.com/f-lab-edu/on-seoul/wiki/2.-Tech-Stack)

[배포 전략](https://github.com/f-lab-edu/on-seoul/wiki/7.-DevOps#1-%EB%B0%B0%ED%8F%AC-%EC%A0%84%EB%9E%B5)

[관측 가능성 및 모니터링](https://github.com/f-lab-edu/on-seoul/wiki/7.-DevOps#2-%EA%B4%80%EC%B8%A1-%EA%B0%80%EB%8A%A5%EC%84%B1)

[인증 방식 명세](https://github.com/f-lab-edu/on-seoul/wiki/5.-Authentication)