# LG CNS AM Inspire Camp 7기 TIL

작성일: 2026-12-11  
과목: BE

## 오늘 학습한 주제

- 원하는 답을 얻기 위해 프롬프트를 쓰는 방법
- 문서를 찾아보고 답하게 하는 RAG의 흐름
- pgvector와 `QuestionAnswerAdvisor`로 RAG API 만들기

## 오늘 배운 것

### 프롬프트 작성하기

"이 기사 요약해줘"라고만 하면 답의 길이와 모양이 매번 달라질 수 있다. 역할, 형식, 제약, 톤을 적어 주면 원하는 답에 가까워진다. 여기에 아래 방법을 더할 수 있다.

| 방법 | 하는 일 |
| --- | --- |
| system / user 분리 | 지켜야 할 규칙은 system에, 질문은 user에 넣는다. |
| `PromptTemplate` | `.st` 파일에 적어 둔 `{service}` 같은 자리에 값을 넣는다. |
| Few-shot | 정답 예시를 먼저 보여줘서 답의 형식을 맞춘다. |
| Chain-of-Thought | 단계별로 검토하게 해서 풀이 과정을 볼 수 있다. |
| 프롬프트 인젝션 방어 | 입력 검사, system 규칙, 출력 검사로 "이전 지시 무시해" 같은 공격을 막는다. |

### RAG의 흐름

프롬프트를 잘 써도 LLM은 우리 회사 규정을 모른다. **RAG**는 질문과 관련된 문서를 찾아 질문과 함께 LLM에 넘기는 방식이다. 책을 펴 놓고 보는 시험과 비슷하다.

```text
저장할 때: 문서 → 청킹 → 임베딩 → Vector Store에 저장
질문할 때: 질문 → 임베딩 → 비슷한 청크 검색 → 질문과 함께 LLM에 전달 → 답변
```

- **청킹**은 긴 문서를 작은 조각(청크)으로 자르는 일이다. 너무 작으면 문장이 중간에 끊기고, 너무 크면 관련 없는 내용이 섞인다.
- **임베딩**은 글의 뜻을 숫자 배열로 바꾸는 일이다. "고양이"와 "강아지"처럼 뜻이 가까우면 숫자도 비슷하다.
- **Vector Store**는 이 숫자들을 저장하고 질문과 비슷한 청크를 찾아준다.

### QuestionAnswerAdvisor로 RAG 만들기

chap04의 `MiniRagDemo`에서는 검색하고, 찾은 청크를 프롬프트에 넣고, 답변을 받는 과정을 직접 작성했다. chap05의 `RagService`에서는 이 과정을 `QuestionAnswerAdvisor`가 대신한다. 아래는 일부를 생략한 코드다.

```java
this.ragChatClient = builder.clone()
        .defaultSystem(RAG_SYSTEM_PROMPT)
        .defaultAdvisors(
                QuestionAnswerAdvisor.builder(vectorStore)
                        .searchRequest(SearchRequest.builder().topK(defaultTopK).build())
                        .build())
        .build();

public String ask(String q) {
    return ragChatClient.prompt().user(q).call().content();
}
```

`topK`는 비슷한 청크를 몇 개까지 가져올지 정한다. 실습에서는 `rag.top-k=4`로 설정했다.

저장소도 메모리를 쓰는 `SimpleVectorStore`에서 PostgreSQL 기반의 pgvector로 바뀌었다. 그래서 앱을 다시 시작해도 저장한 문서가 남아 있다. 둘 다 `VectorStore` 인터페이스로 사용할 수 있다.

| API | 하는 일 |
| --- | --- |
| `POST /api/rag/ingest` | 인사규정 문서 저장 |
| `POST /api/rag/ingest-pdf` | 계약서 PDF 저장 |
| `GET /api/rag/search` | LLM을 호출하지 않고 검색 결과만 확인 |
| `GET /api/rag/ask` | RAG로 답변 |
| `GET /api/rag/ask-norag` | RAG 없이 답변 (비교용) |


## 추가 정리: Docker 이미지를 사용한다는 것

Docker 이미지를 사용한다는 것은 **프로그램과 실행에 필요한 환경을 미리 묶어 둔 것을 가져와 그대로 실행한다**는 뜻이다. chap05에서 쓰는 pgvector는 PostgreSQL에 벡터 검색 기능을 더한 확장이다. 원래는 PostgreSQL을 설치하고 pgvector도 따로 설치해야 하지만, 둘 다 들어 있는 이미지를 쓰면 내 컴퓨터에 직접 설치하지 않아도 된다.

```yaml
services:
  pgvector:
    image: pgvector/pgvector:pg16
    ports:
      - "5432:5432"
    volumes:
      - pgdata:/var/lib/postgresql/data
```

위 코드는 `docker-compose.yml`의 일부다.

| 용어 | 의미 | 실습에서는 |
| --- | --- | --- |
| 이미지 | 실행에 필요한 것을 담은 틀 | `pgvector/pgvector:pg16` (PostgreSQL 16 + pgvector) |
| 컨테이너 | 이미지를 실행한 것 | `rag-pgvector` |
| 포트 연결 | 내 컴퓨터에서 컨테이너로 들어가는 통로 | `localhost:5432`로 DB에 접속 |
| 볼륨 | 데이터를 컨테이너 밖에 따로 보관하는 곳 | `pgdata`에 DB 데이터를 저장 |

Java로 비유하면 이미지는 클래스, 컨테이너는 그 클래스로 만든 객체와 비슷하다. 이미지 하나로 컨테이너를 여러 개 만들 수 있다.

이미지를 쓰면 좋은 점은 세 가지다.

- 설치 과정이 간단해진다.
- 같은 이미지를 쓰면 팀원 모두 거의 같은 환경에서 실행할 수 있다.
- 컨테이너를 지워도 볼륨을 남겨 두면 데이터는 유지된다. 단, `docker compose down -v`는 볼륨까지 지운다.
