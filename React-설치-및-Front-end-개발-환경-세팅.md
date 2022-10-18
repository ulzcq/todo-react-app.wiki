_🥨 교재 159~215p_

## React.js
- react.js는 자바 스크립트 라이브러리이다.
- 리액트는 node.js를 이용해서 사용할 수 있다. 즉 javaScript로 된 node 서버를 이용해 프론트엔드 서버를 개발하는 것.
> node.js란? 브라우저 밖에서도 자바스크립트를 컴파일 및 실행할 수 있게 해주는 자바스크립트 런타임 환경(이전까지는 브라우저 내에서만 실행 가능했음). Node.js는 구글 크롭의 V8 자바스크립트 엔진을 실행한다.
- npm을 이용해 npmjs에서 node.js 라이브러리를 설치할 수 있다. npm은 node.js를 설치하면 함께 설치된다.
> npm이란 node pakage manager, 즉 node.js의 패키지 관리 시스템을 말한다.
- [node.js 설치](https://nodejs.org/ko/download/releases/) (버전: 16.14.2 LTS)

- window cmd에서 버전확인
```
C:\Users\uzeeni>npm version
{
  npm: '8.5.0',
  node: '16.14.2',
...
}
```
## React Application 생성 및 동작 확인
- 우선 워크 스페이스로 사용할 폴더`uzeeni/study/react-workspace` 를 생성 후 cmd로 해당 경로에 진입한다. 
- npx라는 툴로 리액트 애플리케이션을 생성하자. (이걸 안쓰면 일일히 설정해야함)
```
npx create-react-app todo-react-app
```
- 프로젝트 폴더로 들어가서 애플리케이션 실행
```
cd todo-react-app
npm start
```
![image](https://user-images.githubusercontent.com/43891587/196178608-250ea295-824a-4b7a-bee8-6894019bb3e5.png)
- 리액트는 애플리케이션을 실행하면 자동으로 브라우저를 실행해주며, http://localhost:3000 경로인 것을 확인할 수 있다.
![image](https://user-images.githubusercontent.com/43891587/196178797-9b829785-1006-47bc-b9ed-119fcb1c53b7.png)

## 개발 환경 설정 (feat. Visual Studio Code)
**create-react-app으로 리액트 앱을 설치하면 기본적으로 생성되는 파일**
- package.json : 메타데이터, 사용할 node.js 패키지 목록 포함
- package-lock.json : 각 패키지가 사용할 버전이 명시되는 곳
- node_modules : dependency package가 설치되는 곳

package.json 아래의 원래 버전을
```
  "dependencies": {
    "@testing-library/jest-dom": "^5.16.5",
    "@testing-library/react": "^13.4.0",
    "@testing-library/user-event": "^13.5.0",
    "react": "^18.2.0",
    "react-dom": "^18.2.0",
    "react-scripts": "5.0.1",
    "web-vitals": "^2.1.4"
  },
```
아래와 같이 수정
```
  "dependencies": {
    "@testing-library/jest-dom": "^5.16.4",
    "@testing-library/react": "^12.1.4",
    "@testing-library/user-event": "^13.5.0",
    "react": "^18.0.0",
    "react-dom": "^18.0.0",
    "react-scripts": "5.0.0",
    "web-vitals": "^2.1.4"
  },
```

- 기존 패키지 삭제 후 새 버전을 설치 (여기에서 오류가 나서 그냥 책의 버전대로 변경하지 않았음)
```
remove /s node_modules
del package-lock.json
npm install
```

- material-ui 패키지 설치 (따로 UI를 위한 컴포넌트나 CSS 작성을 하지 않게 해줌)
```
npm install @mui/material@5.6.0 @mui/icons-material@5.6.0
```

- emotion 패키지 설치
```
npm install @emotion/react@11.9.0 @emotion/styled@11.8.1
```

## React Application 패키지 구조
```
react-workspace
└─ todo-react-app
   ├─ package-lock.json
   ├─ package.json
   ├─ public
   │  ├─ favicon.ico
   │  ├─ index.html //가장 처음으로 반환하는 html. 다른 페이지들은 reac.js를 통해 생성하고, index.html의 root 앨리먼트 아래에 동적으로 랜더링됨
   │  ├─ logo192.png
   │  ├─ logo512.png
   │  ├─ manifest.json
   │  └─ robots.txt
   ├─ README.md
   └─ src
      ├─ App.css
      ├─ App.js //기본으로 생성된 리액트 컴포넌트
      ├─ App.test.js
      ├─ index.css
      ├─ index.js //index.html과 함께 가장 처음으로 실행되는 js. 얘가 리액트 컴포넌트를 root 아래에 추가함
      ├─ logo.svg
      ├─ reportWebVitals.js
      └─ setupTests.js
```

### 메모