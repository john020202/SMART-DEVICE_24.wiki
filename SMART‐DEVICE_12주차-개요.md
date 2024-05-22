## 5. 실습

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
  display.println("쌈@뽕한");

  // 크기 8의 폰트로 텍스트 표시
  display.setTextSize(2);
  display.setTextColor(WHITE);
  display.setCursor(0, 15);
  display.println("스마디 보고서");

  display.display();
  delay(2000);
}
```










