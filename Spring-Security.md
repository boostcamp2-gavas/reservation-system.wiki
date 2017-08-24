## 0. 발표 시나리오
 1. Authentication vs Authorization
 2. Why Spring Security
 3. Adapt Authorization 
    - @RequestMapping("/admin/category")
    - WhiteList 식 Page 관리
    - config.class에 url에 권한관련을 모아놓는 것이 아닌 어노테이션으로 컨트롤러에 권한을 표현하는 형태
 4. 결론
 5. Q&A
### 0.1 구현 컨셉
 1. 루트("/")부터 인터셉터에서 어떤 어노테이션을 요구하고 해당하는 권한이 있는지 검사
 2. 컨트롤러 별로 @Secured("Admin") @Secured("User") @Secured("Guest") 정도의 권한 관리
 3. 권한 검사 후 해당 페이지 혹은 exception 를 던지고 @ExceptionHandler로 해당 exception 받아 ResponseEntity<ErrorResponseDto> 리턴  
이 부분은 
### 0.2 구현 해야 할 것들
 1. custom annotaions(@Seucred 어노테이션 사용 위한 설정, 권한 추가를 reservation db user 테이블의 admin flag 활용)
 2. 401 에러를 떨구는 exception, 204 no content도 
 3. userDetails 확장, service, authority 정의 등.. 

### 0.3 Page ROLE 확인을 위한 **@Secured** 사용
1. `WebSecurityConfigurerAdapter` Class를 확장한 Config Class에서 권한 검사를 하는 방법
    - `/accounts/**` URI pattern중 **`GET`** Method에 해당하는 요청에 대해서 **`ROLE_USER`** 권한이 있는경우에만 접근가능하고 나머지 요청에 대해서는 권한이 필요없다.

```java
@Configuration
public class WebSecurityConfig extends WebSecurityConfigurerAdapter {
     @Override
     protected void configure(HttpSecurity http) throws Exception {
         http.authorizeRequests()
            .antMatchers(HttpMethod.GET, "/accounts/**").hasRole("USER")
            .anyRequest().permitAll();
     }
}
```

2. `EnableGlobalMethodSecurity` Annotation을 사용해서 각 Method 혹은 Class에 필요한 권한을 설정하는 방법
    - `@Configuration` 에 대한 파일에 **`@EnableGlobalMethodSecurity(securedEnabled = true)`** 어노테이션을 추가하고 권한 검사를 하려는 Method나 Class에 **`@Secured("ROLE_USER")`** 를 붙여서 사용할 수 있다.

```java
@EnableGlobalMethodSecurity(securedEnabled = true)
public class MethodSecurityConfig {
// ...
}
```

```java
@GetMapping("/accounts")
@Secured("ROLE_USER")
public ResponseEntity getAccounts(Pageable pageable) {
    Page<Account> page = repository.findAll(pageable);
    List<AccountDto.Response> content = page.getContent().parallelStream()
            .map(account -> modelMapper.map(account, AccountDto.Response.class))
            .collect(Collectors.toList());

    PageImpl<AccountDto.Response> result = new PageImpl<>(content, pageable, page.getTotalElements());
    return new ResponseEntity<>(result, HttpStatus.OK);
}
```
- 만약 여러가지 권한 검사가 필요한 경우 `@Secured({"ROLE_USER","ROLE_ADMIN"})` 과 같이 명시 할 수 있다.


## 1. 일정 계획
Spring security 관련 자료 및 동영상을 학습중에 있습니다.

1. 예약 시스템에 적용할 수 있는 범위를 파악하고 
2. 코드에 반영하고
3. 적용 전후를 비교한 자료와 적용된 내용에 대한 학습 결과를 토대로 발표자료 준비

를 계획 하고 있습니다.

## 2. 학습해 볼 것
- Spring Security가 어느 시점에서 검사를 하는지에 대해 학습
   - 예를 들면 어느 시점에 검사를 하고, 어느 필터에 위임되어 있고.. 와 같은 아키텍쳐적인 개념을 잡을 필요가 있음
   - SecurityFilterChain이 추가되어 proxy 되는 개념인데 이것을 이해하고 발표 시 명확히 설명 할 수 있어야 할듯 함
