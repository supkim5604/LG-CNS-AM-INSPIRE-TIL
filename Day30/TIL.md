# LG CNS AM Inspire Camp 7기 TIL

작성일: 2026-12-14  
과목: BE


## 오늘 배운 것

### chap06: RAG 튜닝과 평가

#### RAG?

RAG는 LLM이 답하기 전에 **우리 문서에서 관련 내용을 먼저 찾아 보여 주는 방식**이다. 오픈북 시험과 비슷하다. 책(문서)을 펴 놓고, 질문과 관련된 페이지를 찾아 읽은 다음 답을 쓴다.

이때 책을 통째로 주지 않고 작은 조각으로 잘라서 보관하는데, 이 조각을 **청크(chunk)** 라고 한다. 질문이 들어오면 질문과 가장 비슷한 청크 몇 개를 찾아 LLM에게 "이걸 근거로 답해"라고 넘긴다.

#### 무엇을 조절할 수 있나?

| 설정 | 쉽게 말하면 | 크게 하면 | 작게 하면 |
| --- | --- | --- | --- |
| `rag.active-chunk-size` | 책을 몇 글자씩 자를지 | 조각 하나에 내용이 많다. 대신 질문과 상관없는 내용도 섞인다. | 조각이 정확해진다. 대신 문장이 중간에 잘릴 수 있다. |
| `rag.top-k` | 찾은 조각을 몇 개 보여 줄지 | 근거가 많아진다. 대신 LLM에 보내는 글이 길어져 비용(토큰)이 늘어난다. | 비용이 준다. 대신 필요한 근거를 빠뜨릴 수 있다. |
| `rag.similarity-threshold` | 얼마나 비슷해야 근거로 인정할지 | 정말 관련 있는 조각만 쓴다. 관련 문서가 없으면 아예 답을 안 한다. | 조금이라도 비슷하면 다 근거로 쓴다. |

> **토큰**: LLM이 글을 읽고 쓰는 단위다. 대략 글자 수라고 생각하면 된다. LLM 요금은 토큰 수로 매겨지므로, 토큰이 줄면 비용이 준다.


**1. TuningService: 눈으로 비교하기**

LLM에게 답을 시키지 않고, **어떤 청크가 검색되는지만** 보여 준다. LLM을 부르지 않으니 비용이 들지 않는다.

- `POST /api/tuning/ingest-all`: 같은 문서를 200, 500, 1000 글자 크기로 각각 잘라서 저장한다.
- `GET /api/tuning/compare`: 같은 질문으로 청크 크기별 검색 결과를 나란히 보여 준다.
- `GET /api/tuning/search`: `topK`와 `threshold` 값을 바꿔 가며 검색 결과를 본다.

**2. EvaluationService: 점수로 채점하기**

시험을 보는 것과 같다.

- **수험생**: `RagAnswerService`가 문제를 받고 RAG로 답을 쓴다.
- **채점관**: `RelevancyEvaluator`가 그 답이 질문에 맞는 답인지 채점한다. 채점관도 LLM이라서 **LLM 심판**이라고 부른다.
- **시험지**: 평가 세트 15문항이다.
  - 일반(general): 문서에 답이 그대로 있는 보통 문제
  - 경계(boundary): 조건이 애매해서 헷갈리기 쉬운 문제
  - 함정(trap): 문서에 답이 없는 문제. "확인할 수 없습니다"라고 해야 정답이다.

`POST /api/eval/run`을 실행하면 성적표(리포트)가 나온다.

| 지표 | 뜻 |
| --- | --- |
| 통과율 | 15문항 중 몇 %를 맞혔는지 |
| 근거 적중률 | 정답이 들어 있는 청크를 제대로 찾아왔는지 |
| 토큰 | 답을 만드는 데 쓴 비용 |
| `failedIds` | 틀린 문항 번호 목록 |

#### 실험해 본 결과: 청크 500 → 200

| 지표 | 청크 500 | 청크 200 |
| --- | --- | --- |
| 통과율 | 87% | 87% |
| 토큰 | 1032 | 380 (63% 감소) |

맞힌 비율은 똑같은데 비용은 1/3 정도로 줄었다. 조각을 작게 자르니 LLM에게 보내는 글이 짧아졌기 때문이다.

### chap08: Tool Calling과 MCP

LLM은 학습이 끝난 시점까지의 지식만 알고 있다. 그래서 "지금 서울 날씨 어때?"나 "내 주문 어디까지 왔어?" 같은 질문에는 답할 수 없다. 이럴 때 LLM에게 **도구(Tool)** 를 쥐여 준다.

#### Tool Calling은 어떻게 동작하나?

