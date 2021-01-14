# How To Deploy Project

## Deploy(배포) 전 주의 사항🚨

1. 파일 업로드/다운로드 경로 관련

    - **내용**
        - 개발 당시 파일 첨부 기능의 파일 저장 경로를 편의를 위해 개발자 로컬 컴퓨터 폴더 내로 지정했음

            ```
            // 바탕화면
            String rootPath = FileSystemView.getFileSystemView().getHomeDirectory().toString();
            ```

        - 배포를 위해 외부 서버를 사용한다면 해당 경로를 외부 서버 내 디렉토리로 변경해야한다.
    - **방법**
        1. `application.properties` 에 `file.uploads-path` 따위의 `key`-`value` 를 지정
            
            ```
            file.uploads-path=/resources/uploads
            ```

        2. 파일 저장 메소드가 있는 class (우리 프로젝트에선 Service 쪽)에 `@Value` 를 선언한다.

            ```
            @Value("${file.uploads-path}")
            private String upload-path;
            ```

        3. 해당 path String으로 파일 경로를 설정하면 된다.

            ```
            @Autowired
            ServletContext context;
            ```

            ```
            // 웹 어플리케이션이 실행, 설치 된 곳의 경로 + upload-path 
            String uploadPathStr = request.getServletContext().getRealPath(upload-path);

            Path uploadPath = Paths.get(uploadPathStr).toAbsolutePath();
            if (! new File(uploadPathStr).isDirectory()) { // .isDirectory()만 적어줘도 exist 유무를 확인해줌
              Files.createDirectories(uploadPath);
              Log.info(uploadPath + " 폴더를 생성했습니다.");
            }
            ```

            - 참고
                - 로컬에서 해당 코드를 사용할 경우, 파일이 톰캣의 임시폴터(Temp)에 저장됨
                - 때문에 서버를 껐다켤때마다 업로드한 파일이 사라져버리기 때문에 개발시에만 로컬 경로로 지정한다.
        > - `application.properties` 수정 후 run 이 제대로 되지 않는 현상 해결
        >   - `Starting Application on INNO-A-1155 with PID 3556 (C:\~\~\~\spring-boot-vue\target\classes started by owner in C:\~\~\~\spring-boot-vue)`
        >   - Spring boot를 실행시키고 로그를 보면 위와 같이 `target` 폴더의 프로젝트가 실행되는 걸 확인할 수 있음
        >   - 즉, `build`(`target` 폴더에 프로젝트 산출물 만드는 명령어) 된 결과가 실행되는 것
        >   - `clean`(`target` 폴더 비워주는 명령어) - `build` 하지 않으면 `application.properties` 가 적용되지 않을 수 있음
        >   - `mvn clean`, `mvn build` 한 후 run 해볼 것!
