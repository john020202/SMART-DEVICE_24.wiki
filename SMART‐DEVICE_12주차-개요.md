OVERVIEW
========
<br>

* **Floating Point**
* **NTP** 
* **실습**
* **결론**
-------

## 1. Floating Point

📚 부동 소수점(Floating Point)에 대한 이해
<br><br>
부동 소수점은 컴퓨터 과학 및 공학 분야에서 중요한 개념으로, 실수를 표현하는 데 사용됩니다.
<br><br>
📒<strong>부동 소수점의 개념<strong>

    ➡️ 부동 소수점은 소수점 이하의 숫자를 포함하는 실수를 나타내는 데이터 형식입니다. 

    ➡️ 이는 컴퓨터 메모리에서 소수점을 기준으로 이동하는 형태로 저장됩니다. 

    ➡️ 부동 소수점은 가수와 지수로 구성되며, 이를 통해 실제 값과 크기를 나타냅니다.
<br><br>
📚 <strong>부동 소수점의 구조<strong>

➡️ <strong>가수(Mantissa 또는 Significand): 숫자의 유효 자릿수를 포함하며, 보통 소수점 이하의 숫자가 여기에 저장됩니다.<strong>

➡️ <strong>지수(Exponent): 숫자의 크기를 나타냅니다. 이 지수가 소수점을 이동시켜 숫자의 크기를 조절합니다.<strong>
<br><br>

<strong>부동 소수점은 과학, 공학 및 컴퓨터 그래픽스 분야에서 널리 사용됩니다. 

<strong>이를 통해 실수를 정밀하게 표현하고, 계산을 수행하며, 실세계의 물리적인 수량을 모델링할 수 있습니다.

<strong>부동 소수점 연산에는 반올림 오차나 정밀도 손실과 같은 문제가 있을 수 있습니다. 

<strong>이를 고려하여 프로그래밍하거나 연산을 수행할 때 주의가 필요합니다. 또한, 특정한 상황에서는 다른 데이터 형식을 사용하는 것이 더 적합할 수 있습니다.


<br><br><br>

## 2. NTP

<strong>NTP란 무엇인가?<strong>

📚Network Time Protocol(NTP)은 인터넷을 통해 컴퓨터들 간의 정확한 시간 동기화를 담당하는 프로토콜입니다. 
<br><br>

<strong>NTP의 개념<strong>

📚NTP는 클라이언트-서버 모델을 기반으로 동작하는 프로토콜로, 전 세계적으로 분산된 NTP 서버들을 통해 정확한 시간 정보를 제공합니다. 

📚이를 통해 모든 장치가 동일한 시간을 유지할 수 있습니다.
<br><br>

<strong>NTP의 구조<strong>

📚NTP 시스템은 계층적인 구조를 가지며, 공식 NTP 서버들이 프라이빗한 서버들과 동기화됩니다. 이러한 구조를 통해 시간 정보가 신뢰성 있게 전파됩니다.
<br><br>

<strong>NTP의 사용 사례<strong>

📚NTP는 네트워크, 서버, 클라우드 시스템, IoT 장치 등 다양한 분야에서 사용됩니다. 시간 동기화가 필요한 모든 곳에서 활용됩니다.
<br><br>

<strong>NTP의 중요성<strong>

📚NTP는 네트워크 시스템의 안정성과 신뢰성을 유지하기 위해 중요한 역할을 합니다. 정확한 시간 정보는 네트워크 운영에 있어서 핵심적입니다.
<br><br>

<img src = "https://github.com/john020202/SMART-DEVICE_24/assets/91440432/77d31249-06a1-469f-898b-23d801cce4cf" width="800">
<br><br>
<strong>Stratum 구조</strong>

     NTP는 계층적인 시스템으로 구성되어 있습니다. 

     가장 정확한 시계는 "Stratum 0"으로 분류되며, 이는 원자 시계 또는 GPS 위성 신호와 같은 외부 시계를 가리킵니다. 

     Stratum 0 시계는 전 세계의 주요 시간 기준을 제공합니다. 

     Stratum 0과 동기화된 시계는 "Stratum 1"이 됩니다. 

     이러한 프로세스는 계속하여 반복되며, 더 높은 수준의 Stratum은 더 많은 중간 장치를 통해 시간 신호를 수신합니다.

<br><br>

결론적으로 NTP는 인터넷에서 가장 널리 사용되는 시간 동기화 프로토콜 중 하나로, 

네트워크 시스템의 성능을 향상시키고 안정성을 유지하는 데 중요한 역할을 합니다. 

이를 통해 모든 장치가 동일한 시간을 유지함으로써 효율적인 네트워크 운영이 가능해집니다.
<br><br><br>

