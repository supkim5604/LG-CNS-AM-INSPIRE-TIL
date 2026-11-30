# [Day 22] LG CNS AM Inspire Camp 7기 TIL

작성일: 2026-11-30  
과목: BE

## 오늘 학습한 주제

- API와 REST의 개념, REST가 필요한 이유
- REST의 구성 요소(URL + HTTP Method)와 제약조건
- Spring Boot Web MVC의 예외처리(`@ExceptionHandler`, `@ControllerAdvice`)

## 오늘 배운 것

### API

API(Application Programming Interface)는 응용 프로그램끼리 데이터를 주고받는 방법이다. 어떤 서비스가 데이터를 공유할 때 어떤 방식으로 요청해야 하고 어떤 데이터를 돌려받을 수 있는지 정한 규격을 API라고 한다.

### REST

REST(REpresentational State Transfer)는 Roy Fielding이 웹의 장점을 최대한 활용할 수 있는 아키텍처로 소개한 개념이다. REST는 HTTP 프로토콜을 원래 의도에 맞게 사용하도록 API를 설계하게 한다.

REST가 필요한 이유는 두 가지다.

1. **분산 시스템**: 거대한 애플리케이션을 모듈이나 기능별로 나눌 수 있다. RESTful API로 서비스하면 다른 모듈이나 애플리케이션이 그 API를 통해 서로 통신할 수 있다.
2. **웹 브라우저 이외의 클라이언트**: 서버가 HTML이나 이미지 대신 데이터만 보내면 웹, 모바일 앱 같은 여러 클라이언트가 같은 데이터를 사용할 수 있다. 서버는 요청받은 데이터만 보내면 되므로 가벼워지고 유지보수하기도 쉬워진다.

### REST의 구성 요소

REST API는 **HTTP URL(자원)**과 **HTTP Method(행위)**로 구성된다. URL은 자원을 표현하므로 동사보다 명사를 사용하고, 그 자원에 무엇을 할지는 HTTP Method로 표현한다.

| HTTP Method | 행위 |
| --- | --- |
| `GET` | 조회 |
| `POST` | 등록 |
| `PUT` | 전체 수정 |
| `PATCH` | 부분 수정 |
| `DELETE` | 삭제 |

예를 들어 사용자 자원을 다룬다면 `/users` 같은 명사형 URL 하나에 Method만 바꾸어 행위를 구분한다. `/getUsers`, `/deleteUser`처럼 URL에 동사를 넣지 않는다.

| 요청 | 의미 |
| --- | --- |
| `GET /users` | 사용자 목록 조회 |
| `GET /users/1` | 1번 사용자 조회 |
| `POST /users` | 사용자 등록 |
| `PUT /users/1` | 1번 사용자 전체 수정 |
| `PATCH /users/1` | 1번 사용자 일부 수정 |
| `DELETE /users/1` | 1번 사용자 삭제 |

### REST 제약조건

1. **Client/Server 구조**: 클라이언트와 서버가 서로 독립적이어서 각각 따로 발전할 수 있다.
2. **Stateless(무상태)**: 서버가 클라이언트의 세션이나 쿠키 같은 context를 저장하지 않으므로 구현이 단순해진다.
3. **Cache(캐시 처리 가능)**: HTTP가 가진 캐시 기능을 그대로 적용할 수 있다.
4. **Layered System(계층화)**: REST 서버는 여러 계층으로 구성될 수 있다.
5. **Uniform Interface(인터페이스 일관성)**: 자원은 유일하게 식별할 수 있어야 하고, HTTP Method로 행위를 표현해야 한다. 메시지는 스스로를 설명(self-descriptive)해야 하고, 하이퍼링크를 통해 애플리케이션의 상태가 전이(HATEOAS)되어야 한다.

### 실습 구성

REST API 실습은 두 단계로 진행한다.

| 단계 | 구성 |
| --- | --- |
| 1차 | Controller + Repository + Entity |
| 2차 | Controller + Service + Repository + Entity + DTO |

1차에서는 Controller가 Repository를 직접 사용해 Entity를 다룬다. 2차에서는 비즈니스 로직을 맡는 Service 계층과 데이터를 주고받기 위한 DTO가 추가된다.

### Spring Boot Web MVC 예외처리

Spring Boot는 처리되지 않은 예외를 기본적으로 `BasicErrorController`에서 처리한다. 직접 예외처리를 하려면 `ExceptionHandler`를 등록하고, 필요하면 커스텀 Exception 클래스와 커스텀 Exception 핸들러를 만들 수 있다.

| 어노테이션 | 역할 |
| --- | --- |
| `@ExceptionHandler` | 컨트롤러 안에 이 어노테이션을 붙인 메서드가 있으면, 그 메서드가 해당 컨트롤러에서 발생한 예외를 처리한다. |
| `@ControllerAdvice` | 이 클래스가 여러 컨트롤러에서 발생하는 예외를 전문적으로 처리하는 클래스라는 것을 명시한다. |

두 어노테이션을 함께 쓰면 컨트롤러마다 예외처리 코드를 반복하지 않고 한 클래스에 모을 수 있다. 아래는 그 형태를 보여 주는 예시다.

```java
public class BusinessException extends RuntimeException {
    public BusinessException(String message) {
        super(message);
    }
}

@ControllerAdvice
public class DefaultExceptionAdvice {

    @ExceptionHandler(BusinessException.class)
    public ResponseEntity<String> handleBusinessException(BusinessException e) {
        return ResponseEntity.status(HttpStatus.BAD_REQUEST).body(e.getMessage());
    }
}
```

`BusinessException`은 `RuntimeException`을 상속한 커스텀 예외다. 어느 컨트롤러에서든 이 예외가 발생하면 `@ControllerAdvice` 클래스의 `handleBusinessException()`이 호출되고, 클라이언트는 400 상태 코드와 예외 메시지를 응답으로 받는다.
