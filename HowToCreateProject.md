# How To Create Project

> Intellij 기준


## Spring Boot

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
    
## Vue Js

> - npm 설치 되어 있어야함

- 터미널 창에서 아래 명령어 실행

    ```
    npm i -g @vue/cli
    npm i -g @vue/cli-init
    ```
    
    - Vue CLI
        - 기본 vue 개발 환경을 설정해주는 도구
        - 기본적인 vue 프로젝트 세팅을 해주기 때문에 폴더 구조, ESLint, build, webpack 설정 등에 대한 고민을 덜 수 있음
        - CLI
            - 명령 줄 인터페이스(CLI, Command Line Interface)
            - 텍스트 터미널을 통해 사용자와 컴퓨터가 상호 작용하는 방식
        - [자세히](https://cli.vuejs.org/)
    - Vue CLI Init
        - Template을 가져오기 위한 vue init 기능 제공
    
    ```
    // spring boot project 루트에서 진행
    vue init webpack frontend
    ```
    - `vue init template-name project-name`
    - template
        - vue-cli에서는 미리 세팅된 몇가지 템플릿을 제공함
        - [자세히](https://github.com/vuejs-templates)
        - 우린 이 중 `webpack` 템플릿을 사용해 `frontend` 라는 Vue Project 를 생성해줌

    > **UPDATE** 🚀
    > - `vue init` 은 Vue CLI 2.x Template을 가져오기 위한 기능으로 legacy system이 되었다.
    > - Vue CLI 3.x 로 프로젝트를 시작하려면 `vue create`를 사용해야한다.
    > - [Vue CLI 3.x 와 Vue CLI 2.x 차이](AboutVueCli)
    > - `vue create` 설치 후 `npm run serve` 시 `Error: Cannot find module 'vue-loader-v16/package.json'` 이 에러가 난다면, npm 버전 문제이다.
    > - npm을 업데이트하거나 `npm i --save-dev vue-loader-v16`로 해결 가능하다.

- frontend 프로젝트(폴더)로 이동

    ```
    cd frontend
    ```

- Vue 실행

    ```
    npm run dev
    ```

## Connect Spring Boot And Vue Js

> 왜 연동해야하는가?
> - 연동하지 않으면Vue 를 이용해 client 쪽 페이지 구성을 바꿀 때 마다 매번 다시 build 하고, 나온 결과물들을 resources/static으로 이동하는 번거로운 작업을 해야함
> - 개발 서버가 2개라 port 번호도 2개로 나뉘어 지는데, 실제 배포 환경에선 vue 로 작성한 코드들이 빌드되어 정적인 자원으로 바뀌고 요청 받는 서버는 spring 서버 하나가 됨
> - Vue.js 서버에서 proxy 설정을 해서 spring으로 오게될 요청을 모두 Vue.js 서버에서 받고 Spring으로 보내는 설정을 하기로 함
> - 추가로 배포를 편하게 하기 위해 Vue.js 코드의 build 결과물이 저장되는 타겟 디렉토리를 변경하도록 함

> **UPDATE** 🚀
> - 아래는 Vue Cli 2 기준이고 Vue Cli 3는 좀 다르게 해야함.
> - `frontend` 폴더에 `vue.config.js` 파일을 생성 후 아래 코드를 통해 설정 가능
> ```
> module.exports = {
>    outputDir: "../src/main/resources/static",  // 빌드 타겟 디렉토리
>    devServer: {
>        proxy: {
>            '/api': {
>                // '/api' 로 들어오면 포트 8081(스프링 서버)로 보낸다
>                target: 'http://localhost:8081',
>                ws: true,
>                changeOrigin: true
>            }
>        }
>    }
>};
> ```
> - 이 후 `npm run build` 로 빌드 하면 된다.

- 터미널에서 아래 코드를 실행한다

    ```
    npm install request
    npm install path
    ```
    
    - `request`
        - 프론트 쪽에서 백엔드 쪽으로 ajax 를 요청할 떄 사용할 모듈
    - `path` 는 vue.config.js에서 빌드된 결과물을 떨어뜨릴 타겟디렉토리를 설정할 때 필요한 모듈

- `frontend/config/index.js` 의 `build` 를 아래와 같이 수정한다.

    ```
    build: {
        // Template for index.html
        index: path.resolve(__dirname, '../../src/main/resources/static/index.html'),

        // Paths
        assetsRoot: path.resolve(__dirname, '../../src/main/resources/static'),
    ```

    - 위와 같이 설정해주면 Vue.js 에서 작성한 파일들이 build될때 `../../src/main/resources/static` 폴더에 담기게된다
- `npm run build` 로 빌드. 빌드 시 `../../src/main/resources/static`에 정적 폴더와 파일이 결과물이 생성 될 것이다.

> - `http://localhost:8080` 경로로 접근 시 Vue.js 서버 화면을 띄우고 싶다면 `GetMapping('/')`을 설정해 주면 된다.

- `frontend/config/index.js` 의 `port` 을 아래와 같이 수정한다.
    
    ```
    port: 3000
    ```
    
    - Vue.Js 서버 포트를 3000으로 쓰기로 한다

- `frontend/config/index.js` 의 `dev.proxyTable` 을 아래와 같이 수정한다.

    ```
    proxyTable: {
      '/api': {
        target: 'http://localhost:8080',
        ws: true,
        changeOrigin: true
      }
    },
    ```

    - `localhost:3000/api` 요청을 받으면 Spring 포트인 8080으로 넘어가게 하는 설정이다.

- `npm start` 실행 시 3000 포트의 Vue.js 서버가 실행된다