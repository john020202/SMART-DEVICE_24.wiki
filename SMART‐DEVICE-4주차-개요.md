OVERVIEW
========
<br>

* **PAN 그리고 LAN**
* **BLUETOOTH** 
* **BLE 그리고 클래식 블루투스** 
* **BLUETOOTH 기술을 이용한 실습**
* **결론**
-------

## 1. PAN 그리고 LAN

PAN(개인 영역 네트워크)과 LAN(지역 영역 네트워크)은 네트워크의 범위와 사용 목적에 따라 다릅니다. <br><br><br>


**PAN (Personal Area Network, 개인 영역 네트워크):**

🖥️**범위:** 일반적으로 10m에서 100m 사이에서 운용

🖥️**데이터 전송률:** Zigbee의 경우 250Kbps, Bluetooth는 Kbps에서 24Mbps 사이에서 운용

🖥️**기술:** 주로 Bluetooth, Zigbee, Zwave, Infrared와 같은 단거리 무선 기술을 사용

🖥️**응용 프로그램:** 홈 자동화, IoT(Internet of Things) 네트워크에서 낮은 데이터 전송률을 위해 설계되었습니다. <br><br><br>



**LAN (Local Area Network, 지역 영역 네트워크):**

🖥️**범위:** 보통 단일 건물 내부나 건물 간에 설치

🖥️**데이터 전송률:** 유선 LAN은 10, 100, 1000 Mbps를 지원하며, 무선 LAN(WLAN)은 54Mbps(802.11a 기준) 이상을 지원

🖥️**기술:** 유선 LAN은 이더넷 케이블을 사용하고, 무선 LAN은 IEEE 802.11 표준에 따른 무선 LAN(WLAN) 기술을 사용

🖥️**응용 프로그램:** 고속 데이터 전송이 필요한 무선 LAN 및 LAN에 주로 사용됩니다. <br><br><br>

💫 이 두 네트워크 유형은 각각의 특정 사용 사례에 맞게 설계되었으며, PAN은 개인적인 사용을 위한 반면, 

💫 LAN은 보다 넓은 범위와 높은 데이터 전송률을 필요로 하는 사무실 환경에 적합합니다. 

💫 PAN은 주로 개인 장치 간의 연결에 사용되며, LAN은 여러 장치를 연결하여 더 큰 네트워크를 구성하는 데 사용됩니다. <br><br><br>



## 2. BLUETOOTH

Bluetooth는 단거리 무선 통신을 위한 기술로, 개인 영역 네트워크(PAN)에 주로 사용됩니다. 

1994년에 Ericsson에 의해 발명되었으며, 2.4GHz ISM 대역에서 작동합니다. 

🖥️**주파수 대역:** 2.4GHz에서 2.485GHz 사이

🖥️**통신 범위:** 최대 10미터

🖥️**데이터 전송률:** 버전에 따라 최소 1Mbps에서 최대 3Mbps

🖥️**확산 방식:** Frequency-Hopping Spread Spectrum (FHSS)을 사용하여 데이터를 전송.<br><br><br>


Bluetooth 네트워크는 '피코넷’이라고 불리며, 하나의 마스터 노드와 최대 7개의 액티브 슬레이브 노드로 구성됩니다. 

여러 피코넷이 연결되어 '스캐터넷’을 형성할 수도 있습니다.

<img src = "https://github.com/john020202/SMART-DEVICE_24/assets/91440432/ba84e755-8f7a-4917-b420-c35aceb5fff2" width="700"> <br>


🖥️**오디오 전송:** 무선 헤드폰, 스피커 등과 같은 오디오 장치에 연결.

🖥️**데이터 전송:** 스마트폰과 스마트워치, 피트니스 트래커 등의 데이터 동기화.

🖥️**장치 제어:** 홈 자동화 시스템에서의 장치 간 통신.

💫Bluetooth는 낮은 전력 소비와 간편한 페어링 과정으로 인해 많은 휴대용 장치에서 선호되는 무선 통신 방식 중 하나입니다. <br><br><br>



## 3. BLE 그리고 클래식 블루투스

Bluetooth Classic과 Bluetooth Low Energy (BLE)는 둘 다 Bluetooth 기술의 형태이지만, 서로 다른 목적과 특성을 가지고 있습니다.

**Bluetooth Classic (클래식 블루투스):**

🖥️**목적:** 고대역폭 응용 프로그램을 위해 설계되었으며, 오디오 스트리밍과 같은 데이터 전송에 적합합니다.

🖥️**데이터 전송률:** 최대 3 Mbps

🖥️**통신 범위:** 최대 100미터

🖥️**전력 소비:** BLE에 비해 높으며, 지속적인 연결을 유지하기 위해 더 많은 에너지를 사용합니다.

