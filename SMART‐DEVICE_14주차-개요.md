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

<br><br><br>

## 4. 실습

No.1 OLED 디스플레이에 아이콘 표시

⭐준비물 : ESP32, ESP32 확장 실드, OLED 디스플레이⭐

⭐하드웨어 연결 방법은 아래 그림을 참고합니다.⭐

<img src = "https://github.com/john020202/SMART-DEVICE_24/assets/91440432/6a40e4a9-5b29-4554-8bbd-c5b39eb8a289" width="500">

1. OLED 디스플레이에 아이콘 표시를 위해 이미지를 준비해두고,

2. OLED LCD size가 128×32이므로 아이콘은 32×32로 준비합니다. 그리고 각각의 파일로 저장해 둡니다.

3. 아래 코드를 참고하여 아두이노 IDE 스케치 editor 창에서 새 탭을 선택하고, 파일이름을 “images.h”로 작성합니다.

<img src = "https://github.com/john020202/SMART-DEVICE_24/assets/91440432/2cc14f1f-ca9f-4e68-955b-ab4ed9cd5dff" width="500">

4. "https://javl.github.io/image2cpp" 이러한 링크를 접속한뒤,

5.  그림 변환 사이트에서 복사해 둔 이미지 코드를 복사해 주고 배열 이름을 “VeryGood”으로 변경해 줍니다.
<br><br>
``` c++
#include <Wire.h>
#include <Adafruit_GFX.h>
#include <Adafruit_SSD1306.h>

#include "images.h"  // 이미지 파일을 포함하는 헤더 파일

#define SCREEN_WIDTH 128  // OLED 디스플레이의 너비 (픽셀 단위)
#define SCREEN_HEIGHT 32  // OLED 디스플레이의 높이 (픽셀 단위)

#define OLED_RESET -1        // 리셋 핀 번호 # (아두이노 리셋 핀을 공유하는 경우 -1)
#define SCREEN_ADDRESS 0x3C  //128x64의 경우 0x3D, 128x32의 경우 0x3C
Adafruit_SSD1306 display(SCREEN_WIDTH, SCREEN_HEIGHT, &Wire, OLED_RESET);

void setup() {
  Serial.begin(115200);

  // SSD1306_SWITCHCAPVCC = 내부적으로 3.3V에서 디스플레이 전압 생성
  if (!display.begin(SSD1306_SWITCHCAPVCC, SCREEN_ADDRESS)) {
    Serial.println(F("SSD1306 allocation failed"));
    for (;;)
      ;  // OLED초기화 실패시, 더 이상 진행하지 않음
  }

  // 초기 디스플레이 버퍼 내용을 화면에 표시합니다.
  // 라이브러리는 이를 Adafruit 스플래시 화면으로 초기화합니다.
  display.display();
  delay(2000);  // 2초간 대기

  display.clearDisplay();       // 디스플레이 지우기

  display.drawBitmap(
    0,
    0,
    VeryGood, 32, 32, 1);  // VeryGood 이미지를 디스플레이에 그리기

  display.drawBitmap(
    32,
    0,
    Good, 32, 32, 1);  // Good 이미지를 디스플레이에 그리기

  display.drawBitmap(
    64,
    0,
    Bad, 32, 32, 1);  // Bad 이미지를 디스플레이에 그리기

  display.drawBitmap(
    96,
    0,
    VeryBad, 32, 32, 1);  // VeryBad 이미지를 디스플레이에 그리기

  display.display();
}

void loop() {
}
```
<br><br>
⭐실행 결과⭐

📖 4개의 이미지가 차례로 그려진 것을 확인할 수 있습니다.

<img src = "https://github.com/john020202/SMART-DEVICE_24/assets/91440432/38729ba1-4148-4c91-836e-5c9a574050e0" width="300">
<br><br>
<strong>⭐작동원리와 간단한 코드설명⭐</strong>

      이 코드는 아두이노와 OLED 디스플레이를 사용하여 4개의 이미지를 화면에 출력하는 예제입니다. 
      디스플레이를 초기화하고, 이미지 데이터를 불러와 화면에 그리는 것입니다.

     ➡️ setup() 함수에서 디스플레이를 초기화하고 이미지들을 그린 후,   

     ➡️ loop() 함수는 빈 상태로 유지되어 반복 작업이 수행되지 않도록 합니다. 

     ➡️ images.h 파일에는 각 이미지에 대한 비트맵 데이터가 포함되어 있어야 합니다.

