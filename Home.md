## 목표
- 프론트엔드 서버와 백엔드 서버가 분리된 아키텍처에서, 브라우저는 백엔드의 REST API를 이용해 HTTP 요청을 보낸다. 
- 실제 프로덕션에서 애플리케이션을 운영하기 위해 필요한 기술과 애플리케이션을 스케일링하기 위한 몇 가지 기술 구현 (로드 밸런서, 오토 스케일링 그룹, 도메인 등록 및 HTTPS 설정)
- jwt와 oath2 학습

## 새로 알게 된 것
- CLI는 운영체제 의존성이 낮다. (데스크톱 애플리케이션의 GUI는 보통 운영체제마다 다르다)
- 우리가 만들 FE 애플리케이션은 FE 클라이언트(React.js 애플리케이션)를 반환하는 역할만을 맡는 서버가 있다. 이런 방식으로 FE,BE를 분리할 수 있다.
- REST API를 구현하고 FE를 분리하는 것은 이후 마이크로서비스아키텍처(msa)로 서비스를 확장하는 데 용이하다.
- 서버 app은 보통 http 응답바디에 요청 처리결과를 보낸다(html 등)
- JSON(JavaScript Object Notation) : 오브젝트를 표현하기 위한 문자열. 이름은 왜? 자바스크립트랑 오브젝트 생성 형식이 같아서.
- 서비스에서 컨트롤러로 exception을 날릴 때 DB 내부 로직을 캡슐화 하기 위해 e를 리턴하지 않고 새 exception 오브젝트를 리턴 (이유를 몰랐는데 이거였군..!)
- 서비스의 데이터 수정/삭제 메서드에서 핵심로직 실행 후, 새로 데이터 조회 메서드를 호출과 동시에 반환하면 자동으로 리스트가 갱신됨!
- [React 설치 및 Front end 개발 환경 세팅](https://github.com/ulzcq/todo-react-app/wiki/React-%EC%84%A4%EC%B9%98-%EB%B0%8F-Front-end-%EA%B0%9C%EB%B0%9C-%ED%99%98%EA%B2%BD-%EC%84%B8%ED%8C%85)
- [브라우저의 작동원리 및 React 간단 문법](https://github.com/ulzcq/rest-todo/wiki/%EB%B8%8C%EB%9D%BC%EC%9A%B0%EC%A0%80%EC%9D%98-%EC%9E%91%EB%8F%99%EC%9B%90%EB%A6%AC-%EB%B0%8F-React-%EA%B0%84%EB%8B%A8-%EB%AC%B8%EB%B2%95)


## 의문점
- 교재 코드에서는 service 레이어의 파라미터로 entity를 받음. 즉 controller가 entity를 사용함. 대신에 final 을 붙여서 전달함으로써 변경안되게 신경쓴 것 같음.

### TO-DO
- 프론트엔드 서비스 개발 182~215
- 서비스 통합 216~235
- 인증 백엔드 통합 237~292
- 인증 프론트엔드 통합
- 프로덕션 배포
- OAuth 2.0와 소셜 로그인 개발