🖥️**연결 프로토콜:** A2DP(Advanced Audio Distribution Profile)와 AVRCP(Audio/Video Remote Control Profile) 등 다양한 프로토콜을 사용합니다. <br><br><br>

**Bluetooth Low Energy (BLE, 블루투스 저에너지):**

🖥️**목적:** 저전력 응용 프로그램을 위해 설계되었으며, 피트니스 트래커나 스마트 홈 장치와 같은 IoT 장치에 적합합니다.

🖥️**데이터 전송률:** 최대 1 Mbps

🖥️**통신 범위:** 최대 50미터

🖥️**전력 소비:** 매우 낮으며, 코인 셀 배터리로 몇 달 또는 몇 년 동안 작동할 수 있습니다.

🖥️**연결 프로토콜:** GATT(Generic Attribute Profile)와 GAP(Generic Access Profile) 등 다양한 프로토콜을 사용합니다.

이 두 기술의 주된 차이점은 전력 소비와 통신 범위입니다. 클래식 블루투스는 더 긴 범위와 높은 데이터 전송률을 제공하지만, 더 많은 전력을 소비합니다. 

반면, BLE는 저전력으로 작동하며, 작은 배터리로도 오랜 기간 동안 사용할 수 있어 휴대용 장치에 이상적입니다. <br><br><br>



## 4. BLUETOOTH 기술을 이용한 실습

🖥️ **NO.1** 블루투스 클래식 방식으로 스마트폰과 통신하는 예제를 실행해 보겠습니다!

-준비물 : ESP32, ESP32 확장 실드, RGB LED 모듈

<img src = "https://github.com/john020202/SMART-DEVICE_24/assets/91440432/0e212ce4-2e5e-48e8-aab0-da9a4f35e8ff" width="500">

🖥️ 그림처럼 설명을 따른 뒤 예제를 실행하여 코드를 준비합니다!
```
#include "BluetoothSerial.h"

//#define USE_PIN // Uncomment this to use PIN during pairing. The pin is specified on the line below
const char *pin = "1234"; // Change this to more secure PIN.

String device_name = "ESP32-BT-SSJ02"; //"ESP32-BT-SSJ02"로 디바이스 이름을 설정합니다. 다른 블루투스 디바이스에서 이 이름으로 검색할 수 있습니다.

#if !defined(CONFIG_BT_ENABLED) || !defined(CONFIG_BLUEDROID_ENABLED)
#error Bluetooth is not enabled! Please run `make menuconfig` to and enable it
#endif

#if !defined(CONFIG_BT_SPP_ENABLED)
#error Serial Bluetooth not available or not enabled. It is only available for the ESP32 chip.
#endif

BluetoothSerial SerialBT;

void setup() {
  Serial.begin(115200);
  SerialBT.begin(device_name); //Bluetooth device name
  Serial.printf("The device with name \"%s\" is started.\nNow you can pair it with Bluetooth!\n", device_name.c_str());
  //Serial.printf("The device with name \"%s\" and MAC address %s is started.\nNow you can pair it with Bluetooth!\n", device_name.c_str(), SerialBT.getMacString()); // Use this after the MAC method is implemented
  #ifdef USE_PIN
    SerialBT.setPin(pin);
    Serial.println("Using PIN");
  #endif
}

void loop() {
  if (Serial.available()) {
    SerialBT.write(Serial.read());
  }
  if (SerialBT.available()) {
    Serial.write(SerialBT.read());
  }
  delay(20);
}

```

<img src = "https://github.com/john020202/SMART-DEVICE_24/assets/91440432/603ca738-27c3-45c8-baca-282b1df3575d" width="400">
<img src = "https://github.com/john020202/SMART-DEVICE_24/assets/91440432/62b29922-645d-4764-a788-c1a05a2cb082" width="400">


🖥️블루투스 클래식 방식으로 스마트폰과 통신하기 위해 안드로이드 사용자들은 그림처럼 애플리케이션을 다운 받습니다!

🖥️스마트폰의 블루투스 설정에서 “자신이 지정한 블루투스 이름” 을(를) 찾아 등록해줍니다. <br><br><br>

<img src = "https://github.com/john020202/SMART-DEVICE_24/assets/91440432/ae0ae3ab-bb1d-466f-afc8-e38548c2d11d" width="600">

🖥️애플리케이션에 접속을 한 뒤 위에 그림처럼 상태를 동일하게 설정해주면 실습 가능한 환경이 구축된다!

🖥️이제 코드 컴파일 해주고 스마트폰을 통해 텍스트를 입력 할 수 있는 영역에 입력을 하면, 

🖥️BluetoothSerial 라이브러리를 사용하여 ESP32의 블루투스 기능을 활성화하고, 시리얼 통신을 통해 데이터를 송수신한다!

