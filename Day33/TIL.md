# TIL - 2026.12.17 (미니프로젝트 Day 3)

테스트용 컨트롤러에서만 돌던 Tool들을 **실제 AI 챗봇 API에 연결**했고, RAG 팀원이 만든 공고 검색·추천을 Tool로 감싸서 챗봇이 쓸 수 있게 했다. 오후에는 경쟁 분석에 **자격증 통계**를 추가했다.

##  오늘 한 일

### 1. AI 챗봇 API (`POST /api/ai/chat`)
- `ToolTestController`를 지우고 `AiChatController` + `AiChatService`로 정식 API를 만들었다
- 역할별 ChatClient 분리는 그대로 유지
  - 구직자: `ResumeTools` + `JobSearchTools`
  - 채용담당자: `TalentSearchTools`
- `ChatRequest` 검증: 질문은 비어 있으면 안 되고 500자 이내, `conversationId`는 UUID 형식만 허용
- 응답에 답변 텍스트와 함께 **챗봇이 찾은 공고 목록(`jobPostings`)** 을 같이 내려줘서, 프론트에서 공고 카드로 바로 보여줄 수 있게 했다

### 2. 공고 검색·추천 Tool (`JobSearchTools`)
- `searchJobPostings`: 자연어 질문으로 공고 검색 (지역, 직무, 경력 조건은 선택). RAG로 후보 20개를 찾은 뒤 **모집 중인 공고만** 최대 5개 반환
- `recommendJobsForMe`: 내 이력서 기반 맞춤 공고 추천 (RAG 팀원의 `recommend()` 재사용). 이력서가 없으면 등록하라고 안내
- Tool이 찾은 공고는 `ToolContext`에 담아 두었다가 서비스에서 꺼내 응답에 붙였다 (중복 공고 제거)
- 서버 시작할 때 채용공고를 벡터 DB에 자동으로 넣는 `JobVectorIngestRunner` 추가

### 3. 경쟁 분석 개선
- 다른 지원자의 **자격증 보유 비율 Top 5**와 **내게 없는 자격증**을 추가했다 (한 사람이 같은 자격증을 여러 번 적어도 1번만 셈)
- 다른 지원자가 3명 미만이라 통계를 숨길 때, 전체 지원자 수와 본인 지원 여부는 실제 값으로 알려 주게 바꿨다
- 숨길 통계 필드는 0이나 빈 목록 대신 `null`로 두고 `@JsonInclude(NON_NULL)`로 JSON에서 아예 뺐다

### 4. 테스트
- `AiChatControllerTest`, `JobSearchToolsTest`, `ResumeToolsTest` 작성

##  배운 점

오늘 제일 기억에 남는 건 LLM이 숫자 0을 진짜 사실로 받아들인다는 거였다. 통계를 숨길 때 필드를 0이나 빈 목록으로 채워서 넘겼더니, LLM이 "평균 경력 0년, 부족한 기술 없음"이라고 그럴듯하게 답해 버렸다. 사람한테는 "없음"이 당연히 "모름"으로 읽히는데 LLM은 그렇지 않았다. LLM한테 주는 데이터는 "없는 값"과 "0인 값"을 확실히 구분해야 한다. 그리고 RAG 쪽 기능을 내가 새로 만들지 않고 팀원 코드를 Tool로 감싸기만 했는데도 챗봇이 공고 검색과 추천을 할 수 있게 됐다. 
