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

📚 토양 습도 센서는 토양의 수분 함량을 측정하는 장치로, 농업, 원예, 환경 모니터링 등 다양한 분야에서 활용됩니다. 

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

각 명령어에 발급받은 앱 키들을 차례대로 {REST_API_KEY} {REDIRECT_URI} {AUTHORIZE_CODE}블럭에 기입합니다.

```cmd
curl -v -X POST "https://kauth.kakao.com/oauth/token" -H "Content-Type: application/x-wwwform-urlencoded" -d "grant_type=authorization_code" -d "client_id=${REST_API_KEY}" --dataurlencode "redirect_uri=${REDIRECT_URI}" -d "code=${AUTHORIZE_CODE}"
```
• cmd창에 명령어를 입력한 후에 acess 토큰과 refresh 토큰을 복사 해 둡니다.

<img src = "https://github.com/john020202/SMART-DEVICE_24/assets/91440432/ab9897c7-26de-479f-84d5-b2465b4d0f26" width="800">
<br><br>
📚 발급받은 REST API KEY, Access token, Refresh token을 아래 아두이노 코드에 기입합니다.

```c++
#include <WiFi.h>
#include <HTTPClient.h>

const char *ssid = "Wifi5.0";          // 사용하는 WiFi 네트워크 이름 (SSID)
const char *password = "102810281028";  // 사용하는 WiFi 네트워크 비밀번호

const String rest_api_key = "REST API KEY"; 
String access_token = "Access token";
String refresh_token = "Refresh token";

#define MsgSendInterval 3600 // 60 * 60 초, 즉 한시간 간격으로 전송
long timeout = 3600;  //시간을 초로 나타냄
int sensorValue = 0;
int sensorPin = 34; // 토양 습도 센서 핀

void setup() {
  Serial.begin(115200);

  WiFi.begin(ssid, password);
  Serial.println("Connecting");
  while (WiFi.status() != WL_CONNECTED) {
    Serial.print(".");
    delay(1000);
  }
  Serial.print("\nConnected to WiFi : ");
  Serial.println(WiFi.localIP());
}
void loop() {
  if (timeout++ > MsgSendInterval)  // 1시간(60 * 60)에 1번씩 전송
  {
    if (isAccessTokenExpired() == true) { //access token 만료 여부 확인
      if (update_access_token() == false) { // access token 재발급
        Serial.println("Access token update failed");
      }
    }
    sensorValue = analogRead(sensorPin);//토양 센서값 읽기
    send_message();
    timeout = 0;
  }

  delay(1000);
}


// str문자열에서 start_string와 end_string사이의 문자열을 추출하는 함수
String extract_string(String str, String start_string, String end_string) {
  int index1 = str.indexOf(start_string) + start_string.length();
  int index2 = str.indexOf(end_string, index1);
  String value = str.substring(index1, index2);
  return value;
}

bool isAccessTokenExpired() {
  HTTPClient http;
  bool returnVal = true;
/*
curl -v -X GET "https://kapi.kakao.com/v1/user/access_token_info" \
  -H "Authorization: Bearer ${ACCESS_TOKEN}"
*/
  if (!http.begin("https://kapi.kakao.com/v1/user/access_token_info")) {
    Serial.println("\nfailed to begin http\n");
  }
  http.addHeader("Authorization", "Bearer " + access_token);

  int httpCode = http.GET();

  // httpCode will be negative on error
  if (httpCode > 0) {
    // file found at server
    if (httpCode == HTTP_CODE_OK) {
      String payload = http.getString();
      Serial.println(payload);
      String expireT = extract_string(payload, "\"expires_in\":", ",");
      Serial.println(expireT.toInt());
      if (expireT.toInt() > 0) {
        returnVal = false;
      } else {
        returnVal = true;
      }
    }
  } else {
    Serial.printf("[HTTP] GET... failed, error: %s\n", http.errorToString(httpCode).c_str());
  }
  http.end();
  return returnVal;
}

void send_message() {
  HTTPClient http;
  String url = "https://kapi.kakao.com/v2/api/talk/memo/default/send";
  if (!http.begin(url)) {
    Serial.println("\nfailed to begin http\n");
  }
  http.addHeader("Authorization", "Bearer " + access_token);
  http.addHeader("Content-Type", "application/x-www-form-urlencoded");

  int http_code;
  /*
   template_object={
        "object_type": "text",
        "text": "텍스트 영역입니다. 최대 200자 표시 가능합니다.",
        "link": {
            "web_url": "https://developers.kakao.com",
            "mobile_web_url": "https://developers.kakao.com"
        },
        "button_title": "바로 확인"
    }
    */
  String data = String("template_object={") + 
                String("\"object_type\": \"text\",") + 
                String("\"text\": \"") + String("토양 센서 값 :") + 
                String(sensorValue) +  //토양 센서 값
                String("\",\"link\": {}}"); //link가 없으면 오류메세지 받음
  Serial.println(data);
  http_code = http.POST(data);
  Serial.print("HTTP Response code: ");
  Serial.println(http_code);

  String response;
  if (http_code > 0) {
    response = http.getString();
    Serial.println(response);
  }

  http.end();
}

/*
curl -v -X POST "https://kauth.kakao.com/oauth/token" \
 -H "Content-Type: application/x-www-form-urlencoded" \
 -d "grant_type=refresh_token" \
 -d "client_id=${REST_API_KEY}" \
 -d "refresh_token=${USER_REFRESH_TOKEN}"
*/
bool update_access_token() {
  HTTPClient http;
  bool retVal = false;

  String url = "https://kauth.kakao.com/oauth/token";
  String new_refresh_token = "";
  if (!http.begin(url)) {
    Serial.println("\nfailed to begin http\n");
  }
  http.addHeader("Content-Type", "application/x-www-form-urlencoded");
  int http_code;
  String data = "grant_type=refresh_token&client_id=" + rest_api_key + "&refresh_token=" + refresh_token;
  Serial.println(data);
  http_code = http.POST(data);
  Serial.print("HTTP Response code: ");
  Serial.println(http_code);

  String response;
  if (http_code > 0) {
    response = http.getString();
    Serial.println(response);
    access_token = extract_string(response, "{\"access_token\":\"", "\"");
    new_refresh_token = extract_string(response, "\"refresh_token\":\"", "\"");
    //만료 1개월전부터 갱신되므로 data가 없을 수도 있음
    if (new_refresh_token != "") {
      refresh_token = new_refresh_token;
    }
    retVal = true;
  } else {
    retVal = false;
  }
  http.end();
  return retVal;
}
```

