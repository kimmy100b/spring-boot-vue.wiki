# List
- [Spring MVC 패턴 중에 Model](#Spring-MVC-패턴-중에-Model)
- [@Controller VS @RestController](#@Controller-VS-@RestController)
- [param VS query VS body](#param-VS-query-VS-body)
- [sqlSession](#sqlSession)
- [JDBC VS MyBatis](#JDBC-VS-MyBatis)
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

# sqlSession
- SqlSession : RDB에 인증을 거친 논리적인 연결 상태를 말하는 것
- Mybatis를 이용해 DAO를 구현하려면 sqlSession 객체을 사용해야한다.

# JDBC VS MyBatis
- Jdbc : db 연결부터 쿼리, 실행, 트랜잭션, 관리까지 다 지원하는 라이브러리
- Mybatis : 프레임워크가 아닌 라이브러리. jdbc를 인자로 필요로하는 jdbc에 종속된 라이브러리
즉, Mybatis를 사용하면 사용자는 jdbc를 직접 호출하지 않고 Mybatis에게 일을 시킨다.<br>
Mybatis의 장점 : 쿼리문을 xml로 빼내서 관리할 수 있다.
