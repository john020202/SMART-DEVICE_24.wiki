OVERVIEW
========
<br>

* **ESP32 Devkit**
* **GPIO** 
* **ESP32 Devkit를 이용한 LED점멸 실습**
* **결론**
-------

## 1. ESP32 Devkit

ESP32 Devkit은 EN, VIN, 3V3, GND핀 및 입력 전용핀(34, 35, 36, 39) 제외한 모든 핀을 디지털 출력으로 사용할 수 있습니다.

ESP32 Devkit은 다양한 버전과 형태로 제공되며, 개발자들은 자신의 요구에 맞게 선택하여 사용할 수 있습니다. 

대부분의 I/O 핀이 양쪽의 핀 헤더에 연결되어 있어 쉽게 인터페이싱할 수 있습니다. 

사용자는 점퍼 와이어로 주변 장치를 연결하거나 브레드보드에 ESP32 Devkit V4를 장착할 수 있습니다. <br>



🖥️ 다양한 센서와 주변 장치를 연결할 수 있는 충분한 GPIO(General Purpose Input/Output) 핀을 제공합니다.

<img src = "https://github.com/john020202/SMART-DEVICE_24/assets/91440432/bc5374a7-bd24-4004-9309-8692fc7488db" width="500"> <br><br><br>



## 2. GPIO

ESP32 Devkit의 GPIO 핀은 입력, 출력, 인터럽트, 특정 기능을 위한 핀으로 사용될 수 있으며, 

ESP32의 핀 멀티플렉싱 기능 덕분에 하나의 GPIO 핀이 여러 주변 장치 기능을 공유할 수 있습니다. 

예를 들어, GPIO 핀은 다음과 같은 기능을 할당받을 수 있습니다. <br><br><br>



🖥️ **ADC(Analog to Digital Converter)**: GPIO 핀은 아날로그 신호를 디지털 값으로 변환할 수 있습니다.

🖥️ **DAC(Digital to Analog Converter)**: 일부 GPIO 핀은 디지털 값을 아날로그 신호로 변환할 수 있습니다. (모터속도나 LED 밝기제어와 같은 역활을 수행할 수 있습니다.)

🖥️ **PWM(Pulse Width Modulation)**: GPIO 핀을 사용하여 LED의 밝기를 조절하거나 모터 속도를 제어하는 등의 PWM 신호를 생성할 수 있습니다.

🖥️ **I2C, SPI, UART 통신**: GPIO 핀은 다양한 통신 프로토콜을 위해 구성될 수 있습니다. <br><br><br>

그러나 모든 GPIO 핀이 동일하게 사용될 수 있는 것은 아닙니다. 일부 핀은 부팅 시 특정 상태를 가져야 하며, 

일부는 내부 플래시 메모리와 연결되어 외부 사용이 불가능합니다

예를 들어, GPIO 6~11은 내장 SPI 플래시에 연결되어 있어 사용자가 사용할 수 없습니다.

ESP32 Devkit에 대한 더 자세한 GPIO 핀 배치와 사용법은 Espressif의 공식 문서에서 확인할 수 있습니다

https://docs.espressif.com/projects/esp-idf/en/latest/esp32/hw-reference/esp32/get-started-devkitc.html. 





## 3. ESP32를 이용한 LED 점멸 실습

🖥️ 아두이노 보드의 내장 LED를 사용하여 LED를 켜고 끄는 방법을 배웁니다.

```
void setup() { //setup() 함수는 초기 설정을 담당합니다.
  
  pinMode(LED_BUILTIN, OUTPUT); //pinMode(LED_BUILTIN, OUTPUT); 는 내장된 LED를 출력 모드로 설정합니다. 이는 내장된 LED가 켜지거나 꺼지도록 하기 위해 필요합니다.
}

void loop() { //loop() 함수는 반복적으로 실행되는 부분입니다.
  digitalWrite(LED_BUILTIN, HIGH); //digitalWrite(LED_BUILTIN, HIGH);는 내장된 LED를 켭니다.
  delay(1000);                      //delay(1000);은 1초 동안 기다립니다.
  digitalWrite(LED_BUILTIN, LOW);  
  delay(1000);                      
}
```

🖥️ 이러한 코드를 작성을 한 뒤에 왼쪽 상단에 ☑️처럼 생긴 '확인' 버튼을 클릭해주고, 

🖥️ 바로 옆에 업로드 버튼(즉 컴파일 버튼)을 클릭해준다면, 

🖥️ ESP32 보드가 아래에 영상처럼 동작하는 것을 확인할 수 있습니다.


https://github.com/john020202/SMART-DEVICE_24/assets/91440432/356b5e14-b90b-4143-9a00-189661cb3eb2



⭐학습 포인트⭐

💫아두이노 IDE 설정: 아두이노 IDE에 ESP32 보드를 추가하고, 올바른 보드와 포트를 선택합니다.

💫업로드 및 테스트: 작성한 코드를 ESP32 보드에 업로드하고, LED가 정상적으로 깜박이는지 확인합니다.

💫디지털 출력: digitalWrite() 함수를 사용하여 핀의 전압을 HIGH(5V) 또는 LOW(0V)로 설정합니다.

💫시간 지연: delay() 함수를 사용하여 LED의 상태 변경 사이에 일정 시간을 두어 깜박임 효과를 만듭니다.

💫함수 사용: setup()과 loop() 함수의 역할과 사용 방법을 배웁니다.<br><br><br>



## 4. 결론
   -디지털 신호 제어: 아두이노와 ESP32 사용하여 디지털 핀의 전압을 조절함으로써 LED를 켜고 끄는 방법을 배웠습니다. 이는 전자 장치를 제어하는 기본적인 원리인 것을 
     알게 되었습니다.

   -프로그래밍 구조 이해: setup()과 loop() 함수의 사용을 통해 아두이노 프로그래밍의 기본 구조를 이해하게 되었습니다.

   -시간 지연의 활용: delay() 함수를 사용하여 LED 깜박임의 속도를 조절하는 방법을 배웠습니다. 이는 타이밍이 중요한 다양한 애플리케이션에 적용될 수 있습니다.

   아두이노와 같은 오픈소스 하드웨어를 사용함으로써, 복잡한 전자공학의 개념을 쉽고 재미있게 배울 수 있었습니다.