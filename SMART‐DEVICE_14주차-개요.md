OVERVIEW
========
<br>

* **REST API** 
* **토양습도센서**
* **실습**
-------

## 1. REST API

📚 REST API (Representational State Transfer Application Programming Interface)는 웹 서비스를 설계하고 개발하기 위한 아키텍처 스타일입니다. 

REST는 네트워크 상에서 자원을 정의하고 자원에 대한 상태를 주고받는 방식을 제공하는 구조입니다.

REST는 클라이언트와 서버 간의 상호 작용을 간소화하고 일관되게 유지하기 위한 일련의 제약 조건을 제공합니다.

REST API는 HTTP 프로토콜을 기반으로 하며, 웹상에서 데이터를 주고받기 위해 널리 사용됩니다.
<br><br>

<strong>REST의 기본 원칙<strong>

    1. 자원 (Resource):

        ● 모든 것은 자원으로 취급됩니다. 예를 들어, 사용자, 사진, 블로그 글 등이 자원이 될 수 있습니다.
        ● 자원은 URI(Uniform Resource Identifier)를 통해 식별됩니다. 예를 들어, http://example.com/users/123는 ID가 123인 사용자 자원을 나타낼 수 있습니다.


    2. 표현 (Representation):

        ● 클라이언트와 서버는 자원의 상태를 주고받기 위해 자원의 표현을 사용합니다.
        ● 표현은 JSON, XML, HTML 등 여러 포맷으로 표현될 수 있습니다. JSON이 가장 많이 사용됩니다.


    3. 상태 전이 (State Transfer):

        ● 클라이언트는 자원을 조작하기 위해 HTTP 메서드를 사용합니다.
        ● 대표적인 HTTP 메서드로는 GET, POST, PUT, DELETE 등이 있습니다.


    4. 무상태성 (Statelessness):

        ● 각 요청은 독립적이어야 하며, 서버는 각 요청을 완전히 이해하기 위해 필요한 모든 정보를 요청에 포함해야 합니다.
        ● 서버는 클라이언트의 상태를 저장하지 않습니다. 즉, 요청 간의 컨텍스트를 서버가 유지하지 않습니다.


    5. 캐시 가능성 (Cacheability):

        ● 응답은 명시적으로 캐시 가능 또는 불가능하도록 표시될 수 있습니다.
        ● 캐시를 통해 성능 향상과 네트워크 트래픽 감소를 기대할 수 있습니다.


    6. 계층화 시스템 (Layered System):

        ● 클라이언트는 중간 서버 (프록시, 게이트웨이 등)를 통과하여 서버와 통신할 수 있습니다.
        ● 이는 시스템의 확장성과 보안성을 향상시킵니다.


    7. 코드 온 디맨드 (Code on Demand, Optional):

        ● 서버는 클라이언트에게 실행 가능한 코드를 전송할 수 있습니다 (예: 자바스크립트).
        ● 이 원칙은 선택 사항입니다.


<strong>HTTP 메서드와 RESTful 연산<strong>

     ● GET: 자원 조회
          ● GET /users/123: ID가 123인 사용자 정보 조회


     ● POST: 자원 생성
          ● POST /users: 새로운 사용자 생성


     ● PUT: 자원 전체 수정 
          ● PUT /users/123: ID가 123인 사용자의 정보 전체 수정


     ● PATCH: 자원 부분 수정
          ● PATCH /users/123: ID가 123인 사용자의 정보 일부 수정


     ● DELETE: 자원 삭제
          ● DELETE /users/123: ID가 123인 사용자 삭제


<img src = "https://github.com/john020202/SMART-DEVICE_24/assets/91440432/921703b0-340f-4793-ae51-b75045345469" width="500">

● 결론

REST API는 클라이언트가 HTTP 메서드(GET, POST, DELETE, PUT)를 사용해 URL을 통해 서버에 요청을 보내면, 

서버가 이를 처리하고 JSON 형식으로 응답을 보내는 방식으로 동작합니다.



<br><br><br>

## 2. 토양 습도 센서

📚토양 습도 센서는 토양의 수분 함량을 측정하는 장치로, 농업, 원예, 환경 모니터링 등 다양한 분야에서 활용됩니다. 

이러한 센서는 토양 내의 물리적, 전기적 특성을 감지하여 토양의 습도 수준을 파악합니다.


