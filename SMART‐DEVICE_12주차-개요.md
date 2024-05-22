## 5. 실습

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
<br><br>

⭐실행 결과⭐

<img src = "https://github.com/john020202/SMART-DEVICE_24/assets/91440432/0cf93733-8961-4c4f-8ae0-5ebdb868c0ad" width="450">

📖 이 코드는 34번 핀에 연결된 아날로그 센서의 값을 읽어 시리얼 모니터에 출력합니다.  

<strong>⭐작동원리와 간단한 코드설명⭐</strong>

      1.시리얼 통신을 초기화합니다.
      2.아날로그 센서의 값을 읽어 value 변수에 저장합니다.
      3.센서의 값을 시리얼 모니터에 출력합니다.
      4.500ms 동안 기다립니다.
      5.2-4단계를 무한 반복합니다.

     ➡️ int sensorPin = 34; : 아날로그 센서가 연결된 핀 번호를 정의합니다.

     ➡️ int value = 0; : 센서의 값을 저장할 변수를 정의합니다.

     ➡️ void loop() {... } : 무한 루프 함수입니다. 이 함수 안에서 센서의 값을 읽어 출력합니다.

     ➡️ value = analogRead(sensorPin); : 아날로그 센서의 값을 읽어 value 변수에 저장합니다.

     ➡️ delay(500); : 500ms 동안 기다립니다. 이 지연 시간 동안 센서의 값을 읽을 수 있습니다.