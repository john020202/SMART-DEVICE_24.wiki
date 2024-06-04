OVERVIEW
========
<br>

* **공공데이터**
* **XML** 
* **Parsing**
* **실습**
-------

## 1. 공공데이터란?

📚 공공 데이터는 정부나 공공 기관의 사업이나 연구의 운영 과정에서 수집된 다양한 데이터를 말합니다. 

이러한 데이터는 국민에게 정보를 제공하고, 의사 결정의 투명성을 높이기 위해 일반 대중에게 개방되어 있습니다. 

대표적인 공공 데이터로는 공영주차장, 관광안내소, 노인정, 초-중학교와 같이 국가가 관리하는 시설의 위치 및 운영 정보, 

농수산물의 수출 정보나 지역별 공시지가 및 주택가격 등이 있습니다.

<br><br>

📒<strong>공공 데이터의 운영<strong>

➡️ 공공 데이터의 운영 주체는 국가별로 다르나, 대부분 전체적인 데이터를 관리하는 포털 사이트의 형태로 운영됩니다. 

➡️ 한국의 경우 공공데이터포털(https://www.data.go.kr/) 을 통해 공공 데이터에 접근할 수 있으며, 


➡️ 공공 데이터 포털은 [API](https://terms.naver.com/entry.naver?docId=1179553&ref=y) 를 통해 데이터를 요청할 수 있으며, 

➡️ 다양한 형식의 데이터를 표준화된 형태로 확인할 수 있습니다.

➡️ 또한 정보공개포털이나 인허가시스템을 통해 데이터 제공 기관별 접근도 가능합니다. 

공공 데이터 제공 기관은 데이터를 누구나 쉽게 접근할 수 있도록 간편화된 시스템을 구축하여 데이터 리터러시를 높이고, 국민의 알 권리를 충족시켜야 합니다. 


최근에는 각 기관에서 공공 데이터를 활용한 해커톤(Hackathon)이나 시각화 경진대회 등을 개최하여, 데이터 분석 기술을 활용한 새로운 기회의 창출을 촉진하고 있습니다.

<br><br>

📒<strong>공공데이터 활용 신청<strong>

📚 실습에 앞서 공공데이터를 활용하는 신청방법에 대해서 알아보겠습니다. 

1. <strong>공공데이터포털(https://www.data.go.kr/) 에 접속합니다.

2. <strong>공공데이터를 활용하기 위해서는 아이디가 있어야 합니다. 가입 및 로그인을 합니다.

3. <strong>"미세먼지"라는 키워드를 검색합니다.

<img src = "https://github.com/john020202/SMART-DEVICE_24/assets/91440432/c9ee486d-4838-4223-9c93-4e5bf20479f7" width="500">

<br><br>
4. <strong>"한국환경공단_에어코리아_대기오염정보"라는 Open API 데이터를 활용해 보겠습니다.

<img src = "https://github.com/john020202/SMART-DEVICE_24/assets/91440432/5caf30f0-513f-4d66-b6c8-c0100e29894e" width="500">

<br><br>
5. <strong>오픈 API 상세 화면에서 활용신청 버튼을 클릭합니다.

<img src = "https://github.com/john020202/SMART-DEVICE_24/assets/91440432/6930b980-5140-43cc-8b98-181f43542531" width="600">

<br><br>
6. <strong>활용 목적을 입력합니다.

<img src = "https://github.com/john020202/SMART-DEVICE_24/assets/91440432/29a9a991-a423-4b1b-a10c-095c67dfcf9f" width="600">

<br><br>
7. <strong>라이센스 표기 동의 후, 활용신청 버튼을 클릭합니다. 이 챕터에서는 “측정소별 실시간 측정정보 조회”를 활용합니다.

<br><br>
8. <strong> 승인이 완료되면 “일반 인증키”가 발급된 것을 확인할 수 있습니다. 이 값은 ESP32에서 활용하게 되므로 복사해 둡니다.

<img src = "https://github.com/john020202/SMART-DEVICE_24/assets/91440432/83632b22-1d51-4dc2-90bb-c3eed9df829d" width="600">

<br><br>
9. <strong> "pm10Value, dataTime, pm10Grade"를 활용할 예정입니다.

<img src = "https://github.com/john020202/SMART-DEVICE_24/assets/91440432/dd9bde93-8ef8-4a28-a0b4-43231d4cc51c" width="600">

<br><br>

10. <strong> "3. 측정소별 실시간 측정정보조회" 미리 보기를 클릭하고, "serviceKey"에 복사해 둔 일반 인증키를 붙여 넣어줍니다.
<br><br>
11. <strong> "numOfRows"는 100에서 1로변경하고, 미리 보기 버튼을 클릭합니다.

<img src = "https://github.com/john020202/SMART-DEVICE_24/assets/91440432/ac516ccb-bbf2-4cff-8a5b-636086aaf208" width="600">

<br><br><br>

## 2. XML

📒인터넷 웹페이지를 만드는 HTML을 획기적으로 개선하여 만든 언어이다. 홈페이지 구축기능, 검색기능 등이 향상되었고, 웹 페이지의 추가와 작성이 편리해졌습니다.

1. 확장성 생성 언어(擴張性生成言語)로 번역되며, 1996년 W3C(World Wide Web Consortium)에서 제안했습니다.

2. HTML보다 홈페이지 구축 기능, 검색 기능 등이 향상되었고 클라이언트 시스템의 복잡한 데이터 처리를 쉽게 합니다.

3. 또한 인터넷 사용자가 웹에 추가할 내용을 작성, 관리하기에 쉽게 되어 있습니다.

<br><br><br>

## 3. 파싱(Parsing)

컴퓨터에서 컴파일러가 원시 부호를 기계어로 번역하는 과정의 한 단계로, 각 문장의 문법적인 구성 또는 구문을 분석하는 과정이라 할 수 있습니다

즉 원시 프로그램에서 나타난 토큰(token)의 열을 받아들여 이를 그 언어의 문법에 맞게 구문 분석 트리(parse tree)로 구성해 내는 작업입니다. 

파싱은 크게 하향식 파싱과 상향식 파싱으로 나눌 수 있습니다.

<br><br><br>

## 4. 실습

No.1 OLED 디스플레이에 아이콘 표시

⭐준비물 : ESP32, ESP32 확장 실드, OLED 디스플레이⭐

⭐하드웨어 연결 방법은 아래 그림을 참고합니다.⭐

<img src = "https://github.com/john020202/SMART-DEVICE_24/assets/91440432/6a40e4a9-5b29-4554-8bbd-c5b39eb8a289" width="500">

1. OLED 디스플레이에 아이콘 표시를 위해 이미지를 준비해두고,

2. OLED LCD size가 128×32이므로 아이콘은 32×32로 준비합니다. 그리고 각각의 파일로 저장해 둡니다.

3. 아래 코드를 참곻하여 아두이노 IDE 스케치 editor 창에서 새 탭을 선택합니다. 파일이름을 “images.h”로 정해 줍니다.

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

