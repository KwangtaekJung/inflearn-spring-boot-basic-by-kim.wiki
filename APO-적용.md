### AOP 적용
- AOP: Aspect Oriented Programming  
- 공통 관심 사항(cross-cutting concern) vs 핵심 관심 사항(core concern) 분리  
![image](https://user-images.githubusercontent.com/78452555/124409647-b1e59700-dd83-11eb-9722-1797d82279b1.png)

### 시간 측정 AOP 등록
```java
package hello.hellospring.aop;
import org.aspectj.lang.ProceedingJoinPoint;
import org.aspectj.lang.annotation.Around;
import org.aspectj.lang.annotation.Aspect;
import org.springframework.stereotype.Component;
@Component
@Aspect
public class TimeTraceAop {

  @Around("execution(* hello.hellospring..*(..))")
  public Object execute(ProceedingJoinPoint joinPoint) throws Throwable {
    long start = System.currentTimeMillis();

    System.out.println("START: " + joinPoint.toString());

    try {
      return joinPoint.proceed();
    } finally {
      long finish = System.currentTimeMillis();
      long timeMs = finish - start;
      System.out.println("END: " + joinPoint.toString()+ " " + timeMs + "ms");
    }
  }
}
```

### 해결
- 회원가입, 회원 조회등 핵심 관심사항과 시간을 측정하는 공통 관심 사항을 분리한다.
- 시간을 측정하는 로직을 별도의 공통 로직으로 만들었다.
- 핵심 관심 사항을 깔끔하게 유지할 수 있다.
- 변경이 필요하면 이 로직만 변경하면 된다.
- 원하는 적용 대상을 선택할 수 있다.

### 스프링의 AOP 동작 방식 설명
- AOP 적용 전 의존관계  
  <img src="https://user-images.githubusercontent.com/78452555/124409183-cbd2aa00-dd82-11eb-966d-bfc4840e1830.png" width="500">  

- AOP 적용 후 의존관계  
  <img src="https://user-images.githubusercontent.com/78452555/124409227-dc832000-dd82-11eb-8eda-1f8af7029497.png" width="500">  

- AOP 적용 전 전체 그림  
  <img src="https://user-images.githubusercontent.com/78452555/124409280-fa508500-dd82-11eb-8cbc-570b6f09882e.png" width="500">  

- AOP 적용 후 전체 그림  
  <img src="https://user-images.githubusercontent.com/78452555/124409316-0f2d1880-dd83-11eb-8296-72ea0d2b2bac.png" width="500">  

- 실제 Proxy가 주입되는지 콘솔에 출력해서 확인하기  
  - memberService = class com.example.service.MemberService$$EnhancerBySpringCGLIB$$15b7bedc