## 3. 실습

No.1

📖 아두이노에서 제공하는 IOT 클라우드를 사용해서 온도, 습도 데이터를 모니터링하고 LED를 제어하는 법을 알아보겠습니다.
<br><br>
⭐준비물 : ESP32, ESP32 확장 실드, DH11 온습도 센서, LED 모듈⭐

⭐하드웨어 연결 방법은 아래 그림을 참고합니다.⭐

<img src = "https://github.com/john020202/SMART-DEVICE_24/assets/91440432/ced71175-5434-4806-8fe0-aa115570322b" width="500">

<br><br>

➡️ 아두이노 클라우드 설정을 위해 https://cloud.arduino.cc/에 접속합니다.

➡️ Sign In 완료 후에 오른쪽 상단의 구름 모양 메뉴를 통해 Arduino Cloud 사이트로 이동합니다.

<img src = "https://github.com/john020202/SMART-DEVICE_24/assets/91440432/48929d56-e5aa-4d46-bfd0-b6739dfa0eb7" width="800">

<br><br>

➡️ Thing 탭에서 “CREATE THING” 버튼을 클릭합니다.

<img src = "https://github.com/john020202/SMART-DEVICE_24/assets/91440432/cc3b74f1-9e23-4494-88b1-231531cc4486" width="800">

<br><br>

➡️ 그런 다음 프로젝트의 이름을 입력합니다. 그리고 “ADD VARIABLE” 버튼을 클릭합니다.

<img src = "https://github.com/john020202/SMART-DEVICE_24/assets/91440432/a3db992b-e7ff-4c4a-b1e3-51e1b12c57a2" width="800">

<br><br>

➡️ LED 상태를 제어하기 위한 led_state 변수를 추가합니다.

➡️ 온습도 센서를 모니터링하기 위한 temperature 변수도 추가합니다.

<img src = "https://github.com/john020202/SMART-DEVICE_24/assets/91440432/f73c9b73-e03c-41cc-8355-a19d637abf24" width="800">
<img src = "https://github.com/john020202/SMART-DEVICE_24/assets/91440432/46fb2569-1d29-4e5e-b1f8-9fb99de319df" width="800">

<br><br>


➡️ 우측에 “Associated Device” 섹션에서 “Select Device” 버튼을 클릭합니다.

<img src = "https://github.com/john020202/SMART-DEVICE_24/assets/91440432/3a94088b-aa03-4a3c-b2f5-b698aa8e19ca" width="800">

<br><br>

➡️ SET UP NEW DEVICE”를 선택한 뒤, “Set up a 3rd Party device”를 클릭합니다.

➡️ 그런 다음 Third party device를 선택합니다.

<img src = "https://github.com/john020202/SMART-DEVICE_24/assets/91440432/a34b295e-5d86-4a0d-a160-2147b4dba45b" width="800">

<br><br>


➡️ ESP32를 선택하고 드롭다운 메뉴에서 “DOIT ESP32 DEVKIT V1”을 선택합니다.

➡️ Device는 자신만의 이름으로 정하고 다음으로 진행합니다.

<img src = "https://github.com/john020202/SMART-DEVICE_24/assets/91440432/58fae771-c8ba-4c84-a2cf-bc8e34cddc69" width="800">

<br><br>

➡️ “Device ID”와 “Security Key”를 받게 됩니다. 

➡️ “Security Key”는 이 화면에서만 조회할 수 있으므로 반드시 메모해 주세요.

<img src = "https://github.com/john020202/SMART-DEVICE_24/assets/91440432/54a9d7da-ccb3-4558-b63a-c6ec2633d03d" width="400">

<br><br>

➡️ Network”섹션에서 “Configure”버튼을 클릭합니다.

➡️ 네트워크 이름, 네트워크 암호 및 복사해둔 “Security Key”를 입력합니다. 완료되면 “저장”을 클릭하세요.

<img src = "https://github.com/john020202/SMART-DEVICE_24/assets/91440432/c2fb7d71-c222-4d5f-aceb-11b175cea579" width="800">

<br><br>

➡️ 자동으로 생성된 “Sketch” 탭에 미리 준비된 아두이노 코드를 입력합니다.

➡️ 프로그램을 보드에 업로드하려면 “업로드” 버튼을 클릭하기만 하면 됩니다.

➡️ USB 포트를 통해 스케치를 업로드하려면 Create Agent가 필요합니다.

➡️ 스케치 탭에 진입했을 때 메시지 창에 “Learn More”이 뜬다면 Create Agent가 설치되어 있지 않은 것입니다.

