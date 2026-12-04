# [Day 25] LG CNS AM Inspire Camp 7기 TIL

작성일: 2026-12-04  
과목: BE

## 오늘 학습한 주제

- JPA 1:1, 1:N 연관관계와 연관관계의 주인
- 지연 로딩(LAZY)과 N+1 문제, Fetch Join
- 인터페이스 기반 프로젝션으로 집계 조회

## 오늘 배운 것

### 연관관계의 주인

`Student - StudentDetail`(1:1)과 `Department - Student`(1:N)를 매핑했다. 외래키를 가진 쪽이 연관관계의 주인이고, 1:N에서는 항상 N 쪽이 주인이다.

| 관계 | 주인 (`@JoinColumn`) | 주인 아님 (`mappedBy`) |
| --- | --- | --- |
| 1:1 | `StudentDetail.student` (`@OneToOne`) | `Student.studentDetail` |
| N:1 / 1:N | `Student.department` (`@ManyToOne`) | `Department.students` (`@OneToMany`) |

`mappedBy`에는 컬럼명이 아니라 상대 엔티티의 필드명을 적는다. 주인 쪽에 값을 넣어야 외래키가 저장되고, 주인이 아닌 쪽에만 넣으면 외래키가 저장되지 않는다.

### LAZY와 N+1 문제

`@OneToOne`과 `@ManyToOne`은 기본값이 EAGER라서 `fetch = FetchType.LAZY`를 직접 지정한다. 다만 `mappedBy` 쪽인 `Student.studentDetail`은 외래키가 없어 상세정보가 있는지 조회해 봐야 알기 때문에 LAZY가 동작하지 않는다.

그래서 `findAll()`로 학생 목록을 조회하면 학생 수만큼 `student_details` 조회가 추가되는 N+1 문제가 생긴다. 해결 방법은 EAGER가 아니라 Fetch Join이다.

```java
@Query("SELECT s FROM Student s "
        + "LEFT JOIN FETCH s.studentDetail "
        + "LEFT JOIN FETCH s.department")
List<Student> findAllWithDetails();
```

`JOIN FETCH`는 내부 조인이라 상세정보가 없는 학생은 결과에서 빠지고 404가 났다. `LEFT JOIN FETCH`로 바꾸자 해당 학생도 `detail: null`로 조회됐다. 학생 8명, 학과 4개 기준으로 모든 조회 API의 쿼리가 1~2번으로 줄었다.

### 프로젝션으로 학생 수 집계하기

학과 목록에 학생 수만 필요한데 `findAll()` 후 `getStudents().size()`를 쓰면 학생과 상세정보까지 모두 읽어 SQL이 10번 실행됐다. 필요한 값만 조회하는 인터페이스 프로젝션으로 바꿔 1번으로 줄였다.

```java
public interface DepartmentSummary {
    Long getId();
    String getName();
    String getCode();
    Long getStudentCount();
}

@Query("SELECT d.id AS id, d.name AS name, d.code AS code, COUNT(s) AS studentCount "
        + "FROM Department d LEFT JOIN d.students s "
        + "GROUP BY d.id, d.name, d.code ORDER BY d.id")
List<DepartmentSummary> findAllSummaries();
```

JPQL의 `AS` 별칭과 getter 이름이 일치해야 값이 채워진다. 프로젝션 결과는 엔티티가 아니므로 조회 전용이다.

## 어려웠던 점 & 해결 과정

상세정보 없이 등록한 학생에게 상세정보를 추가하면 500 오류(`NULL not allowed`)가 났다. 빈 `StudentDetail`을 먼저 연결한 뒤 `existsByEmail()`로 중복 검사를 했는데, 조회 쿼리 전에 flush가 일어나 값이 비어 있는 상태로 INSERT된 것이다. 중복 검사를 먼저 하고 그 뒤에 연결하도록 순서를 바꿔 해결했다.
