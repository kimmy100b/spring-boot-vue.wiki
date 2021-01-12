# Vue CLI

- **Vue CLI 란?**
    - Command Line Interface(CLI) 기반의 Vue 프로젝트 생성 도구
    - Vue 어플리케이션을 개발할 때 기본적인 폴더 구조, 라이브러리 등을 설정해줌

## 설치

```
npm i -g @vue/cli // vue-cli 3.x
npm i -g vue-cli // vue-cli 2.x
```

## 프로젝트 생성

```
vue create '프로젝트 명' // vue-cli 3.X
vue init webpack '프로젝트 명' // vue-cli 2.X
```

- `vue-cli 2.X` 
    - `eslint`, `unit test`, `night watch` 등 선택을 해줘야함
- `vue-cli 3.X`
    - default(`babel`, `eslint`)를 선택하면 가장 기본적인 설정으로 프로젝트가 생성됨 (추후 옵션 추가 가능)

## 로컬 서버 실행

```
npm run serve // vue-cli 3.x
npm run dev // vue-cli 2.x
```

## node_modules

- `vue-cli 3.x` 
    - `vue create`를 통한 프로젝트 생성 단계에서 함께 설치됨
- `vue-cli 2.x` 
    - 프로젝트 생성 후 `npm install`을 통해 설치함

## 웹팩 설정 파일

- `vue-cli 2.x` 
    - 노출 O
    - `webpack.config.js` 파일이 루트 디렉토리에 있음
- `vue-cli 3.x` 
    - 노출 X
    - `webpack.config.js`이 없으므로 루트 디렉토리에 `vue.config.js`파일을 만들고 설정해줘야함

    ```
    // vue.config.js
    module.exports = {
    // 여기에 옵션을 작성해준다.
    }
    ```

## ES6 이해도

- `vue-cli 3.x` 
    - 필요 O
- `vue-cli 2.x` 
    - 필요 X

