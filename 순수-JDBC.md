### 환경 설정
- build.gradle 파일에 jdbc, h2 데이터베이스 관련 라이브러리 추가
  ```
  implementation 'org.springframework.boot:spring-boot-starter-jdbc'
  runtimeOnly 'com.h2database:h2'
  ```
  > spring-boot-starter-jdbc를 사용한다면 순수 jdbc는 아니지 않나? ^^

- 스프링 부트 데이터베이스 연결 설정 추가
  - resources/application.properties
    ```
    spring.datasource.url=jdbc:h2:tcp://localhost/~/test
    spring.datasource.driver-class-name=org.h2.Driver
    spring.datasource.username=sa
    ```
    ```
    주의!: 스프링부트 2.4부터는 spring.datasource.username=sa 를 꼭 추가해주어야 한다.  
    그렇지 않으면 Wrong user name or password 오류가 발생한다.  
    참고로 다음과 같이 마지막에 공백이 들어가면 같은 오류가 발생한다.  
    spring.datasource.username=sa 공백 주의, 공백은 모두 제거해야 한다.  
    ```
  > 강의에서는 H2를 직접 설치했으나 임베디드된 h2를 사용할 수도 있다.
  > SpringApplication에서 사용하는 방법은?  Test에서 사용하는 방법은?  
    SpringApplication 구동 시에 DB Table을 생성하는 부분을 추가해야 정상적으로 사용이 가능하다.  

### Jdbc 리포지토리 구현

### 스프링 설정 변경
- SpringConfig.java에서 Bean 변경은 해줘야 한다.
- DataSource는 데이터베이스 커넥션을 획득할 때 사용하는 객체다. 스프링 부트는 데이터베이스 커넥션  
  정보를 바탕으로 DataSource를 생성하고 스프링 빈으로 만들어둔다. 그래서 DI를 받을 수 있다.  

### 구현 클래스 추가 이미지
![image](https://user-images.githubusercontent.com/78452555/124376349-945ff100-dce1-11eb-8e81-1406a35bb729.png)  

### 스프링 설정 이미지
![image](https://user-images.githubusercontent.com/78452555/124376380-ba859100-dce1-11eb-8cab-afc9092da88c.png)  
- 개방-폐쇄 원칙(OCP, Open-Closed Principle)
  - 확장에는 열려있고, 수정, 변경에는 닫혀있다.
- 스프링의 DI (Dependencies Injection)을 사용하면 기존 코드를 전혀 손대지 않고, 설정만으로 구현 클래스를 변경할 수 있다.
- 회원을 등록하고 DB에 결과가 잘 입력되는지 확인하자.
- 데이터를 DB에 저장하므로 스프링 서버를 다시 실행해도 데이터가 안전하게 저장된다.