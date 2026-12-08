# [Day 27] LG CNS AM Inspire Camp 7기 TIL

작성일: 2026-12-08  
과목: BE

## 오늘 학습한 주제

- Spring Data JPA 페이징(`Pageable`, `Page`, `Slice`)
- 1:N 컬렉션 Fetch Join과 페이징의 메모리 페이징 문제
- `countQuery`와 `default_batch_fetch_size`
- RFC 7519(JWT)와 RFC

## 오늘 배운 것

### Pageable과 Page

페이징은 DB의 `LIMIT`(가져올 건수)과 `OFFSET`(`pageNumber * pageSize`)으로 처리된다. DB마다 문법이 다르지만 JPA Dialect가 대신 처리하므로 `Pageable`만 넘기면 된다.

```java
@GetMapping("/paged")
public ResponseEntity<Page<StudentDTO.Response>> getAllStudentsPaged(
        @PageableDefault(size = 10, sort = "id") Pageable pageable) {
    return ResponseEntity.ok(studentService.getAllStudents(pageable));  // 내부에서 page.map(DTO::fromEntity)
}
```

`?page=0&size=10&sort=name,asc`가 자동으로 바인딩되고, page는 0부터 시작한다. 정렬이 없으면 페이지마다 결과가 흔들리므로 기본 정렬을 둔다.

| 반환 타입 | count 쿼리 | 쓰임 |
| --- | --- | --- |
| `Page` | 실행함 (전체 건수, 페이지 수) | 페이지 번호 UI |
| `Slice` | 실행 안 함 (다음 페이지 유무만) | 무한 스크롤 |
| `List` | 실행 안 함 | 단순 조회 |

### 1:N 컬렉션 Fetch Join과 페이징

ToOne 관계는 Fetch Join + 페이징을 함께 써도 된다. 하지만 `@OneToMany` 컬렉션을 Fetch Join하면 자식 수만큼 행이 늘어 limit으로 자를 수 없으므로, Hibernate가 전체를 읽은 뒤 메모리에서 페이징하고 `HHH90003004` 경고를 남긴다.

| 쿼리 | SQL limit | 결과 |
| --- | --- | --- |
| `LEFT JOIN FETCH` | 없음 (경고) | 맞지만 전체 조회 |
| `LEFT JOIN` | 있음 | 학과 수가 틀림 |
| `LEFT JOIN` + `GROUP BY` 프로젝션 | 있음 | 정상 |

학과 목록에는 학생 수만 필요하므로 `GROUP BY` 프로젝션으로 학과당 1행을 만들었다. 목록에서 자식 목록까지 필요하면 부모만 페이징하고 `default_batch_fetch_size=100`을 설정한다. 그러면 자식을 `IN` 절로 묶어 한 번에 가져와 N+1도 함께 해결된다.

### countQuery

`countQuery`를 생략하면 원본 쿼리에서 FETCH만 떼어낸 count 쿼리가 만들어져 조인과 GROUP BY가 그대로 남는다. 그래서 불필요한 조인이 남는 메서드에만 `countQuery = "SELECT COUNT(d) FROM Department d"`처럼 직접 지정했다. WHERE 조건은 목록 쿼리와 맞춰야 하고, 메모리 페이징 경고와는 관계가 없다.

### RFC 7519와 RFC

RFC 7519는 JWT 표준으로, `Header.Payload.Signature`를 Base64URL로 인코딩한 구조와 `iss`, `sub`, `exp` 같은 클레임을 정의한다. RFC는 IETF가 발행하는 인터넷 표준 문서로, 서로 다른 시스템이 같은 규칙으로 통신하도록 공개 합의를 남기기 위해 만들어졌다.

## 어려웠던 점 & 해결 과정

학과 목록 페이징에 `LEFT JOIN FETCH d.students`를 쓰니 결과는 맞았지만, SQL에 limit 없이 전체를 읽고 있었다. FETCH를 빼자 limit 2가 CS 학과의 조인 행 2개를 가져가 학과가 1개만 나왔다. 학생 수만 필요했으므로 `LEFT JOIN` + `GROUP BY` 프로젝션으로 바꿔 해결했다.