➡️ “Learn More”를 누르면 download 링크를 확인할 수 있습니다.
``` c++
#include "thingProperties.h"
#include "DHT.h"

int led_pin = 23;
int dh11_pin = 13;

DHT dht(dh11_pin, DHT11);

void setup() {
  pinMode(led_pin, OUTPUT);
  dht.begin();
  // Initialize serial and wait for port to open:
  Serial.begin(9600);
  // This delay gives the chance to wait for a Serial Monitor without blocking if none is found
  delay(1500);

  // Defined in thingProperties.h
  initProperties();

  // Connect to Arduino IoT Cloud
  ArduinoCloud.begin(ArduinoIoTPreferredConnection);

  setDebugMessageLevel(2);
  ArduinoCloud.printDebugInfo();
}

void loop() {
  ArduinoCloud.update();
  
  temperature = dht.readTemperature();

  if (isnan(temperature)) {
    Serial.println(F("Failed to read from DHT sensor!"));
    return;
  }
  
  Serial.print(F("Temperature: "));
  Serial.println(temperature);
  
  delay(1000);
}


void onLedStateChange()  {
  // Add your code here to act upon LedState change
  Serial.print("LED state is changed : ");
  Serial.println(led_state);
  if (led_state) {
    digitalWrite(led_pin, HIGH);
  }
  else {
    digitalWrite(led_pin, LOW);
  }
}
```

➡️ 대시보드는 클라우드를 통해 보드와 상호작용하기 위한 시각적 사용자 인터페이스입니다.

➡️ IoT 프로젝트에 요구 사항 따라 다양한 설정을 할 수 있습니다.

➡️ Arduino Cloud 홈 페이지에서 “Dashboard” 메뉴를 클릭하여 대시보드에 액세스 할 수 있습니다.

<br><br>

⭐위젯 추가⭐

➡️ 대시보드에 액세스 할 수 있는 단계까지 거쳤다면, 

➡️ "ADD" 버튼을 선택하여 위젯을 추가 할 준비를 합니다.

<img src = "https://github.com/john020202/SMART-DEVICE_24/assets/91440432/75d2ae80-8821-43b2-a142-90c31b91fc79" width="800">

<br><br>


➡️ led_state 변수를 제어할 switch 위젯을 선택합니다. 

➡️ 위젯의 이름을 정해 준 뒤 “Link Variable” 버튼을 클릭해 줍니다. 

➡️ 디바이스(ESP32)와 변수(led_state)를 선택하여 위젯에 연결해 줍니다.

<img src = "https://github.com/john020202/SMART-DEVICE_24/assets/91440432/372b59dd-a7f5-4f0d-95ca-cf0ea5af8d4a" width="800">

<br><br>

➡️ temperature를 모니터링할 Chart 위젯을 추가하여 줍니다.

➡️ 디바이스(ESP32)와 변수(temperature)를 선택하여 연결해 줍니다.

<img src = "https://github.com/john020202/SMART-DEVICE_24/assets/91440432/99dd99f8-98c1-46ae-bb5a-ccb24feeedaa" width="800">

<br><br>


⭐실행 결과⭐

📖 위젯을 연결하면 실시간으로 온도 값이 업데이트되는 것을 확인할 수 있습니다.

📖 그리고 Switch 위젯의 상태에 따라 LED가 켜지고 꺼지는 것도 확인할 수 있습니다.

<img src = "https://github.com/john020202/SMART-DEVICE_24/assets/91440432/e3588c7b-75bb-4245-b342-8373b84babda" width="800">
<br><br>
<strong>⭐작동원리와 간단한 코드설명⭐</strong>

      이 코드는 DHT11 센서를 통해 온도를 측정하고, 해당 온도 값을 시리얼 모니터에 출력합니다. 
      또한 아두이노 IoT 클라우드를 통해 클라우드로 온도 값을 전송하고, 클라우드에서 LED를 제어할 수 있습니다.

     ➡️ 먼저 Setup 함수에서는 초기 설정을 수행합니다. LED 핀과 DHT11 센서 핀을 초기화하고, 시리얼 통신을 시작한 뒤 아두이노 IoT 클라우드를 설정합니다.

     ➡️ 그리고 Loop 함수에서는 아두이노 클라우드와 통신을 유지하면서 DHT11 센서에서 온도를 읽어옵니다. 

     ➡️ 이 값을 시리얼 모니터에 출력하고, 클라우드로 전송합니다. 이후 1초의 지연을 거친 후 다시 데이터를 읽어옵니다.

     ➡️ 또한 클라우드에서 LED 상태가 변경되면 이를 감지하여 적절히 LED를 켜거나 끕니다.

     ➡️ 이러한 방식으로 코드는 온도를 측정하고 표시하며, 클라우드와 통신하여 LED를 제어하는 기능을 제공합니다.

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