⭐실행 결과⭐

• 토양 센서 값이 일정한 시간 간격으로 카카오톡 메세지로 전송되는 것을 확인할 수 있습니다.

<img src = "https://github.com/john020202/SMART-DEVICE_24/assets/91440432/3f8466df-879c-4b35-aaed-b98840ae40ef" width="300">

<br><br>

<strong>⭐작동원리와 간단한 코드설명⭐</strong>

      Loop

        • 1시간 간격으로 토양 습도 센서 값을 읽어옵니다.
        • 액세스 토큰이 만료되었는지 확인합니다.
        • 만료되었다면 액세스 토큰을 업데이트합니다.
        • 토양 습도 센서 값을 서버에 전송합니다.
        • 1시간 후에 다음 값을 전송합니다.


      함수

        • extract_string(): 지정된 문자열 사이의 부분 문자열을 추출합니다.
        • isAccessTokenExpired(): Kakao API에 GET 요청을 보내어 액세스 토큰이 만료되었는지 확인합니다.
        • update_access_token(): Kakao API에 POST 요청을 보내어 액세스 토큰을 업데이트합니다.
        • send_message(): POST 요청을 보내어 토양 습도 센서 값을 서버에 전송합니다.


      HTTP 요청

      이 코드는 HTTPClient 라이브러리를 사용하여 Kakao API에 HTTP 요청을 보냅니다.

        • GET /v1/user/access_token_info: 액세스 토큰 정보를 가져옵니다.
        • POST /v2/api/talk/memo/default/send: 토양 습도 센서 값을 서버에 전송합니다.
        • POST /oauth/token: 액세스 토큰을 업데이트합니다.


이 코드는 WiFi와 HTTP 프로토콜을 사용하여 토양 습도 센서 값을 서버에 전송합니다. 액세스 토큰이 만료되면 업데이트를 하고, 토양 습도 센서 값을 서버에 전송합니다.