- 학습자료가 부트가 대다수인데 스프링 mvc 프로젝트에선 어떻게 의존성을 추가하고 config관련된 부분은 어디서 해야하고 그 이유는 무엇인지?   
~~ api문서를 통해 해결 함
- HttpSecurity config에 whitelist방식이 있고 blacklist형식이 있다. 빡빡하게 하려면 열고싶은것만 열고 나머진 막는 형태, 반대가 좀 느슨한 편. 중요한건 url을 잘 정리해야 하는 것.
~~ 어노테이션으로 모든 컨트롤러에 권한 별 접근을 열어주는 형태로 구현 확정
```java
@Override
     protected void configure(HttpSecurity http) throws Exception {
         http.csrf().disable(); 
//security가 요청에 포함된 csrf토큰에 대한 검증을 하는 기능인데 확실히 잘 모르겠음. csrf에 대해 학습
         http.httpBasic(); //인증 방식인데 이것도 마찬가지로 학습
         http.authorizeRequests()
            .antMatchers(HttpMethod.GET, "/accounts/**").hasRole("USER") 
//user권한 없는 애는 접근할 수 없다. POST를 가능해야함 가입해야 되니까? 
//이런식으로 롤을 url과 method별로 구분지을 수 있음.
            .anyRequest().permitAll(); //나머진 열어주는건가?
```
~~ whitelist형태로 구현하기로 ( 대다수의 서비스가 whitelist )
## 3. 프로젝트에 추가할 Security 기술
- 심화주제 프로젝트의 핵심 포인트  
인증과 권한에 대한 높은 이해를 통한 Spring security 적용  
- admin 계정 추가 및 권한 설정하여 서비스를 관리하도록 
- 네아로로 로그인한 유저에 대한 권한 처리
- password저장은 bcrypt를 이용한 hashing
- Spring social? 을 통해 OAuth 2.0 토큰을 받아와 핸들링 하는 형태로 구현

## 4. Security 외적으로 적용해 볼 것
- JPA에서 제공하는 기능을 활용하여 DAO를 구현
- validator 를 활용한 검증 -> @NotBlank, @Size .. etc
- dto가 활용되는 도메인에 맞춰 하나만 사용하고 필요한 데이터의 종류(create, update, select..)는 이너클래스로 구분지어 동작하는 형태로 변경
훨씬 가독성이 좋아지고 불필요한 데이터는 클라이언트로 넘어가지 않아 dto를 쓰는 이유가 명확해 질 수 있음.
```java
@Autowired
    public ProductDao(DataSource dataSource) {
        this.jdbc = new NamedParameterJdbcTemplate(dataSource);
        this.productDtoRowMapper = BeanPropertyRowMapper.newInstance(ProductDto.class);
        this.productDetailsDtoRowMapper = BeanPropertyRowMapper.newInstance(ProductDetailsDto.class);
        this.productReserveDtoRowMapper = BeanPropertyRowMapper.newInstance(ProductReserveDto.class);
        this.productPriceInfoDtoRowMapper = BeanPropertyRowMapper.newInstance(ProductPriceInfoDto.class);
    }
// 이 코드를 
//ProductDto.Create
//ProductDto.DetailSelect
//와 같이 이너클래스로 작성하면 dto클래스는 요청 하나에 맞춰서 늘어날 일도 없고(패키지 관리 측면에서 깔끔?), 이너클래스명을 통해 어떤 데이터를 담는지 더 명확히 할 수 있다.  
```
- 모델 멥퍼를 활용해보기
* ModelMapper Dependency
```xml
<dependency>
    <groupId>org.modelmapper</groupId>
    <artifactId>modelmapper</artifactId>
    <version>1.1.0</version>
</dependency>
```

* 
- Http status code를 좀 더 명확히 사용하기. 
delete같은경우 ok가 아니라 204 No Content 가 나가는게 맞다. 이런식으로 명확한 code 활용
## 5. 참고 자료
### Spring Security 관련 블로그
http://springmvc.egloos.com/category/Spring%20Security

### List of HTTP status code
https://en.wikipedia.org/wiki/List_of_HTTP_status_codes

### Spring security filter chain
https://docs.spring.io/spring-security/site/docs/3.0.x/reference/security-filter-chain.html

### 모델 멥퍼 : 리스폰스로 들어온 데이터를 클래스 타입의 인스턴스로 옮겨주는 역할을 수행해 줌
https://mvnrepository.com/artifact/org.modelmapper/modelmapper/0.7.5

### validator : 데이터에 대한 validation을 할 수 있는 도구
https://mvnrepository.com/artifact/org.hibernate/hibernate-validator

### 빈 검증 적용 범위
http://wonwoo.ml/index.php/post/520

### bcrypt를 사용해야 되는 이유
https://codahale.com/how-to-safely-store-a-password/

### 백기선님의 spring security 적용
https://www.youtube.com/watch?v=AiDjJzMXWmM

### Spring Security에 대한 이해
https://brunch.co.kr/@sbcoba/11

### How to use @Secured Annotation in Spring Security
https://docs.spring.io/spring-security/site/docs/current/reference/htmlsingle/#enableglobalmethodsecurity

### Spring Security Spring camp 발표 자료 (filter 관련 정보 활용하면 좋을 듯, 부록에 있음)
https://www.slideshare.net/sbcoba/spring-camp-27140402

### Spring Boot & OAuth2 기반 소셜 댓글 시스템 개발하기 (Spring Security Oauth2 이해)
http://haviyj.tistory.com/38

### Spring Security LogoutFilter
https://docs.spring.io/spring-security/site/docs/current/reference/htmlsingle/#jc-logout