https://github.com/john020202/SMART-DEVICE_24/assets/91440432/7edc7b08-8ce3-480b-8df2-9d9a85171f4b


⭐**학습포인트**⭐

💫 블루투스 모듈 활성화: BluetoothSerial.h 라이브러리를 사용하여 ESP32의 블루투스 기능을 활성화하고, 시리얼 통신을 설정합니다.

💫핀 코드 설정: 보안을 위해 블루투스 페어링 시 사용할 PIN 코드를 설정할 수 있습니다.

💫 디바이스 이름 설정: 블루투스 디바이스의 이름을 설정하여 다른 디바이스에서 검색 가능하게 합니다. 

💫 조건부 컴파일: #if !defined(...) 지시문을 사용하여 블루투스 및 시리얼 프로토콜이 활성화되어 있는지 확인하고, 그렇지 않을 경우 에러 메시지를 출력합니다.

💫 시리얼 통신: SerialBT 객체를 사용하여 블루투스를 통한 데이터 송수신을 처리합니다. 

💫메인 루프: loop() 함수에서는 시리얼 포트와 블루투스를 통해 데이터를 송수신하는 로직을 실행합니다. <br><br><br>

---------------------------------------------------------------------------------------------------------------------------------------------------------

🖥️ **NO.1 활용하기!** 코드만 수정하여 ESP32에서 LED 다이오드 밝기를 제어하는 실습을 해보겠습니다!

- NO.1 실습에 필요한 준비물과 회로연결 방법 그리고 회로 계통도 모두 동일합니다.
```
// LED 핀 번호
const int ledPin = 4; // 4는 GPTO4에 해당
void setup() {
  pinMode(ledPin, OUTPUT);
}

void loop() {
  // LED 밝기 증가
  for(int i = 0; i <= 255; i++) {
    // PWM으로 LED 밝기 변경
    analogWrite(ledPin, i);
    delay(15);
  }
  // LED 밝기 감소
  for(int i = 255; i >= 0 ; i++) {
    // PWM으로 LED 밝기 변경
    analogWrite(ledPin, i);
    delay(15);
  }                  
}
```

🖥️ 이 아두이노 스케치는 LED의 밝기를 점차적으로 증가시킨 다음 점차적으로 감소시키는 방식으로 LED를 부드럽게 깜빡이게 합니다.

⭐**학습포인트**⭐

💫 analogWrite 함수는 PWM(Pulse Width Modulation)을 사용하여 핀에 전압을 가변적으로 적용합니다. 

💫 이 함수는 0(완전히 꺼짐)부터 255(완전히 켜짐) 사이의 값을 인자로 받아 LED의 밝기를 조절합니다. 

💫 for 루프는 이 값을 0에서 255까지 증가시키고, 다시 255에서 0까지 감소시키면서 LED의 밝기를 서서히 증가시킨 후 감소시킵니다. 

💫 각 단계마다 15밀리초의 지연을 두어 LED가 부드럽게 밝아졌다가 어두워지는 효과를 만들어냅니다. 

💫 이 과정은 loop 함수 내에서 무한 반복되어, LED가 계속해서 부드럽게 깜빡이게 됩니다. 

💫 이러한 유형의 LED 제어는 시각적 효과나 신호 표시에 자주 사용됩니다. <br><br><br>

---------------------------------------------------------------------------------------------------------------------------------------------------------

🖥️ **NO.2** ESP32에서 디지털 입력을 받아LED를 켜고 끄는 예제를 실습을 해보겠습니다!

-준비물 : ESP32, ESP32 확장 실드, led 모듈, 버튼 모듈, 점퍼 케이블
```
const int buttonPin = 33; // 버튼 핀의 번호
const int ledPin = 4; // 4는 GPTO4에 해당
int buttonState = 0; // 버튼 상태를 읽기 위한 변수

void setup() {
  // LED 핀을 출력으로 초기화
  pinMode(ledPin, OUTPUT);
  // 푸시버튼 핀을 입력으로 초기화
  pinMode(buttonPin, INPUT);
}

void loop() {
  // 버튼의 상태를 읽습니다.
  buttonState = digitalRead(buttonPin);
  // 버튼이 눌렸는지 확인합니다. 그렇다면 buttonState는 Low입니다.
  if(buttonState == LOW) {
    //LED 켜기
    digitalWrite(ledPin, HIGH);
  } else {
    // LED 끄기
    digitalWrite(ledPin, LOW);
  }                  
}
```

🖥️ 아래 그림은 보드연결 방법과 회로 계통도를 나타낸 것입니다.

<img src = "https://github.com/john020202/SMART-DEVICE_24/assets/91440432/a1ca7e32-47d4-4e38-b5f1-ba684ff45672" width="500">

https://github.com/john020202/SMART-DEVICE_24/assets/91440432/4e7a7655-5be5-4a97-a120-230d54c1936d

