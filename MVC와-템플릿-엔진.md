### MVC: Model, View, Controller

### Controller
```java
@Controller
public class HelloController {
  @GetMapping("hello-mvc")
  public String helloMvc(@RequestParam("name") String name, Model model) {
    model.addAttribute("name", name);
    return "hello-template";
  }
}
```

### View
- resources/template/hello-template.html
  ```xml
  <html xmlns:th="http://www.thymeleaf.org">
  <body>
  <p th:text="'hello ' + ${name}">hello! empty</p>
  </body>
  </html>
  ```

### 실행
- `http://localhost:8080/hello-mvc?name=spring`  

### MVC, 템플릿 엔진 이미지
![image](https://user-images.githubusercontent.com/78452555/124356341-71393100-dc50-11eb-93c8-559e861a6042.png)

