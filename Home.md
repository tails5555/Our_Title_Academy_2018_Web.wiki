# 우리들의 제목학원 2018 - Web Client with React.js + Redux


![ota_application_description](https://github.com/tails5555/Our_Title_Academy_2018_Web/blob/master/image/ota_application_description.png)

## Issues

- 2017 겨울방학, 2018 여름방학 React.js 특강 수업 내용을 토대로 Web Application 을 제작합니다.

- React.js 에서 하나의 Application 의 거대한 state 를 props 로 쉽게 접근할 수 있는 Redux 를 활용합니다.

- 모바일에서도 쉽게 접근할 수 있는 반응형 Web Application 을 제작합니다.

## Description

소프트웨어 캡스톤 디자인의 후속 프로젝트 진행을 위한 Web Application Server 제작.

아주 평범한 사진 한 장에 제목을 이용하여 다른 사용자들에게 웃음을 제공하는 Application.

최근 제목학원 App 의 성향 문제에 따른 문제점을 해결하기 위해 이 App 을 관리하는 매니저가 회원이 올린 사진을 허가해야 제목을 올리도록 하여 선정성을 최소한으로 줄이는 Application 을 제작합니다.

## Application Structure

Application 의 간략한 구성은 다음과 같습니다. Server 측에도 기재하였으니 참고 바랍니다.

![Our_Title_Academy_App_Structure](https://github.com/tails5555/Our_Title_Academy_2018_Web/blob/master/image/Our_Title_Academy_App_Structure.png)

## package.json

아래와 같은 Library Module 들이 포함되어 있으니 이용에 참고 하시길 바랍니다.

```
"dependencies": {
    "axios": "^0.18.0",
    "jwt-decode": "^2.2.0",
    "match-sorter": "^2.2.3",
    "query-string": "^6.1.0",
    "react": "^16.4.1",
    "react-dom": "^16.4.1",
    "react-dropzone": "^4.2.13",
    "react-google-charts": "^3.0.3",
    "react-highlight-words": "^0.12.0",
    "react-infinite-scroll-component": "^4.2.0",
    "react-quill": "^1.3.1",
    "react-redux": "^5.0.7",
    "react-router-dom": "^4.3.1",
    "react-scripts": "1.1.4",
    "react-slick": "^0.23.1",
    "react-table": "^6.8.6",
    "redux": "^4.0.0",
    "redux-form": "^7.4.2",
    "redux-promise": "^0.6.0",
    "searchkit": "^2.3.0",
    "sockjs-client": "^1.1.5",
    "stompjs": "^2.3.3"
}
```

## Author

- 강인성([tails5555](http://github.com/tails5555))

## Server References

이 프로젝트에서 이용한 Server 는 Spring Web MVC 를 이용하여 연동하였습니다.

아래 측의 Server Side 를 참고 바랍니다.

[Server Side 참고하기](https://github.com/tails5555/Our_Title_Academy_2018_Server)