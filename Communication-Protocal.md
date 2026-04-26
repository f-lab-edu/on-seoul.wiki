### 요약

결정: 기본적인 통신 방식은 HTTP 기반의 REST API를 활용하며, AI 에이전트 답변 중계는 **SSE (Server-Sent Events)를 표준 프로토콜로 채택**함.

**핵심 사유**
1. 네이티브 호환성: LangGraph의 astream_events(Async Generator)를 별도 변환 레이어 없이 브라우저까지 즉시 릴레이 가능.
2. 운영 효율성: 1인 개발 환경에서 gRPC나 WebSocket 대비 압도적으로 낮은 구현·운영 복잡도.
3. 인프라 정합성: 기존 HTTP 기반 인증(JWT) 및 Nginx 리버스 프록시 인프라를 그대로 활용 가능.


***

## 시스템 특징 
본 시스템은 서울시 공공서비스 예약 데이터를 기반으로 사용자의 자연어 질문에 AI가 응답하는 서비스다. Spring Boot가 인증·세션·비즈니스 로직을, FastAPI가 LangGraph 기반 멀티에이전트 오케스트레이션을 담당하는 MSA 구조로 운영된다.
### 고려사항
- **통신 패턴**: 사용자 질문 1건에 대해 에이전트 실행 과정(에이전트 전환, 도구 호출, 토큰 스트리밍)을 실시간 전달하는 단방향 스트리밍 구조다. 응답 수신 중 사용자가 추가 입력을 보내는 양방향 통신은 현재 요구사항에 없다.
- **중간 과정 노출**: AI 서비스 내부에서 여러 에이전트가 순차 동작하며, 각 단계를 프론트엔드에 실시간으로 표시해야 한다.
- **AI 프레임워크 호환**: LangGraph의 `astream_events`가 async generator로 이벤트를 방출하므로, 이를 자연스럽게 스트리밍할 수 있는 프로토콜이 유리하다.
- **인프라 제약**: Nginx 리버스 프록시 사용, 기존 HTTP 기반 인증(JWT) 체계를 유지해야 한다.
- **개발 규모**: 1인 개발, 3개월 MVP 일정으로 운영 복잡도가 낮은 방식을 우선한다.

---
## 검토 대상

### SSE (HTTP Streaming)
SSE는 HTTP 기반의 단방향 스트리밍 프로토콜이다. 클라이언트가 HTTP 요청을 보내면 서버가 `text/event-stream` 형식으로 이벤트를 연속 전송하며, 스트림 종료 시 커넥션이 자동 정리된다.
장점으로는 LangGraph `astream_events`의 async generator를 FastAPI에서 `yield`로 직결하여 별도 변환 없이 스트리밍이 가능하다. 텍스트 프로토콜이라 curl로 직접 디버깅할 수 있고, Nginx 설정(`proxy_buffering off`)만 추가하면 동작한다. 재연결 시 `Last-Event-ID`를 통한 복구가 프로토콜 수준에서 내장되어 있다.
단점으로는 이벤트 스키마가 프로토콜 수준에서 강제되지 않아 양쪽의 런타임 검증(Pydantic, Java record)으로 보완이 필요하다. 단방향 전용이므로 향후 사용자 중간 개입이 필요해지면 별도 채널을 추가해야 한다.

### gRPC Server Streaming
gRPC는 HTTP/2 기반 RPC 프레임워크로, `.proto` 파일에 메시지 타입을 정의하여 protobuf 바이너리로 스트리밍한다.
장점으로는 컴파일 타임 스키마 검증과 protobuf의 약 30% 페이로드 절감, HTTP/2 multiplexing을 제공한다.
단점으로는 *FastAPI(ASGI)와 gRPC 서버가 동일 프로세스에서 공존할 수 없어 별도 서버가 필요*하다. LangGraph의 async generator를 gRPC의 sync generator로 변환하는 브릿지 코드, `.proto` 관리 및 Java/Python 양쪽 stub 빌드 파이프라인이 추가된다. 현재 이벤트 타입 6종, 페이로드 수십~수백 바이트 규모에서 protobuf의 이점은 체감되지 않는다.
### Redis Stream
Redis Stream은 append-only 로그 자료구조로, producer-consumer 패턴의 비동기 메시지 큐다.
장점으로는 서비스 간 완전한 디커플링과 메시지 내구성을 제공하며, consumer group을 통한 수평 확장이 가능하다.
단점으로는 현재 Spring Boot → FastAPI가 1:1 동기적 요청-스트림 관계이므로 큐를 끼울 실익이 없다. correlation ID 관리, consumer group 설정, ACK/dead letter 처리 등 운영 복잡도가 급격히 상승하며, Redis의 장애 영향 범위가 세션/캐시를 넘어 확대된다.
### WebSocket
WebSocket은 HTTP 핸드셰이크 후 TCP 커넥션을 업그레이드하여 상시 양방향(full-duplex) 채널을 유지하는 프로토콜이다.
장점으로는 양방향 통신이 네이티브로 지원되어, 에이전트 실행 중 사용자 중간 개입 시나리오에 적합하다.
단점으로는 현재 통신이 단방향 구조이므로 상시 연결을 유지할 이유가 없다. dead connection 감지를 위한 ping/pong, Nginx `Connection: Upgrade` 설정, HTTP 인증 체계와 다른 토큰 전달 경로, 재연결 시 상태 복원 로직 등 불필요한 운영 복잡도가 추가된다.

---

## 결정

모든 서비스 간 통신에 **SSE (HTTP Streaming)** 를 채택한다.

현재 시스템의 통신 패턴은 단방향 스트리밍이며, LangGraph의 이벤트 방출 구조와 SSE가 네이티브로 호환된다. 나머지 후보들은 각각 명확한 장점이 있으나, 현재 요구사항에서는 도입 비용 대비 실익이 부족하다. gRPC는 서비스 3대 이상 스케일아웃 시, Redis Stream은 비동기 작업 큐 필요 시, WebSocket은 실시간 양방향 개입 필요 시 재검토한다.

| 구간                      | 프로토콜                                | 비고                 |
| ----------------------- | ----------------------------------- | ------------------ |
| Frontend → Spring Boot  | SSE (fetch + ReadableStream)        | POST 지원, JWT 헤더 전송 |
| Spring Boot → FastAPI   | SSE (WebClient → StreamingResponse) | LangGraph 네이티브 호환  |
| Spring Boot → RDB/Redis | JDBC / Lettuce                      | Spring 생태계 표준      |
| FastAPI → VectorDB      | HTTP (Qdrant client)                | Qdrant 공식 클라이언트    |
| FastAPI → LLM           | HTTP (OpenAI-compatible)            | LangChain 표준 인터페이스 |
