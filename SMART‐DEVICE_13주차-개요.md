OVERVIEW
========
<br>

* **공공데이터**
* **XML** 
* **Parsing**
* **실습**
-------

## 1. 공공데이터란?

📚 공공 데이터는 정부나 공공 기관의 사업이나 연구의 운영 과정에서 수집된 다양한 데이터를 말한다. 

이 데이터는 국민에게 정보를 제공하고, 의사 결정의 투명성을 높이기 위해 일반 대중에게 개방되어 있다. 

대표적인 공공 데이터로는 공영주차장, 관광안내소, 노인정, 초-중학교와 같이 국가가 관리하는 시설의 위치 및 운영 정보, 

농수산물의 수출 정보나 지역별 공시지가 및 주택가격 등이 있다.

<br><br>

📒<strong>공공 데이터의 운영<strong>

➡️ 공공 데이터의 운영 주체는 국가별로 다르나, 대부분 전체적인 데이터를 관리하는 포털 사이트의 형태로 운영된다. 

➡️ 한국의 경우 공공데이터포털(https://data.go.kr)을 통해 공공 데이터에 접근할 수 있으며, 미국의 경우 data.gov(https://data.gov)를 통해 접속할 수 있다. 

➡️ 공공 데이터 포털은 [API](https://terms.naver.com/entry.naver?docId=1179553&ref=y)를 통해 데이터를 요청할 수 있으며, 

➡️ 다양한 형식의 데이터를 표준화된 형태로 확인할 수 있다.

➡️ 또한 정보공개포털이나 인허가시스템을 통해 데이터 제공 기관별 접근도 가능하다. 

➡️ 공공 데이터 제공 기관은 데이터를 누구나 쉽게 접근할 수 있도록 간편화된 시스템을 구축하여 데이터 리터러시를 높이고, 국민의 알 권리를 충족시켜야 한다. 

➡️ 최근에는 각 기관에서 공공 데이터를 활용한 해커톤(Hackathon)이나 시각화 경진대회 등을 개최하여 데이터 분석 기술을 활용한 새로운 기회의 창출을 촉진하고 있다.

<br><br>

📒<strong>공공데이터 활용 신청<strong>

📚 실습에 앞서 공공데이터를 활용하는 신청방법에 대해서 알아보겠습니다. 

1. <strong>공공데이터포털(https://www.data.go.kr/)에 접속합니다.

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

📒인터넷 웹페이지를 만드는 HTML을 획기적으로 개선하여 만든 언어이다. 홈페이지 구축기능, 검색기능 등이 향상되었고, 웹 페이지의 추가와 작성이 편리해졌다.

1. 확장성 생성 언어(擴張性生成言語)로 번역되며, 1996년 W3C(World Wide Web Consortium)에서 제안하였다.

2. HTML보다 홈페이지 구축 기능, 검색 기능 등이 향상되었고 클라이언트 시스템의 복잡한 데이터 처리를 쉽게 한다.

3. 또한 인터넷 사용자가 웹에 추가할 내용을 작성, 관리하기에 쉽게 되어 있다.

<br><br><br>

## 3. 파싱(Parsing)

컴퓨터에서 컴파일러가 원시 부호를 기계어로 번역하는 과정의 한 단계로, 각 문장의 문법적인 구성 또는 구문을 분석하는 과정.

즉 원시 프로그램에서 나타난 토큰(token)의 열을 받아들여 이를 그 언어의 문법에 맞게 구문 분석 트리(parse tree)로 구성해 내는 일이다. 

파싱은 크게 하향식 파싱과 상향식 파싱으로 나눌 수 있다.

<br><br><br>

## 4. 실습

No.1 OLED 디스플레이에 아이콘 표시

⭐준비물 : ESP32, ESP32 확장 실드, OLED 디스플레이⭐

⭐하드웨어 연결 방법은 아래 그림을 참고합니다.⭐

<img src = "https://github.com/john020202/SMART-DEVICE_24/assets/91440432/6a40e4a9-5b29-4554-8bbd-c5b39eb8a289" width="500">

1. OLED 디스플레이에 아이콘 표시를 위해 이미지를 준비해두고,

2. OLED LCD size가 128×32이므로 아이콘은 32×32로 준비합니다.  그리고 각각의 파일로 저장해 둡니다.

3. 아두이노 IDE 스케치 editor 창에서 새 탭을 선택합니다. 파일이름을 “images.h”로 정해 줍니다.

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

No.2

📖 간단한 예제를 통해 OLED 디스플레이에 문자를 출력하는 법을 알아보겠습니다.
<br><br>
⭐준비물 : ESP32, ESP32 확장 실드, OLED 디스플레이⭐

⭐하드웨어 연결 방법은 아래 그림을 참고합니다.⭐

<img src = "https://github.com/john020202/SMART-DEVICE_24/assets/91440432/673be8ce-e4ea-4f6b-9632-1deda5548cb0" width="500">

<br><br>

➡️ 시작에 앞서 Adafruit_SSD1306 라이브러리와 Adafruit_GFX 라이브러리 두 가지 라이브러리를 설치하여 줍니다.

<img src = "https://github.com/john020202/SMART-DEVICE_24/assets/91440432/0f5e36e5-6e96-45c2-bf20-3f826dff4352" width="800">

<br><br>

➡️ 아래 코드를 이용하여 컴파일 해줍니다.

➡️ 코드를 ESP32에 업로드하면 OLED에 문자를 Display합니다.

```c++
#include <Adafruit_GFX.h>
#include <Adafruit_SSD1306.h>

#define SCREEN_WIDTH 128
#define SCREEN_HEIGHT 32

Adafruit_SSD1306 display(SCREEN_WIDTH, SCREEN_HEIGHT, &Wire, -1);

void setup() {
  Serial.begin(9600);

  // OLED 디스플레이 초기화
  if (!display.begin(SSD1306_SWITCHCAPVCC, 0x3C)) {
    Serial.println("SSD1306 오류");
    while (true);
  }

  // OLED 디스플레이 클리어
  display.clearDisplay();
}

void loop() {
  // "Hello, World!"를 크기가 다른 세 개의 텍스트로 표시
  display.clearDisplay();
  
  // 크기 6의 폰트로 텍스트 표시
  display.setTextSize(1);
  display.setTextColor(WHITE);
  display.setCursor(0, 0);
  display.println("SEUNG JUN SONG");

  // 크기 8의 폰트로 텍스트 표시
  display.setTextSize(2);
  display.setTextColor(WHITE);
  display.setCursor(0, 15);
  display.println("202110100");

  display.display();
  delay(2000);
}
```
➡️ 이 코드는 SSD1306 OLED 디스플레이를 사용하여 텍스트를 표시하는 아두이노 스케치입니다.

⭐실행 결과⭐

📖 크기 6의 폰트로 "SEUNG JUN SONG" 이라는 텍스트를 표시 했습니다.

📖 그리고 크기 8의 폰트로 "202110100" 이라는 텍스트를 표시 했습니다.

<img src = "https://github.com/john020202/SMART-DEVICE_24/assets/91440432/831e1321-5859-4f60-adcc-6180aff9ab7f" width="400">
<br><br>
<strong>⭐작동원리와 간단한 코드설명⭐</strong>

      라이브러리를 임포트하고, SSD1306 객체를 생성하여 OLED 디스플레이를 초기화합니다. 
      초기화 후, 디스플레이를 지우고 메인 실행 루프에 진입합니다.

     ➡️ 메인 실행 루프에서는 주기적으로 디스플레이에 텍스트를 표시합니다. 

     ➡️ 먼저 디스플레이를 지우고, 텍스트의 크기와 색상을 설정합니다. 

     ➡️ 그 후, 텍스트의 위치를 지정하고 실제 텍스트를 출력합니다. 마지막으로 디스플레이에 출력된 내용을 갱신하고, 일정 시간 동안 대기합니다.

     ➡️ 이러한 과정을 통해 코드는 OLED 디스플레이에 "SEUNG JUN SONG"과 "202110100"라는 두 개의 텍스트를 표시하며, 이를 2초 간격으로 반복합니다.

---------------------------------------------------------------------------------------------------------------------------------------------------------

No.3

📖 NTP 정보를 활용하여 ESP32에서 시간 동기화를 수행하거나 시간 기반 작업을 수행할 수 있습니다.

📖 현재 시간을 NTP서버에서 받아와 OLED에 표시하는 디지털 시계를 구현하겠습니다.
<br><br>
⭐준비물과 하드웨어 연결 방법 모두 지난 No.2 실습과 동일합니다.⭐

<br><br>
```c++
#include <WiFi.h>  // WiFi 통신을 위한 라이브러리
#include <time.h>  // 시간과 관련된 함수를 위한 라이브러리

#include <Adafruit_GFX.h>      // 디스플레이를 위한 그래픽 라이브러리
#include <Adafruit_SSD1306.h>  // SSD1306 OLED 디스플레이를 위한 라이브러리
// SSD1306 디스플레이 객체 초기화
Adafruit_SSD1306 display = Adafruit_SSD1306(128, 32, &Wire, -1);

const char* ssid = "Wifi5.0";          // 여기에 사용하는 WiFi 네트워크 이름 (SSID)을 입력하세요
const char* password = "102810281028";  // 여기에 사용하는 WiFi 네트워크 비밀번호를 입력하세요

int GMTOffset = 60 * 60 * 9;  // 시간 오프셋 설정, 한국은 UTC/GMT +9입니다.
int daylightOffset = 0;       // 국가에서 서머타임을 사용하는 경우 오프셋 값을 설정하세요.

const String weekDays[7] = { "Sun", "Mon", "Tue", "Wed", "Thu", "Fri", "Sat" };  // 요일 이름 배열

void setup() {
  Serial.begin(115200);  // 디버깅을 위한 시리얼 통신 시작

  // SSD1306 디스플레이 초기화
  if (!display.begin(SSD1306_SWITCHCAPVCC, 0x3C)) {
    Serial.println(F("SSD1306 초기화 실패"));
    while (1)
      ;  // 디스플레이 초기화에 실패하면 프로그램 실행 중지
  }

  delay(2000);                  // 2초 동안 대기
  display.clearDisplay();       // 디스플레이 지우기
  display.setTextSize(1);       // 텍스트 크기를 1로 설정
  display.setCursor(0, 0);      // 커서 위치를 디스플레이 왼쪽 위 모서리로 설정
  display.setTextColor(WHITE);  // 텍스트 색상을 흰색으로 설정

  WiFi.begin(ssid, password);  // 제공된 SSID와 비밀번호를 사용하여 WiFi 네트워크에 연결
  while (WiFi.status() != WL_CONNECTED) {
    delay(1000);
    Serial.println("Connecting...");
  }

  Serial.println("Connected to Wi-Fi!");
  // 시간 설정을 위한 NTP 서버 설정
  configTime(GMTOffset, daylightOffset, "pool.ntp.org", "time.nist.gov");
}


void loop() {

  // 현재 시간 가져오기
  time_t rawtime = time(nullptr);
  struct tm* timeinfo = localtime(&rawtime);

  // 시리얼 모니터에 날짜 출력
  Serial.print(timeinfo->tm_mday);
  Serial.print("/");
  Serial.print(timeinfo->tm_mon + 1);
  Serial.print("/");
  Serial.print(timeinfo->tm_year + 1900);

  Serial.print(" ");

  // 시리얼 모니터에 시간 출력
  Serial.print("Time: ");
  Serial.print(timeinfo->tm_hour);
  Serial.print(":");
  Serial.print(timeinfo->tm_min);
  Serial.print(":");
  Serial.println(timeinfo->tm_sec);

  // OLED 디스플레이 초기화
  display.clearDisplay();
  display.setTextSize(3);
  display.setTextColor(WHITE);
  display.setCursor(0, 0);

  // 시간 출력
  if (timeinfo->tm_hour < 10)
    display.print("0");
  display.print(timeinfo->tm_hour);

  display.print(":");

  if (timeinfo->tm_min < 10)
    display.print("0");
  display.print(timeinfo->tm_min);

  display.print(":");

  // 초 출력
  display.setTextSize(2);
  display.setCursor(102, 5);

  if (timeinfo->tm_sec < 10)
    display.print("0");
  display.print(timeinfo->tm_sec);

  // 날짜 출력
  display.setTextSize(1);
  display.setCursor(0, 25);
  display.print(timeinfo->tm_mday);
  display.print("/");
  display.print(timeinfo->tm_mon + 1);
  display.print("/");
  display.print(timeinfo->tm_year + 1900);

  display.print(" ");
  display.print(weekDays[timeinfo->tm_wday]);

  // 디스플레이에 표시
  display.display();

  delay(1000);
}
```
➡️ 이 코드는 ESP32를 사용하여 WiFi를 통해 인터넷에서 현재 시간을 가져와 OLED 디스플레이에 시간과 날짜를 표시합니다.

➡️ 상단에 시간을 표시하고 하단에 날짜와 요일을 표시하는 시계로 동작하게 됩니다.

⭐실행 결과⭐

📖 크기 6의 폰트로 "SEUNG JUN SONG" 이라는 텍스트를 표시 했습니다.

📖 그리고 크기 8의 폰트로 "202110100 SSJ" 이라는 텍스트를 표시 했습니다.

<img src = "https://github.com/john020202/SMART-DEVICE_24/assets/91440432/a7181d60-5353-44e9-8279-564e7534e4a3" width="400">
<br><br>
<strong>⭐작동원리와 간단한 코드설명⭐</strong>

     ➡️ ESP32는 WiFi 라이브러리를 사용하여 지정된 WiFi 네트워크에 연결합니다.  

     ➡️ 이후, NTP(Network Time Protocol) 서버를 통해 현재 시간을 가져옵니다. 가져온 시간 정보는 OLED 디스플레이에 표시됩니다. 

     ➡️ 설정 함수(setup)에서는 시리얼 통신을 초기화하고, OLED 디스플레이를 초기화합니다.

     ➡️ WiFi 네트워크에 연결하고, NTP 서버와 동기화하여 현재 시간을 설정합니다.

     ➡️ 메인 실행 루프(loop)에서는 매번 반복됩니다. 루프마다 현재 시간을 가져와 시리얼 모니터에 출력하고, 

     ➡️ OLED 디스플레이에 시간과 날짜를 표시합니다. 이러한 과정을 1초마다 반복합니다.

     ➡️ 따라서 코드는 ESP32를 통해 WiFi에 연결하고, NTP 서버에서 현재 시간을 가져와 OLED 디스플레이에 표시하는 작업을 수행합니다.

