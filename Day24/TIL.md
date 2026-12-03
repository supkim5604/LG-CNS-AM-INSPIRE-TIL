# [Day 24] LG CNS AM Inspire Camp 7기 TIL

작성일: 2026-12-03  
과목: BE

## 오늘 학습한 주제

- `SecurityFilterChain`으로 URL별 인증 규칙 설정
- DB에 저장된 사용자로 인증하기(`UserDetailsService`)
- `@PreAuthorize`로 메서드별 권한 체크

## 오늘 배운 것

### SecurityConfig

```java
@Configuration
@EnableWebSecurity      //웹시큐리티(인증) 활성화
@EnableMethodSecurity   //메서드시큐리티(권한체크) 활성화
public class SecurityConfig {
    @Bean
    public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
        return http.csrf(csrf -> csrf.disable())
                .authorizeHttpRequests(auth -> {
                    auth.requestMatchers("/api/users/welcome","/api/userinfos/new").permitAll()
                            .requestMatchers("/api/users/**").authenticated();
                })
                .formLogin(withDefaults())
                .build();
    }
}
```

`welcome`과 회원 가입 경로는 인증 없이 열고, 나머지 `/api/users/**`는 로그인해야 접근할 수 있다. 규칙은 위에서부터 검사하므로 `permitAll()`을 먼저 쓴다. 비밀번호는 `BCryptPasswordEncoder`로 해시해서 저장하고 비교한다.

### DB 사용자로 인증하기

처음에는 `InMemoryUserDetailsManager`로 사용자를 코드에 직접 등록했고, 이후 DB의 `UserInfo`로 인증하도록 바꿨다.

```java
@Override
public UserDetails loadUserByUsername(String username) throws UsernameNotFoundException {
    return userInfoRepository.findByEmail(username)
            .map(UserInfoUserDetails::new)
            .orElseThrow(() -> new UsernameNotFoundException("Security User Not Found" + username));
}
```

로그인하면 `DaoAuthenticationProvider`가 `loadUserByUsername(이메일)`로 사용자를 찾고, `PasswordEncoder`로 비밀번호를 비교한다. `UserInfoUserDetails`는 `UserInfo`를 `UserDetails`로 감싸며, `ROLE_ADMIN,ROLE_USER` 같은 `roles` 문자열을 `split(",")`해서 `SimpleGrantedAuthority` 목록으로 만든다. 회원 가입(`POST /api/userinfos/new`) 때는 비밀번호를 `encode()`한 뒤 저장한다.

### @PreAuthorize

| 요청 | 접근 조건 |
| --- | --- |
| `GET /api/users/welcome` | 인증 없이 누구나 |
| `GET /api/users` | `@PreAuthorize("hasAuthority('ROLE_ADMIN')")` |
| `GET /api/users/{id}` | `@PreAuthorize("hasAuthority('ROLE_USER')")` |

`SecurityFilterChain`은 로그인 여부를, `@PreAuthorize`는 메서드를 실행할 권한을 검사한다. `hasAuthority()`는 이름을 정확히 비교하므로, 관리자가 두 API를 모두 쓰려면 `ROLE_ADMIN,ROLE_USER`를 함께 가져야 한다.