---------------------------------------------------------------------------------------------------------------------------------------------------------

No.2 OLED display에 미세먼지 상태 표시

📖 미세먼지 데이터를 받아 와서 등급을 아이콘으로 그려 주고 미세먼지 값을 표시해 보도록 하겠습니다.

```c++
#include <Wire.h>
#include <Adafruit_GFX.h>
#include <Adafruit_SSD1306.h>

#include <WiFi.h>
#include <time.h>

#include "images.h"  // 이미지 파일을 포함하는 헤더 파일

const char* ssid = "Wifi5.0";          // 사용하는 WiFi 네트워크 이름 (SSID)
const char* password = "102810281028";  // 사용하는 WiFi 네트워크 비밀번호
const int httpPort = 80;

const char* apiKey = "to3tPztQheE1LjCE%2BXYxxQutrDEQVVkbycZTltv7DFfIlcIzjPCBxy6pHUvzZQc8yTXpXac1XEx2r5bs0iDYzg%3D%3D";
const char* version = "&ver=1.3";
const char* server = "apis.data.go.kr";
const char* stationName = "종로구";
const char* returnType = "xml";  //or json
const char* numOfRows = "1";
const char* pageNo = "1";
const char* dataTerm = "DAILY";

WiFiClient client;

#define SCREEN_WIDTH 128  // OLED 디스플레이의 너비 (픽셀 단위)
#define SCREEN_HEIGHT 32  // OLED 디스플레이의 높이 (픽셀 단위)

#define OLED_RESET -1        // 리셋 핀 번호 # (아두이노 리셋 핀을 공유하는 경우 -1)
#define SCREEN_ADDRESS 0x3C  //128x64의 경우 0x3D, 128x32의 경우 0x3C
Adafruit_SSD1306 display(SCREEN_WIDTH, SCREEN_HEIGHT, &Wire, OLED_RESET);

void setup() {
  Serial.begin(115200);

  // SSD1306_SWITCHCAPVCC = 내부적으로 3.3V에서 디스플레이 전압 생성
  if (!display.begin(SSD1306_SWITCHCAPVCC, SCREEN_ADDRESS)) {
    Serial.println(F("SSD1306 allocation failed"));
    for (;;)
      ;  // OLED초기화 실패시, 더 이상 진행하지 않음
  }

  // 초기 디스플레이 버퍼 내용을 화면에 표시합니다.
  // 라이브러리는 이를 Adafruit 스플래시 화면으로 초기화합니다.
  display.display();
  delay(2000);  // 2초간 대기

  WiFi.mode(WIFI_STA);
  WiFi.begin(ssid, password);
  Serial.println("\nConnecting to WiFi");
  while (WiFi.status() != WL_CONNECTED) {
    Serial.print(".");
    delay(1000);
  }
  Serial.println("\nWiFi is connected");

  display.clearDisplay();       // 디스플레이 지우기
  display.setTextSize(1);       // 텍스트 크기를 1로 설정
  display.setCursor(0, 0);      // 커서 위치를 디스플레이 왼쪽 위 모서리로 설정
  display.setTextColor(WHITE);  // 텍스트 색상을 흰색으로 설정

  display.drawBitmap(
    0,
    0,
    VeryGood, 32, 32, 1);  // VeryGood 이미지를 디스플레이에 그리기

  display.display();
}

void loop() {
  String a[3];
  int i = 0;
  String dateNtime;
  String pm10Val;
  String pm10Grade;
  String tmp_str;
  static int IntervalReq = 1800;  // 30분을 초단위로 계산

  if (IntervalReq++ > 1800) {  //30분 간격으로 data요청
    IntervalReq = 0;
    Requesthttp();
  };

  delay(50);
  while (client.available()) {

    String line = client.readStringUntil('\n');
    Serial.println(line);

    i = line.indexOf("</dataTime>");
    if (i > 0) {
      tmp_str = "<dataTime>";
      dateNtime = line.substring(line.indexOf(tmp_str) + tmp_str.length(), i);
      Serial.println(dateNtime);
    }

    i = line.indexOf("</pm10Value>");

    if (i > 0) {
      tmp_str = "<pm10Value>";
      pm10Val = line.substring(line.indexOf(tmp_str) + tmp_str.length(), i);
      Serial.println(pm10Val);
    }

    i = line.indexOf("</pm10Grade>");

    if (i > 0) {
      tmp_str = "<pm10Grade>";
      pm10Grade = line.substring(line.indexOf(tmp_str) + tmp_str.length(), i);
      Serial.println(pm10Grade);
      client.stop();
      display.clearDisplay();
      displayIcon(atoi(pm10Grade.c_str()));  // 등급에 따라 해당 아이콘 그리기
      displayString(dateNtime, pm10Val);     // 날짜 및 시간과 미세먼지 농도 표시
      display.display();
      break;
    }
  }

  delay(1000);
}

void Requesthttp() {
  if (client.connect(server, httpPort)) {
    Serial.println("\nSuccessed connection, and request http protocol");

    // HTTP 요청을 보냄
    client.print(String("Get /B552584/ArpltnInforInqireSvc"));
    client.print(String("/getMsrstnAcctoRltmMesureDnsty?serviceKey="));
    client.print(String(apiKey));
    client.print(String("&returnType=") + String(returnType));
    client.print(String("&numOfRows=") + String(numOfRows));
    client.print(String("&pageNo=") + String(pageNo));
    // URL 인코딩하여 문자열 전송
    client.print(String("&stationName=") + urlencode(String(stationName)));
    client.print(String("&dataTerm=") + String(dataTerm));
    client.print(String(version));
    client.print(String(" HTTP/1.1\r\n"));
    client.print(String("Host: ") + String(server) + String("\r\n"));
    client.print(String("Connection: close\r\n"));
    client.print(String("\r\n\r\n"));
  } else {
    Serial.println("\nfailed connection");
  }
}

void displayString(String dnt, String pmval) {
  display.setCursor(50, 3);
  display.println(dnt.substring(0, 10));  // 날짜를 디스플레이에 출력
  display.setCursor(50, 13);
  display.println(dnt.substring(11));  // 시간을 디스플레이에 출력
  display.setCursor(50, 23);
  display.print(pmval);
  display.println(" ug/m^3");  // 미세먼지 농도를 디스플레이에 출력
}

void displayIcon(int grade) {
  switch (grade) {
    case 1:
      display.drawBitmap(
        0,
        0,
        VeryGood, 32, 32, 1);  // VeryGood 아이콘을 디스플레이에 그리기
      break;
    case 2:
      display.drawBitmap(
        0,
        0,
        Good, 32, 32, 1);  // Good 아이콘을 디스플레이에 그리기
      break;
    case 3:
      display.drawBitmap(
        0,
        0,
        Bad, 32, 32, 1);  // Bad 아이콘을 디스플레이에 그리기
      break;
    case 4:
      display.drawBitmap(
        0,
        0,
        VeryBad, 32, 32, 1);  // VeryBad 아이콘을 디스플레이에 그리기
      break;
  }
}

String urlencode(String str) {
  String encodedString = "";
  char c;
  char code0;
  char code1;
  for (int i = 0; i < str.length(); i++) {
    c = str.charAt(i);
    if (c == ' ') {
      encodedString += '+';
    } else if (isalnum(c)) {
      encodedString += c;
    } else {
      code1 = (c & 0xf) + '0';
      if ((c & 0xf) > 9) {
        code1 = (c & 0xf) - 10 + 'A';
      }
      c = (c >> 4) & 0xf;
      code0 = c + '0';
      if (c > 9) {
        code0 = c - 10 + 'A';
      }
      encodedString += '%';
      encodedString += code0;
      encodedString += code1;
    }
  }
  return encodedString;
}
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

     ➡️ 이 과정은 loop 함수 내에서 반복되어 주기적으로 화면이 업데이트됩니다.

---------------------------------------------------------------------------------------------------------------------------------------------------------

