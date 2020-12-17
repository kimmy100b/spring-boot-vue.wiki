# List
- [Spring MVC 패턴 중에 Model](#Spring-MVC-패턴-중에-Model)
- [@Controller VS @RestController](#@Controller-VS-@RestController)
- [param VS query VS body](#param-VS-query-VS-body)
------------
# Spring MVC 패턴 중에 Model
Model 안에 DAO, DTO, Service가 들어있음

# @Controller VS @RestController
- @Controller : MVC에서 C(Controller). View를 반환해준다.
- @RestController : MVC에서 C(Controller)에 @ResponseBody가 추가된 것. Json/xml형태로 객체 데이터를 반환한다.

# param VS query VS body
Request[Param|Query|Body], Responce[Param|Query|Body] 
- param : 주소에 포함된 변수를 담는다. https://example.com/post/123 => 123을 담는다.
- query : 주소에서 ? 이후의 변수를 담는다. https://example.com/post?name=springboot => springboot를 담는다.
- body : Json형태로 객체를 담는다. 주소에서 확인할 수 없다(주소에서 확인할 수 없음으로 post방식으로 전달할 때 사용된다.)
