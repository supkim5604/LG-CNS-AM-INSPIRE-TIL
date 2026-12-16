# TIL - 2026.12.16 (미니프로젝트 Day 2)

어제 가짜 데이터(Map)로 만들었던 AI Tool을 **실제 DB와 로그인 사용자에 연결**하고, **역할(구직자/채용담당자)별 권한 검증**과 **채용담당자용 인재 검색 Tool**을 추가했다.

##  오늘 한 일

### 1. 이력서 Tool → 실제 DB + 로그인 사용자 연동
- `CurrentUserProvider`의 하드코딩된 `DEMO_MEMBER_ID = 1L` 제거 → `SecurityUtil.getCurrentMemberId()`로 JWT 인증된 사용자 ID 사용
- `getMyResumes()` → `getMyResume()` (1인 1이력서 구조에 맞춤), `ResumeRepository.findByMemberId()`로 조회
- `MyResumeSummary`에 정적 팩토리 추가
  - `from(Resume)`: 엔티티 → DTO 변환 (`CareerType.NEW` → "신입", 콤마 구분 skills 문자열 → `List<String>`)
  - `notFound()` / `denied(msg)`: 데이터가 없거나 권한이 없을 때 `message` 필드로 안내

### 2. 역할별 권한 검증 (2중 방어)
- **1차 방어 – Tool 노출 분리**: `ToolTestController`에서 `ChatClient`를 역할별로 따로 생성
  - 구직자 → `seekerClient` (`ResumeTools` + `tool-system.st`)
  - 채용담당자 → `recruiterClient` (`TalentSearchTools` + `recruiter-system.st`)
  - LLM은 자기 역할의 Tool만 볼 수 있다
- **2차 방어 – Tool 내부 검증**: 각 Tool 메서드 시작 부분에서 `currentUserProvider.is(Role.SEEKER / RECRUITER)` 확인, 아니면 거절 메시지 반환
- `CurrentUserProvider.currentRole()`: `SecurityContextHolder`의 authorities에서 `ROLE_` 접두사를 떼어 `Role` enum으로 변환

### 3. 채용담당자용 인재 검색 Tool (`TalentSearchTools.searchTalents`)
- 조건(모두 선택): 보유 기술, 최소 경력 연수, 이력서 제목 키워드
- 검색 담당 팀원의 `ResumeSearchRepository.searchPublicResumes()`를 재사용 → **공개 이력서만** 조회
- 결과 최대 10건 (토큰 비용 + 개인정보 노출 범위 제한), 경력 내림차순
- `TalentSummary`는 **반환 데이터 최소화**: 이름 마스킹(`김영섭` → `김**`), 이메일·자소서·희망연봉·포트폴리오 URL 제외

### 4. 지원 조회·경쟁 분석 Tool → 실제 DB 연동
- 남아있던 가짜 데이터 `APPLIED_DB`, `APPLICANTS_DB` 제거
- `ApplicationRepository.findMyApplications()` / `findApplicantsWithResume()`로 교체
- `MyAppliedPosting.from(Application)` 팩토리 추가
- 공통 로직은 `findMyApplied()`, `findApplicants()` private 메서드로 추출 → 기존 "본인 지원 목록 안에서만 찾기" 구조는 그대로 유지

### 5. 시스템 프롬프트 보강
- `recruiter-system.st` 신규: 인재 검색 전용 역할, 개인정보 미제공, 구직자 기능 요청 시 "구직자 전용 기능입니다." 안내
- 공통 규칙 추가: **도구 결과에 `message`가 있으면 그대로 전달**
- 구직자 프롬프트: 다른 회원 정보 요청 시 "조회할 수 없다"고 먼저 안내

##  배운 점

-권한은 두 겹으로 막아야 한다는 걸 배웠다. Tool을 역할별 ChatClient에 나눠 등록하면 LLM에게 아예 보이지 않게 할 수 있지만, 설정을 한 번만 잘못해도 뚫린다. 그래서 Tool 코드 안에서도 역할을 다시 확인해, 실행되더라도 막히게 했다.
거절이나 빈 결과는 예외를 던지는 대신 DTO의 message로 돌려줬다. 예외를 던지면 LLM이 엉뚱하게 둘러대기 쉬운데, 안내 문구를 주고 프롬프트에서 "그대로 전달"하게 하니 응답이 일관되게 나오는 것을 확인했다.
