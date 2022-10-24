## 클라이언트-사이드 라우팅

![image](https://user-images.githubusercontent.com/43891587/196999987-2456aae2-8156-4a81-ab36-203c8bec9250.png)

우리는 클라이언트-사이드 라우팅을 구현할 것이다.

처음 http://localhost:3000 에 접속할 때 필요한 모든 것들이 리액트 애플리케이션에서 브라우저로 반환된다.

로그인 등 서버로 요청이 필요할 때는 클라이언트 코드, 즉 자바스크립트가 라우팅한다.

예를 들어 http://localhost:3000/login을 주소창에 치면 리액트 라우터가 이를 가로챈다. 리액트 라우터는 URL을 해석해 Login 컴포넌트를 렌더링한다. 

Login 페이지를 가져오는 두번째 요청은 인터넷이 끊기더라도 실행된다. 클라이언트 사이드 즉 브라우저 내부에서 실행되고 서버로 아무것도 요청하지 않기 때문이다.

클라이언트-사이드 라우팅은 보편적으로 브라우저가 동작하는 방식인 서버사이드-라우팅과 다르기 때문에 라이브러리가 필요하다.

우리는 react-router-dom을 사용해볼 것이다.


## react-router-dom 설정
cmd를 켜고 라이브러리를 설치한다.

```bash
npm install react-router-dom@6.3.0
```

로그인 컴포넌트 (src/Login.js)를 만들고, 이 컴포넌트로 라우팅하기 위해 src/AppRouter.js 에 라우팅 규칙을 작성한다.

App.Router.js
```js
import React from "react";
import "./index.css";
import App from "./App";
import Login from "/.Login";
import { BrowserRouter, Routes, Route } from "react-router-dom";
import { Typography } from "@mui/material";
import { Box } from "@mui/system";

function Copyright(){
    return (
        <Typography variant="body2" color={textSecondary} align="center">
            {"Copyright ⓒ "}
            fsoftwareengineer, {new Date().getFullYear()}
            {"."}
        </Typography>
    );
};

function AppRouter(){
    return(
        <div>
            <BrowserRouter>
            <Routes>
                <Route path="/" element={<App />}/>
                <Route path="login" element={<Login />}/>
            </Routes>
            </BrowserRouter>
            <Box mt={5}>
                <Copyright />
            </Box>
        </div>
    );
};

export default AppRouter;
```

- react-dom-router의 여러 라우터 컴포넌트 중 하나인 `BrowserRouter`를 사용한다. (298p 참고)
- `<Route>`는 실제 경로를 지정해주기 위한 컴포넌트이다.
- `<Routes>`는 여러 개의 `<Route>`를 관리하고, URL 경로가 바뀌는 경우 등록된 것 중 적합한 `<Route>`를 찾아주는 컴포넌트다.

> 다른 라우터 컴포넌트로는 MemoryRouter, HashRouter, HistoryRouter, NativeRouter, StaticRouter가 존재

경로에 따라 다른 컴포넌트를 실행해주기 위해 **AppRouter를 가장 먼저 렌더링**되도록 Index.js를 수정한다.

```js
import React from 'react';
import './index.css';
import reportWebVitals from './reportWebVitals';
import { createRoot } from 'react-dom/client';
import AppRouter from './AppRouter';

const container = document.getElementById('root');

const root = createRoot(container);

root.render(<AppRouter tab="home "/>);

reportWebVitals();
```

테스트!

![image](https://user-images.githubusercontent.com/43891587/197007803-0899babd-3ddf-4abf-81a1-775ddc7ff3ee.png)


## 접근 거부 시 로그인 페이지로 라우팅하기
API call을 했을 때 다음 경우에는 /login 으로 라우팅해야한다.
-  Access Denied(접근 거부)를 받는 경우
- 로그인하지 않은 경우

두 경우 모두 인증에 실패해 접근 거부된 것이므로 응답의 status 값이 403(forbidden)이 뜰 것이다. 그러니 403이면 로그인으로 리디렉트하면 된다.

ApiService.js 에서 call 메서드의 반환부를 다음과 같이 수정하자.

```
    return fetch(options.url, options).then((response) => {
        if(response.status === 200){
            return response.json();
        } else if(response.status === 403) {
            window.location.href = "/login"; //redirect
        } else {
            Promise.reject(response);
            throw Error(response);
        }
    }).catch((error) => {
        console.log("http error");
        console.log(error);
    });
```