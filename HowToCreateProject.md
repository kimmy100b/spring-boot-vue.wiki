# How To Create Project

> Intellij 기준

- `Create New Project` 클릭
- `Maven` 클릭
- 프로젝트 `Name`(spring-boot-vue) 지정 후 `finish`
- `pom.xml` 에 아래 코드 추가
    - 기존 `pom.xml`

        ```
        <modelVersion>4.0.0</modelVersion>

        <groupId>org.example</groupId>
        <artifactId>untitled</artifactId>
        <version>1.0-SNAPSHOT</version>
        ```

        - `modelVersion`
            - maven의 pom.xml의 모델 버전
            - 대부분 4.0.0 (2020.12 기준)
        - `groupId`
            - 프로젝트 그룹 ID
            - Java 패키지 이름 규칙을 따름
                - 제어하는 도메인 이름의 반대로 시작
                - ex) com.회사이름. 프로그램이름
                - ex) kr.co.회사이름.프로그램이름
        - `artifactId`
            - 버전 정보를 생략한 `jar` 파일의 이름
        - `version` 
            - 프로젝트 버전
            - `SNAPSHOT`이 붙으면 개발 중이라는 뜻이다


    - 추가할 코드

        ```
        <parent>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-parent</artifactId>
            <version>2.2.4.RELEASE</version>
        </parent>
        ```

        - `spring-boot-starter` 
            - 사전에 미리 정의한 편리한 의존성 조합을 제공하는 Spring Boot Module
            - 프로젝트에 설정해야하는 다수의 의존성들을 포함하고 있음
            - `starter`를 정의해 주는 것만으로 다양한 의존성을 추가한 효과를 볼 수 있음
            - [starter가 포함하고 있는 의존성](https://github.com/spring-projects/spring-boot/tree/v2.4.1/spring-boot-project/spring-boot-starters)
        - `spring-boot-starter-parent` 📌
            - 프로젝트 시작 시기에 다양한 라이브러리들을 사용하게되면 라이브러리 버전간의 충돌문제가 발생할 수 있음
            - Sprign Boot의 `starter`가 의존성 조합을 제공해준다면 `starter-parent`는 해당 의존성 조합간의 충돌 문제가 없는 검증 된 버전정보 조합을 제공함
            - `starter-parent`만 정의해주면 아래 `dependencies`에 입력할 라이브러리들의 버전을 입력하지 않아도 자동 설정된다
            - [starter-parent가 제공하는 버전정보 조합](https://github.com/spring-projects/spring-boot/blob/v2.4.1/spring-boot-project/spring-boot-starters/spring-boot-starter-parent/build.gradle)
        
        ```
        <dependencies>
            <dependency>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-starter-web</artifactId>
            </dependency>
        </dependencies>
        ```

        - `spring-boot-starter-web`
            - Spring 에서 제공하는 의존성으로, Web 개발에 필요한 설정을 제공한다
            - Spring MVC, REST, Tomcat 서버를 내장하고 있다
            - [자세히](https://www.javatpoint.com/spring-boot-starter-web)
        
        ```
        <build>
            <plugins>
                <plugin>
                    <groupId>org.springframework.boot</groupId>
                    <artifactId>spring-boot-maven-plugin</artifactId>
                </plugin>
            </plugins>
        </build>
        ```
        - 빌드 플러그인
        - 실행 가능한 jar파일을 만들어준다
        - [빌드 자세히](https://goddaehee.tistory.com/199)

- 주입한 의존성들이 자동 `import` 되지 않는다면 `ctrl` + `shift` + `o` 
- `src` - `main` - `java` 에 패키지(`com.test`)를 생성 후 `Application.java` 파일 생성
- Spring Framework를 실행시키는 main 파일이다
- 아래와 같이 입력한 후 Run

    ```
    package com.test;

    import org.springframework.boot.SpringApplication;
    import org.springframework.boot.autoconfigure.SpringBootApplication;

    @SpringBootApplication
    public class Application {
        public static void main(String[] args) {
            SpringApplication.run(Application.class, args); // start whole Spring Framework
        }
    }
    ```
    
