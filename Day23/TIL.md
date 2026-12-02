# [Day 23] LG CNS AM Inspire Camp 7기 TIL

작성일: 2026-12-02  
과목: BE

## 오늘 학습한 주제

- Spring Boot Actuator로 애플리케이션 상태를 확인하는 방법
- Spring Security의 기본 동작과 `SecurityFilterChain` 설정

## 오늘 배운 것

### Spring Boot Actuator

Actuator는 실행 중인 Spring Boot 애플리케이션의 상태, 설정, 등록된 Bean, 요청 매핑 같은 정보를 HTTP 엔드포인트로 확인할 수 있게 해 주는 기능이다. 의존성을 추가하면 바로 사용할 수 있다.

```groovy
implementation 'org.springframework.boot:spring-boot-starter-actuator'
```

애플리케이션을 실행한 뒤 `/actuator`로 요청하면 현재 웹으로 공개된 엔드포인트 목록을 확인할 수 있다. 기본 설정에서는 `health`만 웹으로 공개된다.

| 엔드포인트 | 확인할 수 있는 정보 |
| --- | --- |
| `/actuator/health` | 애플리케이션 상태(`UP`, `DOWN`) |
| `/actuator/info` | `info.*` 속성 등으로 등록한 애플리케이션 정보 |
| `/actuator/beans` | 컨테이너에 등록된 Bean 목록 |
| `/actuator/env` | 프로파일, 프로퍼티 같은 환경 설정값 |
| `/actuator/mappings` | `@RequestMapping` 등으로 등록된 URL 매핑 |
| `/actuator/metrics` | 메모리, 요청 수 같은 측정값 |

다른 엔드포인트를 확인하려면 `application.properties`에서 공개할 엔드포인트를 지정한다.

```properties
management.endpoints.web.exposure.include=health,info,beans,env,mappings,metrics
management.endpoint.health.show-details=always
```

- `management.endpoints.web.exposure.include`에 공개할 엔드포인트를 쉼표로 나열한다. `*`을 쓰면 모든 엔드포인트가 공개된다.
- `management.endpoint.health.show-details=always`로 설정하면 `/actuator/health`에서 DB 연결 같은 세부 상태까지 볼 수 있다.

`env`나 `beans`는 설정값과 내부 구조를 그대로 보여 주므로, 운영 환경에서 모두 공개하면 위험하다. 필요한 엔드포인트만 공개하고 Spring Security로 접근을 제한해야 한다.

### Spring Security 기본 동작

Spring Security는 애플리케이션의 인증과 인가를 담당한다.

| 구분 | 의미 |
| --- | --- |
| 인증(Authentication) | 요청한 사용자가 누구인지 확인한다. |
| 인가(Authorization) | 인증된 사용자가 해당 자원에 접근할 권한이 있는지 확인한다. |

```groovy
implementation 'org.springframework.boot:spring-boot-starter-security'
```

의존성만 추가해도 다음과 같이 동작한다.

- 모든 요청이 인증을 요구한다. 브라우저로 접근하면 기본 로그인 페이지(`/login`)로 이동한다.
- 사용자 이름은 `user`이고, 비밀번호는 애플리케이션을 시작할 때 콘솔에 `Using generated security password: ...` 형태로 출력된다. 이 비밀번호는 실행할 때마다 바뀐다.
- 고정된 계정이 필요하면 `spring.security.user.name`과 `spring.security.user.password` 속성으로 지정할 수 있다.

### SecurityFilterChain으로 접근 규칙 설정하기

URL마다 접근 규칙을 다르게 하려면 `SecurityFilterChain`을 Bean으로 등록한다. 아래는 그 형태를 보여 주는 예시다.

```java
@Configuration
@EnableWebSecurity
public class SecurityConfig {

    @Bean
    public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
        http
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/actuator/health").permitAll()
                .requestMatchers("/actuator/**").hasRole("ADMIN")
                .anyRequest().authenticated()
            )
            .formLogin(Customizer.withDefaults())
            .httpBasic(Customizer.withDefaults());
        return http.build();
    }

    @Bean
    public PasswordEncoder passwordEncoder() {
        return new BCryptPasswordEncoder();
    }
}
```

- `authorizeHttpRequests()` 안의 규칙은 위에서부터 순서대로 검사한다. 그래서 `/actuator/health`처럼 좁은 범위의 규칙을 먼저 쓰고, `anyRequest()`를 마지막에 둔다.
- `permitAll()`은 인증 없이 접근을 허용하고, `hasRole("ADMIN")`은 `ADMIN` 권한을 가진 사용자만 허용한다. `authenticated()`는 로그인한 사용자라면 누구나 허용한다.
- `formLogin()`은 로그인 페이지를 사용한 인증을, `httpBasic()`은 요청 헤더에 아이디와 비밀번호를 담는 인증을 사용하게 한다.
- `PasswordEncoder`는 비밀번호를 평문 대신 암호화해 저장하고 비교할 때 사용한다. `BCryptPasswordEncoder`는 같은 비밀번호라도 매번 다른 값으로 암호화한다.

### Actuator와 Security를 함께 쓰는 이유

Actuator는 애플리케이션 내부 정보를 보여 주고, Security는 그 정보에 누가 접근할 수 있는지 정한다. 위 예시처럼 상태 확인용 `health`만 누구나 볼 수 있게 열어 두고, 나머지 Actuator 엔드포인트는 관리자만 볼 수 있게 제한하면 모니터링 기능과 보안을 함께 챙길 수 있다.
