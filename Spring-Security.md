### 1. 일정 계획
Spring security 관련 자료 및 동영상을 학습중에 있습니다.

1. 예약 시스템에 적용할 수 있는 범위를 파악하고 
2. 코드에 반영하고
3. 적용 전후를 비교한 자료와 적용된 내용에 대한 학습 결과를 토대로 발표자료 준비

를 계획 하고 있습니다.

### 2. 학습해 볼 것
- 학습자료가 부트가 대다수인데 스프링 mvc 프로젝트에선 어떻게 의존성을 추가하고 config관련된 부분은 어디서 해야하고 그 이유는 무엇인지?

### 3. 프로젝트에 추가할 기술
- admin 계정 추가 및 권한 설정하여 서비스를 관리하도록 
- 네아로로 로그인한 유저에 대한 권한 처리
- password저장은 bcrypt를 이용한 hashing

### 4. Security 외적으로 적용해 볼 것
- JPA에서 제공하는 기능을 활용하여 DAO를 구현
- validator 를 활용한 검증 -> @NotBlank, @Size .. etc

### 5. 참고 자료

## 모델 멥퍼 : 리스폰스로 들어온 데이터를 클래스 타입의 인스턴스로 옮겨주는 역할을 수행해 줌
https://mvnrepository.com/artifact/org.modelmapper/modelmapper/0.7.5

## validator : 데이터에 대한 validation을 할 수 있는 도구
https://mvnrepository.com/artifact/org.hibernate/hibernate-validator

## 빈 검증 적용 범위
http://wonwoo.ml/index.php/post/520

## bcrypt를 사용해야 되는 이유
https://codahale.com/how-to-safely-store-a-password/

## 백기선님의 spring security 적용
https://www.youtube.com/watch?v=AiDjJzMXWmM
