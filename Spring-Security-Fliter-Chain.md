## Spring Security Filter Chain

SpringSecurity를 적용하게 되면 기본적으로 Spring Securiy Filter들이 생성되고 모든 URL에 요청은 서블릿으로 리졸브 되기 전에 항상 이 필터체인들을 통과하게 된다. 따라서 각 필터들은 URL을 계속 감시하고 특정 URL이 들어올 경우 가로채어 요청을 먼저 처리하는 것이다.

#### 1. 요청 가로채기
각 요청에 대해서 보안 수준을 잘 조절하기 위한 키는 'WebSecurityConfigurerAdapter'의 configure(HttpSecurity) 메소드 오버라이딩 이다. 아래는 다른 URL 패스들에 대해 선택적으로 보안을 적용하기 위한 configure(HttpSecurity)의 오버라이딩이다.
```java
@Override
protected void configure(HttpSecurity http) throws Exception {
    http
        .authorizeRequests()
            .antMatchers("/spiters/me").authenticated()
            .antMatchers(HttpMethod.POST,".spittles").authenticated()
            .anyRequest().permitAll();
}
```
- configure() 메소드로 전달되는 HttpSecurity 객체는 몇 가지 HTTP 보안의 관점을 설정하기 위해 사용된다.
여기서는 우선 authorizeRequest()를 호출하고, 다음에 반환되는 객체로 호출되는 메소드들은 요청 보안 수준의 세부적인 설정을 나타낸다.
첫 번째로 호출되는 antMatchers()는 패스가 /spitters/me인 요청은 인증되어야 함을 명시한다.
두 번째 antMatchers()는 더 상세하게 모든 /spittles에 대한 HTTP POST 요청이 인증되어야 함을 말해 준다.
마지막으로 anyRequests()의 호출은 다른 모든 요청들을 인증이나 권한 없이 허용한다.

- 패스에 대한 보안을 적용하기 위한 메소드는 아래와 같다.

| 메소드 | 동작 |
| :--- | :---: |
| access(String) | 주어진 SpEL 표현식의 평가 결과가 true이면 접근을 허용 |
| anonymous() | 익명의 사용자의 접근을 허용 |
| authenticated() | 인증된 사용자의 접근을 허용 |
| denyAll() | 무조건 접근을 허용하지 않음 |
| fullyAuthenticated() | 사용자가 완전히 인증되면 접근을 허용(기억되지 않음) |
| hasAnyAuthority(String...) | 사용자가 주어진 권한 중 어떤 것이라도 있다면 접근을 허용 |
| hasAuthority(String) | 사용자가 주어진 권한이 있다면 접근을 허용 |
| hasIpAddress(String) | 주어진 IP로부터 요청이 왔다면 접근을 허용 |
| hasRole(String) | 사용자가 주어진 역할이 있다면 접근을 허용 |
| not() | 다른 접근 방식의 효과를 무효화 |
| permitAll() | 무조건 접근을 허용 |
| rememberMe() | 기억하기를 통해 인증된 사용자의 접근을 허용 |
해당 표의 메소드를 이용하면 세부적인 보안 설정이 가능하다
- ROLE_SPITTER 권한이 있는 사용자를 요구 
```java
@Override
protected void configure(HttpSecurity http) throws Exception {
    http
        .authorizeRequests()
            .antMatchers("/spiiters/me").hasAuthority("ROLE_SPITTER")
            .antMatchers(HttpMethod.POST,".spittles").hasAuthority("ROLE_SPITTER")
            .anyRequest().permitAll();
}
```
- ROLE_ 접두사를 자동 적용시켜주기 위한 hasRole() 메소드를 사용
```java
@Override
protected void configure(HttpSecurity http) throws Exception {
    http
        .authorizeRequests()
            .antMatchers("/spiiters/me").hasRole("SPITTER")
            .antMatchers(HttpMethod.POST,".spittles").hasRole("SPITTER")
            .anyRequest().permitAll();
}
```
중요한 점은 **주어진 순서**에 따라 적용이 된다는 점이다. 그러므로 가장 세분화된 요청 패스 패턴을 먼저 적용하고 anyRequest()같이 세부적이지 않은 것은 나중에 적용해야한다. 그렇지 않다면 상대적으로 세부적인 내용들이 적용되지 않는다