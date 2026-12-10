# [Day 28] LG CNS AM Inspire Camp 7기 TIL

작성일: 2026-12-10  
과목: BE

## 오늘 학습한 주제

- Spring AI `ChatClient`로 LLM 호출하기(일반 호출, 스트리밍)
- 저수준 `ChatModel` 직접 호출과 `ChatResponse`
- 실전 챗봇의 세 가지 요소: 구조화 응답, 대화 기억, 스트리밍

## 오늘 배운 것

### ChatClient 첫 호출

`ChatClient`는 Spring이 자동으로 만들어 둔 `ChatClient.Builder` Bean을 주입받아 `build()`해서 사용한다. 호출은 `prompt()` → `user()` → `call()` 또는 `stream()` → `content()` 순서로 이어진다.

```java
String answer = chatClient.prompt()
        .system("항상 한국어로 답변해")
        .user(message)
        .call()
        .content();
```

- `.system()`으로 응답 언어 같은 기본 지시를 고정한다.
- `/api/chat`은 `call()`로 응답이 다 만들어진 뒤 한 번에 받고, `/api/stream`은 `stream()`으로 `Flux`를 받아 SSE로 조금씩 내려보낸다. `chat-stream.html`에서 두 방식을 비교했다.
- 모델 옵션은 `application.properties`에 두고, API Key는 환경 변수 `OPENAI_API_KEY`로 관리한다. 401은 Key 오류, 429는 크레딧이나 호출 한도 초과다.

### ChatModel 직접 호출

`ChatModel`은 모델을 직접 다루는 저수준 계층이고, `ChatClient`는 그 위의 애플리케이션 계층이다. `Prompt`를 만들어 `chatModel.call()`에 넘기면 `ChatResponse`가 돌아오고, 여기서 텍스트를 꺼낸다. `ChatResponse`에는 토큰 사용량 같은 메타데이터도 들어 있다.

실서비스에서는 POST + JSON으로 요청을 받는다. GET은 실습할 때 편하지만 URL 길이 제한이 있고 요청 내용이 로그에 남는다.

### 실전 챗봇 3요소

| 요소 | 핵심 |
| --- | --- |
| 구조화 응답 | `.entity(Movie.class)`가 JSON 스키마 지시와 파싱을 자동으로 처리한다(내부에서 `BeanOutputConverter` 동작). 목록은 `ParameterizedTypeReference`로 받는다. |
| 대화 기억 | LLM은 이전 대화를 기억하지 못한다(Stateless). `ChatMemory`와 `MessageChatMemoryAdvisor`가 지난 대화를 자동으로 넣어 주고, 대화는 `conversationId`로 구분한다. |
| 스트리밍 | 스트리밍에서도 대화 기억이 유지된다. 체감 속도는 첫 토큰이 도착하는 시간(TTFT)이 좌우한다. |

```java
Movie movie = chatClient.prompt()
        .user("추천 영화 한 편을 알려줘")
        .call()
        .entity(Movie.class);
```

응답을 문자열로 받아 직접 파싱하면 LLM이 붙이는 코드펜스(` ```json `) 때문에 파싱이 실패할 수 있어 조심해야 한다. 대화 기억은 기억하는 메시지 수(윈도우)가 클수록 매 요청에 보내는 토큰이 늘어나 비용이 커진다.