<strong> 토양 습도 센서의 작동 원리<strong>

    ● 토양 습도 센서는 전기 전도도 또는 정전 용량을 사용하여 토양의 수분 함량을 측정합니다. 

    ● 전기 전도도 방법에서는 두 개의 전극을 사용하여 토양의 전기 전도도를 측정합니다. 

    ● 토양의 수분 함량이 높을수록 전기 전도도가 높아집니다. 정전 용량 방법에서는 두 개의 전극 사이에 있는 정전 용량을 측정합니다. 

    ● 토양의 수분 함량이 높을수록 정전 용량이 높아집니다.



<br><br><br>

## 3. 실습

No.1 토양 센서값 읽기

⭐준비물 : ESP32, ESP32 확장 실드, 토양 습도 센서⭐

⭐하드웨어 연결 방법은 아래 그림을 참고합니다.⭐

<img src = "https://github.com/john020202/SMART-DEVICE_24/assets/91440432/835985cf-2447-4790-becb-880a8e639cd9" width="500">
<br><br>
📚이 코드는 토양 습도 센서를 사용하여 토양의 습도를 측정하는 코드입니다.
 
``` c++
/*
# 0 ~1500 건조한 토양
# 1500~2000 정상 습토
# 2000이상 물속
*/
const int soilSensorPin = 34;

void setup(){
 Serial.begin(115200);
}

void loop(){
 Serial.print("토양 습도 센서 값:");
 Serial.println(analogRead(soilSensorPin));
 delay(1000);
}
```
⭐실행 결과⭐

<img src = "https://github.com/john020202/SMART-DEVICE_24/assets/91440432/bee93749-8879-453d-9c16-92b03acc108e" width="500"> 

<strong>⭐작동원리와 간단한 코드설명⭐</strong>

      ● setup() 함수에서는 시리얼 통신을 초기화합니다. Serial.begin(115200) 명령어는 시리얼 통신의 속도를 115200bps로 설정합니다.

      ● loop() 함수에서는 토양 습도 센서의 값을 읽어 시리얼 모니터에 출력합니다. 
      ● analogRead(soilSensorPin) 명령어는 토양 습도 센서의 값을 읽어 반환합니다. 읽은 값은 0부터 1023까지의 범위를 가질 수 있습니다.

     ➡️ 토양수분 센서는 토양의 수분이 어느 정도인지 판단할 때 사용되는 센서입니다.   

     ➡️ 두 개의 전극 부분을 토양에 꼽도록 되어 있으며 수분함량에 따라 달라지는 저항의 변화를 감지합니다. 

     ➡️ 프로브의 패드는 전류가 토양을 통과하도록 허용 한 다음 저항 값을 가져와 수분 값을 측정합니다.

---------------------------------------------------------------------------------------------------------------------------------------------------------

No.2 토양 센서 값을 카카오톡 메세지로 보내겠습니다.

<strong>1. 카카오톡 개발자 사이트 가입<strong>

<strong>2. 앱 등록 및 정보설정<strong>

    • 앱등록 후 REST API키 복사

    • ‘Web플랫폼 등록’

    • 카카오톡 로그인 활성화

    • Redirect URL에 “https://www.example.com/oauth”를 저장

    • “동의항목” 메뉴 -> “카카오톡 메시지 전송” 항목 설정

    • “선택 동의”로 선택 저장

<strong>3. Access 토큰 발급 받기<strong>

    • 카카오 로그인 요청

    • 동의하기 화면에서 동의하고 계속하기

    • Redirect URI로 인가 코드(Authorization code) 전달받기

    • Refresh 토큰 및 Access 토큰 받기

<br><br>
<strong>1. 카카오톡 개발자 사이트 가입<strong> https://developers.kakao.com/

<img src = "https://github.com/john020202/SMART-DEVICE_24/assets/91440432/ec8a6809-1b59-4c28-86c6-01356ca9026f" width="500">

<br><br>

<strong>2. 앱 등록 및 정보설정<strong>

• 애플리케이션 추가하기

• REST API키 복사해 두기

<img src = "https://github.com/john020202/SMART-DEVICE_24/assets/91440432/7f23acaf-739d-402b-9219-a2e2b6aba6e2" width="800">

<br><br>

<strong>3. 앱 등록 및 정보설정<strong>

