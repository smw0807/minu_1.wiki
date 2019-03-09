# 1. 서버 생성 및 실행
웹 서버를 만들 때는 express라는 외부 모듈을 사용함 <br>
'npm install express' 로 설치


`// 모듈 추출`<br>
`var http = require('http');`<br>
`var express = require('express');`<br>
`// 웹 서버 생성`<br>
`var app = express();`<br>
`// 웹 서버 실행`<br>
`http.createServer(app).listen(8085, function () {`<br>
  `console.log(Server Running....);`<br>
`});`


# 2. 미들웨어 
- 미들웨어 : 사용자의 요청을 처리하면서 지나가는 app.use() 메서드의 콜백함수를 미들웨어라 부름
- 미들웨어 종류 : logger, body parser, cookie parser, session, static, router
## static 정적파일 제공
- 정적 파일을 제공할 때 사용하는 미들웨어
- 정적 파일이란 ? : 변환되지 않는 일반 파일 (css파일, js파일 등)
- 동적 파일이란 ? : 요청할 때마다 바뀌는 파일


