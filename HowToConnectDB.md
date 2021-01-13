# How To Connect DB

> - MySQL 을 기준으로 한다.

## DB 연결 테스트

0. 본격적인 DB 연결에 앞서 DB 가 연결 되었는지 되지 않았는지 확인(테스트)할 것이다.
1. pom.xml의 `dependencies` 에 아래 코드를 추가한다.
    ```
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-test</artifactId>
        <scope>test</scope>
    </dependency>
    <dependency>
        <groupId>mysql</groupId>
        <artifactId>mysql-connector-java</artifactId>
        <version>8.0.16</version>
    </dependency>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-jdbc</artifactId>
        <version>2.3.1.RELEASE</version>
    </dependency>
     <dependency>
        <groupId>org.mybatis.spring.boot</groupId>
        <artifactId>mybatis-spring-boot-starter</artifactId>
        <version>1.3.2</version>
    </dependency>
    <dependency>
        <groupId>org.projectlombok</groupId>
        <artifactId>lombok</artifactId>
        <version>1.18.12</version>
        <scope>provided</scope>
    </dependency>
    ```

    - `spring-boot-starter-test`
        - spring은 위와 같은 `spring-boot-starter-test` 의존성을 통해 test 기능을 제공한다
        - 위 코드를 추가하면 `JUnit` 등을 활용할 수 있다.
        - [자세히](https://docs.spring.io/spring-boot/docs/current/reference/html/spring-boot-features.html#boot-features-testing)
    - `mysql-connector-java`
        - Java가 MySQL과 통신할 수 있게 하는 드라이버
    - `spring-boot-starter-jdbc`
        - JDBC 코드를 더 쉽게 작성할 수 있는 라이브러리
        - JdbcTemplate을 제공한다
        - 📢옵션임! 우린 JdbcTemplate을 아직 사용하지 않았지만 혹시 언제 쓸지 몰라 넣어줌
    - `mybatis-spring-boot-starter`
        - Spring 용  MyBatis
    - `lombok`
        - Model Object(DTO) 를 생성할 때 도움을 주는 라이브러리
        - `getter`, `getter` 를 일일이 쳐주지 않고 `@Getter`, `@Setter` 만 쳐주면 되는 등 편리한 어노테이션을 제공한다
        - lombok은 인텔리제이에서 사용 시 따로 plugin을 다운받아 줘야한다
            1. `File` -`Settings` 또는 `ctrl` + `alt` + `s` 로 `Settings` 창을 띄운다.
            2. Plugins 메뉴에서 lombok을 다운 받으면 끝~
        
    > **UPDATE** 🚀
    > - `MyBatis`의 `resultType` 을 사용한다면 `@getter`, `@setter` 가 없어도 실행이 된다.
    > - **이유** 
    >   - DTO를 `resultType`로 설정하여 결과값을 가지고 올 때 리플렉션(reflection)이 실행된다.
    >   - **리플렉션** 이란 구체적인 클래스 타입을 알지 못해도, 그 클래스의 메소드, 타입, 변수들에 접근할 수 있도록 해주는 자바 API이다.
    >   - `Reflector` 클래스가 `resultType` 클래스에 대한 필터 정보와 getter/setter의 매핑정보를 만들어두고 이를 통해 바인딩 시 해당 필드를 찾는다!
    >   - `Reflector` 가 필드나 메소드(getter/setter)보고 필드명 혹은 메소드(getter/setter)를 만들어내는 것이기 때문에 애매하게 필드명/메소드를 지으면(예를 들면, 필드명이 같은데 대소문자만 다른 경우, reflector가 대소문자를 무시하기 때문에 위험함) 매핑이 잘못될 수 있음
    >   - [자세히](https://jasper-rabbit.github.io/posts/mybatis-refector/)
    > -  **결론**
    >    - DTO에 필드나 getter/setter 가 없어도 실행된다 하더라도 문제가 발생할 가능성이 높기 때문에 되도록 작성해주자!

2. src 폴더에 내에 test 폴더를 생성한다.
3. test 폴더 내에 package 를 생성한다(ex. dbTest)
    - 참조) [java 파일을 package 내에 정의해야하는 이유](https://blog.wanzargen.me/m/13)

> **주의**
> - java~로 시작되는 package명을 선언하면 아래와 같은 오류가 발생하니 주의할 것
> - `java.lang.SecurityException: Prohibited package name`

4. package 내에 MySQLConnectionTest.java 파일을 생성한다.
5. MySQLConnectionTest.java 파일에 아래 코드를 입력한다.

    ```
    package dbTest;

    import org.junit.Test;

    import java.sql.Connection;
    import java.sql.DriverManager;

    public class MySQLConnectionTest {

        // MySQL Connector 의 클래스 이름. DB 연결 드라이버로 정의
        private static final String DRIVER = "com.mysql.cj.jdbc.Driver";
        // DB 경로
        private static final String URL = "jdbc:mysql://localhost:3306/study_db?serverTimezone=UTC&allowPublicKeyRetrieval=true&useSSL=false";
        private static final String USER = "root";
        private static final String PASSWORD = "mysql";

        @Test
        public void testConnection() throws Exception {
            // DBMS에게 DB 연결 드라이버의 위치를 알려주기 위한 메소드
            Class.forName(DRIVER);
            try(Connection connection = DriverManager.getConnection(URL, USER, PASSWORD)) {
                System.out.println(connection);
            } catch (Exception e) {
                e.printStackTrace();
            }
        }
    }

    ```

    - `@Test`
        - JUnit Test임을 알리는 어노테이션

6. 실행시켜보면 콘솔에 `com.mysql.cj.jdbc.ConnectionImpl@~`이라는 문구가 뜰 것이다. = DB 연결 성공!🎉


## DB 연결

- DB 연결 테스트가 완료되었으니 본격적으로 구현해보자!

0. `src/main/resources` 내에 `application.properties` 를 생성하고 아래와 같이 작성한다.
    
    - DB Connection을 위한 DB 정보를 정의한다.

    ```
    spring.datasource.username=MySQL 유저 이름
    spring.datasource.password=MySQL 비밀번호
    spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver
    spring.datasource.jdbc-url=jdbc:mysql://localhost:3306/study_db?serverTimezone=UTC&allowPublicKeyRetrieval=true
    ```

    - `application.properties`란?
        - 어플리케이션에서 사용하는 여러가지 설정 값들을 어플리케이션의 밖이나 안에 정의할 수 있는 기능
        - 이 파일은 스프링 부트가 어플리케이션을 구동할 때 자동으로 로딩하는 파일이다.
        - `key` - `value` 형식으로 값을 정의하면 어플리케이션에서 참조하여 사용할 수 있다.
        - 값을 참조할 땐 `@Value` 등을 사용하면 된다.
    - `allowPublicKeyRetrieval`
        - 클라이언트 옵션을 추가 하여 클라이언트가 서버에서 자동으로 공개 키를 요청할 수 있도록 한다.
        - default는 `false`
        - MySQL 8.0 이상은 이를 `true`로 지정하지 않을 시 `public key retrieval is not allowed` 에러가 발생할 수 있다.
    - `useSSL`
        - 옵션! 📢
        - default는 `true`
        - `false`로 지정 시 ssl 사용을 막을 수 있다. 
        - 하지만 개발, 혹은 테스트 중에서만 비활성화 시키는 걸 추천.
        - 배포 시엔 `useSSL` 을 `false`로 지정하기 보단 `SSL`을 설정해주면된다.

1. `src/main/java/com/springbootvue/config` 내에 `DataSourceConfig.java`를 생성하고 아래와 같이 작성한다.

    - 앞서 정의한 DB 정보로 Datasource를 정의 (DB 연결)을 한다.

    ```
    @Configuration
    public class DataSourceConfig {
        @ConfigurationProperties(prefix = "spring.datasource")
        @Bean
        public DataSource dataSource() {
            return DataSourceBuilder.create().build();
        }
    }
    ```

    - `@Configurtion`
        - 어노테이션 기반 환경 구성을 도움
        - 이 어노테이션을 붙이고 클래스 내에 하나 이상의 `@Bean` 메소드를 구현하면 스프링 컨테이너가 `Bean` 정의를 생성하고 **런타임 시** 그 `Bean` 들의 요청을 처리할 것을 선언한다.
    - `@ConfigurationProperties` 
        - 앞서 설명했던 외부 설정 파일(`application.properties`)을 참조할 때 쓰는 방법 중 하나이다.(ex. `@Value`)
        - `application.properties`의 `key`를 같은 값으로 시작하게 구현해두면(접두어), 이를 묶어서 `Bean`으로 등록할 수 있다. (여기선 `spring.datasource`로 구현해뒀음)
        - 즉, 위 코드처럼 `prefix = "spring.datasource"` 라고 하면 `spring.datasource`가 접두어로 붙어 있는 `application.properties` 값들을 참조할 수 있다.
        - 이 어노테이션을 `@Bean`이 붙은 메소드에 붙여주면 써드파티 컴포넌트(여기선 `Datasource`) 에 바인딩을 할 수 있다.
        - 즉, `Datasource`가 `application.properties`에 `spring.datasource` 로 시작되는 값들을 참조해서 쓴다는 것이다.
        
        > **써드파티 컴포넌트**
        > - 3rd Party
        > - 프로그래밍을 도와주는 플러그인이나 라이브러리 
        > - 현재 팀 인원 외의 제 3자가 개발한 도구
    
    - `DataSource`
        - 커넥션 풀의 커넥션을 관리하기 위한 객체
        - 이 객체를 통해 커넥션을 획득, 반납 등의 작업을 한다.

        > **Connection Pool**
        > - 기존 JDBC 은 클라이언트로부터 요청이 있을때마다 DB 서버에 연결하기 위해 `Connection` 객체를 얻음 (좋지 않는 성능이었음)
        > - 기존의 불편함을 해결하기 위한 것.
        > - `Connection` 객체를 요청때마다 생성하는 것이 아니라 웹 어플리케이션이 서비스 되기 전에 서버에서 미리 생성하여 준비한 다음 필요할 때 가져다 쓰는 것

        - 참고)
            - `@ConfigurationProperties`를 사용하지 않는다면 아래와 같이 구현할 수도 있다.

                ```
                @Bean
                public DataSource dataSource() {
                    return DataSourceBuilder
                        .create()
                        .username("")
                        .password("")
                        .url("")
                        .driverClassName("")
                        .build();
                }
                ```

2. `src/main/java/com/springbootvue/config` 내에 `MySQLConfig.java`를 생성하고 아래와 같이 작성한다.
    
    - 앞서 설정해준 `DataSource`를 참조해 `MyBatis`와 `Mysql`을 연결하는 작업이다.

    ```
    @Configuration
    @MapperScan ("com.springbootvue.dao")
    public class MySQLConfig {


        @Bean
        public SqlSessionFactory sqlSessionFactory(DataSource dataSource) throws Exception {
            final SqlSessionFactoryBean sessionFactory = new SqlSessionFactoryBean();
            sessionFactory.setDataSource(dataSource);

            PathMatchingResourcePatternResolver resolver = new PathMatchingResourcePatternResolver();
            sessionFactory.setMapperLocations(resolver.getResources("classpath:mappers/*.xml"));

            Resource myBatisConfig = new PathMatchingResourcePatternResolver().getResource("classpath:mybatis-config.xml");
            sessionFactory.setConfigLocation(myBatisConfig);

            return sessionFactory.getObject();
        }
    }
    ```

    - `@MapperScan`
        - 연결할 DAO 인터페이스를 담은 **패키지**를 등록한다.
        - `@MapperScan(basePackages = {"com.springbootvue.dao"})` 라고 정의할 수도 있다.
    - `SqlSessionFactory`
        - `MySql`과 `MyBatis`를 연결해주는 객체
    - `SqlSessionFactoryBean`
        - `SqlSessionFactory`를 생성해주는 클래스
    - `setDataSource()`
        - 앞서 정의한 `datasource`를 참조하게 한다.
    - `PathMatchingResourcePatternResolver` 
        - `resource` 위치 검색을 돕는 Spring class
        - `getResources()`로 경로 검색을 해 `SqlSessionFactory`에 `mapper` 와 `mybatis-config`를 set해준다.
    
    > **mybatis-config**
    > - 📢옵션!
    > - Mybatis 설정 파일
    > - `resources` 폴더 아래에 위치하고 있다.
    > - 현 프로젝트에는 아래와 같이 정의해줌

    ```
    <?xml version="1.0" encoding="UTF-8" ?>
    <!DOCTYPE configuration PUBLIC "-//mybatis.org//DTD Config 3.0//EN" "http://mybatis.org/dtd/mybatis-3-config.dtd">
    <configuration>
        <settings>
            <setting name="mapUnderscoreToCamelCase" value="true" />
            <setting name="callSettersOnNulls" value="true"/>
        </settings>
    </configuration>
    ```
    - `mapUnderscoreToCamelCase`
        - Mybatis의 DTO(VO) 리턴 값을 Camel Case로 변환시킴
    - `callSettersOnNulls`
        - `ResultType` 이 `HashMap` 일 때 값이 null인 것이 누락되어 나오는데, null을 포함시켜 return 하게 한다.

    <br/>

    * **참고** 💡

        - 공부하기 전엔 잘 몰라서 위 `MySQLConfig.java` 코드에 아래 코드도 적어줬었음
        - 지금은 필요 없어서 지웠지만 참고!
         
            ```
            @Bean
            public SqlSessionTemplate sqlSessionTemplate(SqlSessionFactory sqlSessionFactory )  throws Exception {
                final SqlSessionTemplate sqlSessionTemplate = new SqlSessionTemplate(sqlSessionFactory);
                return sqlSessionTemplate;
            }
            ```
        - 이 `SqlSessionTemplate` 은 MyBatis 쿼리문을 수행하는 하나의 방식으로, 현 프로젝트에선 쓰이지 않음 (지금 프로젝트는 MapperInterface 방식을 사용 중 - `~Mapper.xml` 에 쿼리문 적어주는 방식)
        - `SqlSessionTemplate`은 DAO 에 직접 `SqlSessionTemplate` 객체를 선언하고 의존 주입하여 쿼리문을 수행하는 방식이다.
        - MyBatis 3.0 이전에 쓰였다고 함
        - 예)

            ```
            public class UserService {
                private final SqlSession sqlSession;
                public UserService(SqlSession sqlSession) {
                    this.sqlSession = sqlSession;
                }
                public void insertUsers(List<User> users) {
                    for (User user : users) {
                    sqlSession.insert("org.mybatis.spring.sample.mapper.UserMapper.insertUser", user);
                    }
                }
            }
            ```
        - [SqlSessionTemplate과 MapperInterce 방식의 차이](https://u-it.tistory.com/36)
        - [SqlSessionTemplate 자세히](https://mybatis.org/spring/ko/sqlsession.html)