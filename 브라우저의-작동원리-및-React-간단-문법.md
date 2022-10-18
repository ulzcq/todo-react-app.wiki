_🥨 교재 172~181p_

## 브라우저 작동원리
HTTP GET 요청을 서버로 전송했을 때 서버로부터 받은 HTML을 브라우저는 두 단계를 거쳐 보여준다

**1. 파싱 : 전처리**
- HTML을 트리 자료구조의 형태인 DOM(Document Object Model)트리로 변환
- CSS의 경우 다운로드 후 CSSOM(Css Object Model)트리로 변환
- 다운로드한 Javascript를 인터프리트, 컴파일, 파싱, 실행

**2. 렌더링**
- DOM 트리(내용)와 CSSOM 트리(디자인)를 합쳐 렌더 트리를 만든다
- 레이아웃을 정한다 : 트리의 각 노드가 브라우저의 어디에 배치될지 결정
- 브라우저 스크린에 렌더트리의 각 노드를 그려준다

> [참고하면 좋은 포스팅](https://poiemaweb.com/js-browser)

## SPA(Single Page Application)
- 브라우저는 최초의 요청 한번으로 페이지 전체를 로드하고, 특정 변경이 발생하는 부분만 Ajax같은 기술로 데이터를 바인딩하는 방식으로 동작한다. 즉 매번 서버에 요청을 해서 새로 페이지를 렌더링 해야했다.
- SPA란 한번 웹 페이지를 로딩하면 새로고침하지 않는 이상 서버에게 새 HTML을 요청하지 않고 자바스크립트가 동적으로 HTML을 재구성해 만드는 클라이언트 애플리케이션을 말한다.
- 이 렌더링 과정을 클라이언트-사이드 렌더링이라고 한다.
- React.js나 Angular.js, Vue.js는 대중적인 SPA 라이브러리/프레임워크 이다.
- SPA의 장점: 효율적인 처리과정과 빠른 속도으로 더 나은 사용성 제공
- SPA의 단점: 처음 화면 로딩시 모든 화면의 정보를 다운로드해야하므로 로딩 시간이 다소 걸림, SEO에 불리. 자바 스크립터트로 인한 DOM 브라우저 성능 저하

▶ 사용자에게 빠른 인터렉션을 제공해야하는 서비스 : SPA를 사용하자

▶ 단순, 간단한 정보를 제공하는 서비스 : 기존 웹사이트 개발 방식을 써도 상관없다.

- 리액트의 index.html은 마지막에 bundle.js를 로딩하는 코드가 있고, bundle.js는 index.js를 포함하고 있다.
- index.js의 일부로 ReactDom.render() 함수가 실행되며 이 함수가 동적으로 html 엘리먼트를 바꿔준다.
- 렌더링 된 하위 엘리먼트는 render() 함수의 매개변수로 들어가는 <App />부분이다.

> [SPA 참고1](https://poiemaweb.com/js-spa), [SPA 참고2](https://paperblock.tistory.com/m/87), [SPA 참고3](https://www.startupcode.kr/company/blog/archives/11)

> 참고: Ajax란 http://www.tcpschool.com/ajax/ajax_intro_basic

## React 컴포넌트
- js함수 또는 클래스 형태로 컴포넌트를 생성할 수 있다.
- 두 코드 모두 js 파일 내에서 html 코드를 사용하는데, 이러한 자바스크립트 확장 문법을 JSX라고 부른다.
- JSX 문법은 Babel 라이브러리가 빌드 시에 js로 번역해준다.
- 컴포넌트는 렌더링 부분인 html과 로직 부분인 js를 포함하는 jsx를 리턴한다.

App이라는 컴포넌트를 js함수로 구현한 예시 App.js

```js
import logo from './logo.svg';
import './App.css';

function App() {
  return (
    <div className="App">
      <header className="App-header">
        <img src={logo} className="App-logo" alt="logo" />
        <p>
          Edit <code>src/App.js</code> and save to reload.
        </p>
        <a
          className="App-link"
          href="https://reactjs.org"
          target="_blank"
          rel="noopener noreferrer"
        >
          Learn React
        </a>
      </header>
    </div>
  );
}

export default App;
```

아래의 index.js에서 App 컴포넌트를 렌더링 한다.

```js
import React from 'react';
import ReactDOM from 'react-dom/client';
import './index.css';
import App from './App';
import reportWebVitals from './reportWebVitals';

const root = ReactDOM.createRoot(document.getElementById('root'));
root.render(
  <React.StrictMode>
    <App />
  </React.StrictMode>
);
```

- import로 컴포넌트를 불러온다.
- ReactDOM은 첫번째 매개변수 `<컴포넌트이름 />` 를 이용해 컴포넌트를 두번째 매개변수의 root 엘리먼트 하위에 추가한다.
- 리액트로 만든 모든 컴포넌트는 root 엘리먼트 하위에 추가된다.

