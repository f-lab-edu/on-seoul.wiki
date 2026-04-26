## 시스템 아키텍처
### 개요

<img width="1150" height="550" alt="image" src="https://github.com/user-attachments/assets/d295fae3-cb25-4d85-818f-d9c764ed5785" />

### AI 서비스
> 멀티에이전트 오케스트레이션과 LLM 기반 추론을 담당한다. 자연어 답변에 포함될 데이터 조회(SQL, 벡터, 지도)는 에이전트가 호출하는 tool로 구축하여 활용한다.

```mermaid
graph TD
    CLIENT_EXT["Client"]

    subgraph API [API Layer]
        CHAT_RT["Chat Endpoint\n(SSE)"]
    end

    subgraph ORCHESTRATION [Orchestration]
        GRAPH["Workflow\n(LangGraph)"]
        ROUTER_AG["Intent Classifier"]
        SEARCH_AG["Search Agents\n(SQL / Vector / Map)"]
        ANS_AG["Answer Aggregator"]
    end

    subgraph TOOLS [Tools]
        DATA_TOOLS["Data Access\n(SQL · Vector · Map)"]
        EMBED["Embedding"]
    end

    subgraph LLM [LLM Layer]
        CLIENT["LLM Client\n(Gemini / GPT)"]
    end

    subgraph INFRA [Infrastructure]
        DB["Database\n(PostgreSQL + pgvector)"]
        CONFIG["Config & Secrets"]
    end

    %% Request
    CLIENT_EXT -- "HTTP" --> CHAT_RT
    CHAT_RT --> GRAPH

    %% Orchestration
    GRAPH --> ROUTER_AG
    ROUTER_AG -- "분기" --> SEARCH_AG
    SEARCH_AG --> ANS_AG
    ANS_AG --> GRAPH

    %% LLM 호출
    ROUTER_AG --> CLIENT
    SEARCH_AG --> CLIENT
    ANS_AG --> CLIENT

    %% Tools
    SEARCH_AG --> DATA_TOOLS
    DATA_TOOLS --> EMBED
    DATA_TOOLS --> DB

    %% Response
    GRAPH -- "SSE Stream" --> CHAT_RT
    CHAT_RT -- "SSE Stream" --> CLIENT_EXT

    %% Styling
    style GRAPH fill:#f9f,stroke:#333,stroke-width:2px
    style ORCHESTRATION fill:#fce4ec,stroke:#c62828
    style LLM fill:#e1f5fe,stroke:#01579b
    style TOOLS fill:#e8f5e9,stroke:#2e7d32
    style INFRA fill:#f3e5f5,stroke:#6a1b9a
    style CLIENT_EXT fill:#eeeeee,stroke:#999
```

### API 서비스
> 인증, 세션, 데이터 수집, 변경 이력 관리, 알림 발송, 대화 이력을 담당한다.

```mermaid
graph TD
    %% 외부 시스템
    Client([Client])
    AI_SVC{{AI Service<br/>FastAPI}}
    SEOUL_API{{서울 열린데이터 광장<br/>Open API}}
    FCM{{FCM<br/>Push Service}}

    %% 모듈 정의
    subgraph APP ["on-seoul-app : API & Infrastructure"]
        direction TB
        API_LAYER["API Layer<br/>(REST · SSE Relay)"]
        SECURITY_LAYER["Security<br/>(OAuth2 · JWT)"]
        NOTIFICATION["Notification<br/>(알림 발송)"]
        SCHEDULER["Scheduler<br/>(수집 트리거)"]
    end

    subgraph COLLECTOR ["on-seoul-collector : Data Pipeline"]
        direction TB
        EXT_CLIENT["External API Client<br/>(페이지네이션 · 재시도)"]
        PIPELINE["Pipeline<br/>(변환 · 변경감지 · Upsert)"]
    end

    subgraph DOMAIN ["on-seoul-domain : Core Business"]
        direction TB
        DOMAIN_MODEL["Domain Model<br/>(Entity · VO)"]
        DOMAIN_SVC["Domain Service<br/>(Business Logic)"]
        DOMAIN_REPO["Repository Interface"]
    end

    subgraph COMMON ["on-seoul-common : Shared"]
        direction TB
        SHARED["Exception · DTO · Utils"]
    end

    DB[(PostgreSQL)]

    %% 외부 → 앱
    Client --> API_LAYER
    API_LAYER -- "SSE Relay" --> AI_SVC

    %% 스케줄러 → 수집
    SCHEDULER -- "트리거" --> PIPELINE

    %% 수집 흐름
    EXT_CLIENT <-- "HTTP" --> SEOUL_API
    EXT_CLIENT --> PIPELINE
    PIPELINE -- "도메인 서비스 경유" --> DOMAIN_SVC

    %% 이벤트 기반 알림
    PIPELINE -. "ApplicationEvent<br/>(상태 변경)" .-> NOTIFICATION
    NOTIFICATION --> FCM

    %% 도메인 내부
    DOMAIN_SVC --> DOMAIN_REPO
    DOMAIN_REPO --> DB

    %% 모듈 의존성 (Gradle)
    APP ==== DOMAIN
    COLLECTOR ==== DOMAIN
    APP -.-  COMMON
    COLLECTOR -.- COMMON
    DOMAIN -..- COMMON

    %% 스타일링
    style DOMAIN fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px
    style APP fill:#e3f2fd,stroke:#1565c0
    style COLLECTOR fill:#f3e5f5,stroke:#7b1fa2
    style COMMON fill:#eeeeee,stroke:#616161,stroke-dasharray: 5 5
```
---

## 도메인 모델
### 개요(애그리거트)
<img width="1100" height="500" alt="image" src="https://github.com/user-attachments/assets/78f54097-dbc8-4782-b742-25b9e6e1b7ed" />
