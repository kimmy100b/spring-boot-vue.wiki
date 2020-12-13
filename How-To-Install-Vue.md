# How To Install Vue

> Intellij 기준 (npm 설치 되어있어야함)

- 터미널 창 클릭
- `npm i -g @vue/cli` 입력
- `npm i -g @vue/cli-init` 입력
- `vue init webpack frontend` 입력
- 설정
- `cd frontend` 입력
- `npm run dev` 입력

# Connect Vue.js Client and Spring Boot Server
 
> Intellij 기준

- `index.js` 설정
```
build: {
    // Template for index.html
    index: path.resolve(__dirname, '../../src/main/resources/static/index.html'),

    // Paths
    assetsRoot: path.resolve(__dirname, '../../src/main/resources/static'),
```
- `cd frontend` 입력
- `npm run build` 입력

참고) `http://localhost:8080/#/`에 Vue 페이지가 뜨지 않는다면 `Application.class`에 `GetMapping`이 설정되어있는 지 확인해보기

