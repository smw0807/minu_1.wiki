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
- 미들웨어는 위에서 아래 순으로 실행하기 때문에 순서로 인해 문제가 발생하지 않도록 조심해야함!!
## static 정적파일 제공
- 정적 파일을 제공할 때 사용하는 미들웨어
- 정적 파일이란 ? : 변환되지 않는 일반 파일 (css파일, js파일 등)
- 동적 파일이란 ? : 요청할 때마다 바뀌는 파일
- express.static() 메서드를 app.use() 메서드의 매개변수로 넣으면됨
- express.static() 메서드의 매개변수에는 제공할 파일이 들어있는 폴더 이름을 입력
`app.use(express.static('web'));`

## router
- 사용자의 요청에 따라 사용자가 필요한 정보를 제공하는 것을 '라우트(route)한다'라고 표현
- 위의 기능을 수행하는 미들웨어
- static 미들웨어와는 다르게 app 객체의 속성이라는 것을 주의!
`app.use(app.router);`
- 버전 업으로 `app.use(app.router);`이 선언 하지않고 그냥 사용가능 선언은 옛날 방식
- GET, POST, PUT, DELETE, ALL 메서드를 사용할 수 있음 (app.all() -> 클라이언트의 모든 요청을 처리)

## 응답과 응답 형식
- HTML, JSON, XML 등의 형식으로 사용 가능
- response.send() 메서드의 매개변수에 넣으면 됨
- HTML 형식은 스크립트 안에서 문자열을 직접 조합하지말고 템플릿 엔진을 사용하는게 좋음
- JSON 형식은 send() 메서드에 json 형식의 매서드를 넣어주면됨<br>
(크롬 웹 스토어에서 JSON Formatte 확장 프로그램을 이용하면 json 문자열이 정렬됨 <br>
https://chrome.google.com/webstore/detail/json-formatter/bcjindcccaagfpapjjmafapmmgkkhgoa?utm_source=InfinityNewtab)
- XML 형식은 respons.type() 메서드로 데이터 응답 형식을 지정해 주어야 함 <br>
send() 메서드는 HTML, JSON 형식으로 데이터를 제공하는 기능만 있음<br>
그냥 html 형식 처럼 output += '~~~'; 이런 식으로 조합해서 실행해도 화면에는 나오지만 <br>
인터넷 익스플로러에서만 xml 형식의 문자열을 xml 형식으로 출력하고<br>
다른 웹 브라우저의 경우 그냥 글자만 출력됨<br>
why?<br>
Content-Type 속성이 "text/html"로 되어 있기 때문<br>
이게 중요한 이유는 <br>
**jQuery를 포함한 대부분의 라이브러리는 요청을 완료하고 Content-Type 속성을 확인해 어떤 형식의 데이터를 수신했는지 알아냄**<br>
따라서 되도록 맞춰주는 것이 좋음<br>
xml 형식은 response.type("text/xml");을 입력해주면됨

## 요청과 요청 매개변수
- 서버는 클라이언트에게 파일 또는 문자열을 제공함으로써 정보를 제공
- 일반 요청 매개변수 추출 : request.param() 메서드 사용<br>
http://ipaddress:port/path?key1=value1&key2=value2 이런 식으로 사용
- 동적 라우트 요청 매개변수 <br>
경로에서 변할 수 있는 부분을 지정하고 라우트함 <br>
http://ipaddress:port/path/:keyword.... <br>
이렇게 동적으로 변할 수 있는 부분을 처리하는 라우트를 동적 라우트라 부름<br>
동적 라우트에 사용한 식별자를 request.param() 메서드의 매개변수로 넣어 값을 추출할 수 있음<br>
`all.all('/parameter/:id', function (request, response) {`<br>
  `var id = request.param('id');`<br>
  `response.send(id);`<br>
`});`<br>
http://ipaddress:port/path/test.... <br>
http://ipaddress:port/path/test1.... <br>
http://ipaddress:port/path/test3.... <br>
이런식으로 사용이 가능

## 요청 방식
- 웹에는 다음과 같은 요청 방식이 있다 <br>
GET : 자원 조회 / POST : 자원 추가 / PUT : 자원 수정 / DELETE : 자원 삭제 <br>
HEAD : 자원의 메타 데이터 조회 / OPTIONS : 사용 가능한 요청 방식 조회 / TRACE : 테스트 목적의 데이터 조회 <br>
CONNECT : 연결 요청 <br>

## 데이터 조회
- app.get(); 을 이용 <br>
`app.get('/products/:id', function (request, response) {`<br>
`    var id = Number(request.param('id'));`<br>
`   `<br>
`    if (isNaN(id)) {`<br>
`        //오류 : 잘못된 경로`<br>
`        response.send({`<br>
`            error: '숫자를 입력하세요!'`<br>
`        })`<br>
`    } else if (items[id]) {`<br>
`        //정상`<br>
`        response.send(items[id]);`<br>
`    } else {`<br>
`        response.send({`<br>
`            error: '존재하지 않는 데이터 입니다.!'`<br>
`        })`<br>
`    }`<br>
`});`<br>

## 데이터 추가
 