• ‘Web플랫폼 등록’

• 사이트 도메인 등록 (http://localhost 기본 도메인으로 등록.)

<img src = "https://github.com/john020202/SMART-DEVICE_24/assets/91440432/a2897548-a1cb-4fa8-b7e1-fe3eae0f9995" width="800">

<br><br>

<strong>4. 앱 등록 및 정보설정<strong>

• 카카오톡 로그인 활성화
• Redirect URL에 “https://www.example.com/oauth”를 저장

<img src = "https://github.com/john020202/SMART-DEVICE_24/assets/91440432/462226b2-6f44-404f-b2f3-f36bb0f8cbe2" width="800">

<br><br>

<strong>5. 앱 등록 및 정보설정<strong>

• “동의항목” 메뉴 -> “카카오톡 메시지 전송” 항목 설정

• “선택 동의”로 선택 저장

<img src = "https://github.com/john020202/SMART-DEVICE_24/assets/91440432/5a1856cf-dd4b-4c9b-9b3c-773ae5efe97c" width="800">

<br><br>

<strong>6. Access 토큰 발급 받기<strong>

• Redirect URI로 인가 코드(Authorization code) 전달받기

• https://kauth.kakao.com/oauth/authorize?response_type=code&client_id=??????????????????????&redirect_uri=https://www.example.com/oauth

• 위에 URI는 Auth code를 받기 위한 URI입니다. 

• "???" 부분 지우시고 REST API키 입력후 주소창에 검색하시면, 주소창에 쿼리 스트링으로 코드 값 받으실 수 있습니다.

• 브라우저 주소창에서 code= 이후의 값을 복사해 둡니다.

<img src = "https://github.com/john020202/SMART-DEVICE_24/assets/91440432/178fa548-936c-45ee-83ff-405a51a228d6" width="800">

<br><br>

<strong>7. Access 토큰 발급 받기<strong>

• Access 토큰 발급 받기

• Refresh 토큰 및 Access 토큰 받기

방법 1 : curl명령

윈도우즈 cmd창을 열어 명령 프롬프트에 아래 명령어를 입력해 줍니다.

각 명령어에 발급받은 앱 키들을 차례대로 {REST_API_KEY} {REDIRECT_URI} {AUTHORIZE_CODE}블럭에 기재합니다.

```cmd
curl -v -X POST "https://kauth.kakao.com/oauth/token" -H "Content-Type: application/x-wwwform-urlencoded" -d "grant_type=authorization_code" -d "client_id=${REST_API_KEY}" --dataurlencode "redirect_uri=${REDIRECT_URI}" -d "code=${AUTHORIZE_CODE}"
```
• cmd창에 명령어를 입력한 후에 acess 토큰과 refresh 토큰을 복사 해 둡니다.

<img src = "https://github.com/john020202/SMART-DEVICE_24/assets/91440432/ab9897c7-26de-479f-84d5-b2465b4d0f26" width="800">
<br><br>









```c++

```

⭐실행 결과⭐

<img src = "https://github.com/john020202/SMART-DEVICE_24/assets/91440432/bade95d5-e1a5-4ad4-9a63-7eccceaf3bad" width="400">
<br><br>
<strong>⭐작동원리와 간단한 코드설명⭐</strong>

      이 코드는 아두이노를 사용하여 WiFi를 통해 외부 서버에서 미세먼지 데이터를 받아와 OLED 디스플레이에 표시하는 예제입니다. 
      주요 작업은 WiFi 연결, HTTP 요청을 통해 데이터를 받아오기, 데이터를 파싱하여 디스플레이에 출력하는 것입니다.

     ➡️ 아두이노 보드가 WiFi에 연결되고 OLED 디스플레이가 초기화됩니다. 

     ➡️ 매 30분마다 지정된 서버에 HTTP 요청을 보내 미세먼지 데이터를 받아옵니다.

     ➡️ 받아온 데이터를 파싱하여 날짜, 시간, 미세먼지 농도 및 등급을 추출합니다.

     ➡️ 등급에 따라 적절한 아이콘을 디스플레이에 출력하고, 날짜, 시간, 미세먼지 농도를 표시합니다.

     ➡️ 이 -+과정은 loop 함수 내에서 반복되어 주기적으로 화면이 업데이트됩니다.

