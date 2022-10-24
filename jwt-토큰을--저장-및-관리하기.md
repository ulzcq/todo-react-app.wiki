## 로컬 스토리지를 이용한 액세스 토큰 관리
- 웹 스토리지를 이용하면 사용자의 브라우저에 데이터를 key-value 형태로 저장할 수 있다.
  - 세션 스토리지 : 브라우저를 닫으면 사라짐
  - 로컬 스토리지 : 브라우저를 닫아도 사라지지 않음

![image](https://user-images.githubusercontent.com/43891587/197017580-f0541545-651b-40eb-a103-3f0604a7ce9a.png)

로컬 스토리지는 각 애플리케이션 별로(도메인으로 구분) 따로 저장된다.

![image](https://user-images.githubusercontent.com/43891587/197017681-4316f966-07fc-4940-832f-3e83b3a6255d.png)

로그인 페이지(Login.js)를 수정하고, 로그인 시 ApiService.js의 signin 메서드가 호출되며 로컬스토리지에 토큰을 저장해준다.

ApiService.js

```js
export function signin(userDTO){
    return call("/auth/signin", "POST", userDTO)
    .then((response) => {
        if(response.token) {
            //로컬 스토리지에 토큰 저장
            localStorage.setItem("ACCESS_TOKEN", response.token);
            //token이 존재하는 경우 Todo 화면으로 리디렉트
            window.location.href = "/";
        }
    });
}
```
요청때마다 토큰을 꺼내와 헤더에 추가해주자. 로그인을 제외한 모든 API 콜은 call 메서드로 요청되므로 여기에다 작업한다.
API call을 할 때마다 로컬스토리지에 토큰이 존재하는 경우, 가져와 헤더에 포함시켜준다. 올바른 토큰이면 백엔드는 인증에 성공한다.

ApiService.js

```js
export function call(api, method, request) {
    let options = {
        headers: new Headers({
            "Content-Type": "application/json",
        }),
        url: API_BASE_URL + api,
        method: method,
    };

    const accessToken = localStorage.getItem("ACCESS_TOKEN");
    if (accessToken && accessToken !== null) {
        headers.append("Authorization", "Bearer " + accessToken);
    }
```


## 로그아웃과 글리치 해결

- 로그아웃은 ApiService.js에 signout 함수를 생성하고 로컬스토리지에서 accessToken을 제거하는 로직을 짜면된다. (github 코드 참고)
- 로그인하지 않은 상태에서 "/" 경로에 접속하면 잠깐 todo 리스트 페이지가 보이다가 로그인 화면으로 넘어가는데 이런 것을 UI 글리치 현상이라고 한다.
  - todo 리스트 페이지에서 로그인 페이지로 라우팅하기까지 걸리는 시간 때문에 발생한다고 하며, 이를 방지하기 위해 로딩 중 메시지를 띄우자.
  - ApiService.js에서 loading 변수에 따라 상태를 분기 해 기존 return 로직에 있는 html 컨텐츠를 나누어서 설정한다.
  - 로딩중 페이지를 컴포넌트로 따로 작성해 App에서 사용해도 된다.


## 계정 생성 페이지
- 로그인 하단 링크 클릭 --> 계정 생성 페이지로 라우팅 ---> 계정 생성완료 시 다시 로그인 페이지로 이동
- SignUP.js 컴포넌트 생성
- AppRouter에 SignUp 페이지로 가는 Route 추가