🖥️ 이 아두이노 스케치는 버튼을 사용하여 LED를 제어하는 간단한 예제입니다.

⭐**학습포인트**⭐

💫 이 함수 내에서 digitalRead(buttonPin)을 호출하여 버튼 핀의 상태를 읽고, 그 값을 buttonState 변수에 저장합니다.

💫 만약 버튼이 눌렸다면 (buttonState가 LOW), digitalWrite(ledPin, HIGH)를 호출하여 LED를 켭니다.

💫 버튼이 눌리지 않았다면 (buttonState가 HIGH), digitalWrite(ledPin, LOW)를 호출하여 LED를 끕니다.

💫 이 코드는 버튼을 누르면 LED가 켜지고, 버튼에서 손을 떼면 LED가 꺼지는 간단한 전자 회로를 구현합니다.

---------------------------------------------------------------------------------------------------------------------------------------------------------

🖥️ **NO.3** ESP32에서 가변 저항을 사용하여LED의 밝기를 조절하는 예제를 실습 해보겠습니다!

-준비물 :  ESP32, ESP32 확장 실드, led 모듈, 가변 저항 모듈, 점퍼 케이블
```
// 가변저항 모듈은 GPIO 34(아날로그 ADC!_CH6)에 연결
const int potPin = 34;
// LED 모듈은 GPIO 4에 연결
const int ledPin = 4; 
// 가변저항 값을 저장하기 위한 변수
int potValue = 0; 

void setup() {
  pinMode(potPin, INPUT);
  pinMode(ledPin, OUTPUT);
}

void loop() {
  // 가변저항 값을 읽음
  potValue = analogRead(potPin);
  analogWrite(ledPin, map(potValue, 0, 4095, 0, 255));
  delay(100);
  }                  
```

🖥️ 아래 그림은 보드연결 방법과 회로 계통도를 나타낸 것입니다.

<img src = "https://github.com/john020202/SMART-DEVICE_24/assets/91440432/d2aabb91-e003-4d96-956c-81036b55a9ee" width="500">

https://github.com/john020202/SMART-DEVICE_24/assets/91440432/00bde6f5-78c4-4667-a632-25a654bbf66b

🖥️ 이 아두이노 스케치는 가변저항을 사용하여 LED의 밝기를 조절하는 예제입니다.

⭐**학습포인트**⭐

💫 analogRead 함수는 가변저항에서 아날로그 값을 읽어서 potValue 변수에 저장합니다.

💫 map 함수는 이 값을 0에서 4095 사이의 범위(ESP32의 ADC 해상도)에서 0에서 255 사이의 범위(PWM 신호에 사용되는 범위)로 변환합니다.

💫 그런 다음 analogWrite 함수를 사용하여 이 값을 LED 핀에 적용하여 LED의 밝기를 조절합니다.

💫 delay 함수는 스케치가 다음 아날로그 값을 읽기 전에 잠시 기다리게 합니다. <br><br>



🖥️ 이 스케치는 가변저항을 돌려서 LED의 밝기를 실시간으로 조절할 수 있게 해줍니다.
 
🖥️ 가변저항의 위치에 따라 LED가 더 밝거나 어두워지는 것을 볼 수 있습니다. 

🖥️ 이러한 유형의 상호작용은 사용자 인터페이스나 조명 제어 시스템에서 유용하게 사용될 수 있습니다. <br><br><br>



## 5. 결론
-GPIO(General Purpose Input/Output) 핀은 디지털 신호를 읽고 쓰는 데 사용되며, ESP32 Devkit에서는 이러한 핀을 통해 센서, 액추에이터, 그리고 다른 전자 부품들과 상호작용하는 법을 알게되었고, 또한 GPIO는 마이크로컨트롤러의 기본적인 인터페이스로, 디지털 영역과 물리적 영역 사이의 다리 역할인 것에 대해서도 알게되었습니다.

-DAC(Digital-to-Analog Converter)는 디지털 값을 연속적인 아날로그 신호로 변환하는 기능을 제공합니다. 이는 고해상도의 아날로그 출력이 필요한 오디오, 조명, 그리고 정밀한 전압 제어가 요구되는 다른 응용 분야에서 중요합니다. DAC는 마이크로컨트롤러에서 생성된 디지털 데이터를 실제 영역의 아날로그 신호로 변환하는데 사용됩니다.

-PWM(Pulse Width Modulation)은 디지털 출력을 사용하여 아날로그와 유사한 효과를 내는 기술이고, LED의 밝기 조절이나 모터 속도 제어와 같이 아날로그 출력이 필요한 경우에 사용됩니다. PWM은 듀티 사이클을 조절하여 평균 전압을 변경함으로써 작동하는 법도 알게 되었습니다.




