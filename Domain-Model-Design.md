<!-- obsidian --><h1 data-heading="도메인 모델 / 애그리거트 다이어그램">도메인 모델 / 애그리거트 다이어그램</h1>
<blockquote>
<p><strong>대상:</strong> on-seoul 전체 (API Service + AI Service)<br>
<strong>작성일:</strong> 2026-04-25</p>
</blockquote>
<hr>
<h2 data-heading="1. 바운디드 컨텍스트 개요">1. 바운디드 컨텍스트 개요</h2>
<p>on-seoul은 다섯 개의 바운디드 컨텍스트로 구성된다.</p>

컨텍스트 | 서비스 | 핵심 모델
-- | -- | --
인증 (Auth) | on-seoul-api | User
수집 (Collection) | on-seoul-api | ApiSourceCatalog, PublicServiceReservation, CollectionHistory
채팅 (Chat) | on-seoul-api | ChatRoom, ChatMessage
알림 (Notification) | on-seoul-api | NotificationSubscription, DeviceToken, NotificationTemplate, NotificationDispatch
AI 에이전트 (AI Agent) | on-seoul-agent (외부, on_ai DB) | AgentState, SearchResult, ChatAgentTrace


<blockquote>
<p><strong>원칙:</strong> 바운디드 컨텍스트 경계를 넘는 참조는 반드시 ID(또는 자연키)로만 한다. 객체 그래프를 경계 밖으로 노출하지 않는다.</p>
</blockquote>