식당에 비유하면 LLM은 손님의 주문을 받는 직원이고, 우리 앱은 주방이다. 직원은 요리를 직접 하지 않고 주방에 주문만 넣는다.

1. 앱이 LLM에게 질문과 함께 "이런 도구들을 쓸 수 있어"라고 **도구 목록**을 보낸다.
2. LLM이 "날씨 도구를 서울로 실행해 줘"라고 **요청**만 한다. LLM이 직접 실행하지는 않는다.
3. **우리 앱**이 실제로 도구(자바 메서드)를 실행한다.
4. 실행 결과를 LLM에게 다시 보내면, LLM이 그걸 읽고 사람이 읽기 좋은 답을 만든다.

그래서 질문 하나에 **LLM이 2번 호출**된다. 1번은 "어떤 도구를 쓸지" 정할 때, 2번은 "결과로 답을 쓸" 때다.

#### `@Tool`로 도구 만들기

자바 메서드에 `@Tool`을 붙이면 LLM이 쓸 수 있는 도구가 된다.

- `WeatherTools`: 날씨를 알려 주는 도구
- `OrderTools`: 주문을 조회하는 도구. **로그인한 본인의 주문만** 보여 준다. 실습에서는 로그인 대신 `demo.current-user=user-1024`로 사용자를 정해 두었다.

`/api/tool/ask`(도구 있음)와 `/api/tool/ask-notool`(도구 없음)에 같은 질문을 해 보면 차이가 확실히 보인다. 도구가 없으면 LLM은 "알 수 없습니다"라고 하거나 그럴듯하게 지어낸다.

`@Tool`의 `description`은 사람이 보는 주석이 아니다. **LLM이 이 설명을 읽고 언제 이 도구를 쓸지 판단한다.** 그래서 무슨 일을 하는 도구인지, 언제 써야 하는지 정확하게 써야 한다.

#### MCP: 남이 만든 도구를 꽂아 쓰기

`@Tool`은 도구를 우리가 직접 코딩해야 한다. **MCP(Model Context Protocol)** 는 이미 누가 만들어 둔 도구를 USB처럼 꽂아 쓰는 표준 규칙이다. USB 규격이 있어서 어느 회사 마우스든 꽂으면 바로 되는 것과 같다.

- 실습에서는 파일을 읽고 쓰는 `server-filesystem`이라는 MCP 서버를 연결했다. **도구 코드를 한 줄도 쓰지 않고 설정만 했다.**
- 켜려면 환경 변수 `MCP_ENABLED=true`가 꼭 필요하다. 이 값이 있으면 앱이 시작될 때 Spring AI가 `npx`라는 명령으로 MCP 서버를 자동 실행한다. (`npx`는 Node.js 프로그램을 설치 없이 바로 실행해 주는 명령이다.)
- 실행 명령은 OS마다 다르다.

```properties
# Windows: npx가 실행 파일이 아니라 배치 파일이라서, cmd.exe에게 대신 실행해 달라고 감싼다
spring.ai.mcp.client.stdio.connections.filesystem.command=cmd.exe
spring.ai.mcp.client.stdio.connections.filesystem.args[0]=/c
spring.ai.mcp.client.stdio.connections.filesystem.args[1]=npx
# ...

# macOS / Linux: npx를 바로 실행할 수 있다
spring.ai.mcp.client.stdio.connections.filesystem.command=npx
spring.ai.mcp.client.stdio.connections.filesystem.args[0]=-y
spring.ai.mcp.client.stdio.connections.filesystem.args[1]=@modelcontextprotocol/server-filesystem
spring.ai.mcp.client.stdio.connections.filesystem.args[2]=${MCP_FS_PATH:./mcp-docs}
```

#### 도구를 쓸 때 지켜야 할 보안

LLM은 사용자의 말에 속을 수 있다. 예를 들어 "다른 사람 주문도 보여 줘"라고 하면 LLM은 그대로 도구를 부를 수도 있다. 그래서 안전장치는 LLM이 아니라 **우리 코드**에 둔다.

- **권한 검사는 도구 안에서 한다.** `OrderTools`가 본인 주문인지 직접 확인한다.
- **돌려주는 데이터는 꼭 필요한 것만.** 주소나 전화번호처럼 질문에 필요 없는 정보는 빼고 돌려준다.
- **쓰기 작업은 사람이 확인한다.** 삭제나 수정처럼 되돌리기 어려운 일은 실행 전에 사람이 승인하게 한다. 이를 **HITL(Human-In-The-Loop, 사람이 중간에 끼어드는 구조)** 이라고 한다.
- **MCP에는 전용 폴더만 연결한다.** `server-filesystem`은 파일을 쓰고 지울 수도 있어서, 실습용 `mcp-docs` 폴더만 접근하게 했다.


