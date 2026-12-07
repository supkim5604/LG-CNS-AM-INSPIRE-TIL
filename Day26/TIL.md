# [Day 26] LG CNS AM Inspire Camp 7기 TIL

작성일: 2026-12-07  
과목: BE

## 오늘 학습한 주제

- Student와 Department의 1:N 연관관계 구현
- 프로젝션 인터페이스(`DepartmentSummary`)로 학과별 학생 수 조회
- Department의 Entity, Repository, Service, Controller 작성
- 계층별 테스트(`@DataJpaTest`, `@SpringBootTest`, `@WebMvcTest`)

## 오늘 배운 것

### 1:N 연관관계와 조회

외래키는 N 쪽인 `Student`가 가지므로 `Student`가 연관관계의 주인이다. `Department.students`에는 `mappedBy`를 붙여 읽기 전용으로 둔다.

```java
// Student (N, 주인)
@ManyToOne(fetch = FetchType.LAZY)
@JoinColumn(name = "department_id")
private Department department;

// Department (1)
@OneToMany(mappedBy = "department", fetch = FetchType.LAZY)
@Builder.Default
private List<Student> students = new ArrayList<>();
```

`@Builder.Default`를 빠뜨리면 빌더로 만들 때 `new ArrayList<>()` 초기값이 무시되어 `students`가 `null`이 된다. 양방향이므로 `student.setDepartment(department)`로 외래키를 저장하고, 같은 트랜잭션에서 반대쪽을 읽으려면 `department.getStudents().add(student)`도 해 준다.

조회는 용도에 따라 나눴다. 학과 목록은 학생 수만 필요하므로 `findAllSummaries()` 프로젝션으로 `COUNT(s)`만 가져오고, 학과 상세는 `LEFT JOIN FETCH d.students s LEFT JOIN FETCH s.studentDetail`로 학생과 상세정보를 한 번에 가져온다. 학과 4개, 학생 8명 기준으로 학과 목록 조회가 SQL 10번에서 1번으로 줄었다.

### Department 계층 구현

| 계층 | 핵심 |
| --- | --- |
| Repository | `findByCode`, `existsByCode/Name`, 프로젝션 `findAllSummaries`, Fetch Join `findByIdWithStudents` |
| Service | 클래스에 `@Transactional(readOnly = true)`, 쓰기 메서드에만 `@Transactional`. 코드와 이름 중복 검사, 학생이 있는 학과는 삭제 금지 |
| Controller | `GET /api/departments`, `/{id}`, `/code/{code}`, `/{id}/students`, `POST`(201), `PUT`(200), `DELETE`(204) |
| DTO | `Request`(`@NotBlank`, `@Size`), `Response`(학생 목록 포함), `SimpleResponse`(`fromEntity`, `fromSummary`) |

`SimpleResponse`에는 `@JsonInclude(JsonInclude.Include.NON_NULL)`을 붙여 값이 `null`인 필드를 JSON에서 뺐다. 그래서 학생 응답 안에서는 `studentCount` 없이, 학과 목록에서는 `studentCount`와 함께 같은 DTO를 쓸 수 있다.

### 계층별 테스트

| 테스트 | 어노테이션 | 범위와 포인트 |
| --- | --- | --- |
| Repository | `@DataJpaTest` | JPA 관련 Bean만 띄운다. `TestEntityManager`로 데이터를 넣고 `flush()`, `clear()` 후 조회해야 실제 SELECT를 검증할 수 있다. 테스트 후 자동 롤백된다. |
| Service | `@SpringBootTest` + `@Transactional` | 전체 컨텍스트와 H2로 실제 Repository를 사용하는 통합 테스트다. `@BeforeEach`에서 FK 역순으로 초기 데이터를 지운다. |
| Controller | `@WebMvcTest(DepartmentController.class)` | 웹 계층만 띄운다. Service는 `@MockitoBean`으로 대신하고, `MockMvc`로 요청해 `status()`와 `jsonPath()`를 검증한다. |

```java
// Given
given(departmentService.getAllDepartments()).willReturn(List.of(...));
// When
mockMvc.perform(get("/api/departments"))
// Then
       .andExpect(status().isOk())
       .andExpect(jsonPath("$", hasSize(2)));
```

테스트는 Given(준비), When(실행), Then(검증) 순서로 작성했다. 검증하려는 계층에 맞는 테스트 슬라이스를 고르면 필요한 Bean만 올라가서 테스트가 빠르고, 무엇을 검증하는지도 분명해진다.
