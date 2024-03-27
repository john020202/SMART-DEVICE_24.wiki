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

🖥️**NO.1** 블루투스 클래식 방식으로 스마트폰과 통신하는 예제를 실행해 보겠습니다!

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

💫 블루투스모듈 활성화: BluetoothSerial.h 라이브러리를 사용하여 ESP32의 블루투스기능을 활성화하고, 시리얼통신을 설정합니다.

💫핀 코드 설정: 보안을 위해 블루투스 페어링 시 사용할 PIN 코드를 설정할 수 있습니다.

💫 디바이스 이름 설정: 블루투스 디바이스의 이름을 설정하여 다른 디바이스에서 검색 가능하게 합니다. 

💫 조건부컴파일: #if !defined(...) 지시문을 사용하여 블루투스 및 시리얼프로토콜이 활성화되어 있는지 확인하고, 그렇지않을 경우 에러메시지를 출력합니다.

💫 시리얼 통신: SerialBT 객체를 사용하여 블루투스를 통한 데이터 송수신을 처리합니다. 

💫메인 루프: loop() 함수에서는 시리얼 포트와 블루투스를 통해 데이터를 송수신하는 로직을 실행합니다. <br><br><br>

---------------------------------------------------------------------------------------------------------------------------------------------------------

🖥️**NO.2** BLE를 통해 RGB LED의 색을 바꾸는 예제를 실행해보겠습니다.

-준비물 : ESP32, ESP32 확장 실드, RGB LED 모듈

🖥️이 아두이노 코드는 RGB LED를 제어하여 다양한 색상을 표시하는 예제입니다. 

🖥️각각의 핀은 빨간색, 초록색, 파란색 LED에 연결되어 있으며, 

🖥️analogWrite() 함수를 사용하여 LED의 밝기를 조절합니다. 이를 통해 다양한 색상을 만들어냅니다.

<img src = "https://github.com/john020202/SMART-DEVICE_24/assets/91440432/a649bc07-2303-4f11-b30b-ab56f93a9491" width="450">

```
#define RED_PIN 4   // 빨간색 핀
#define GREEN_PIN 15 // 초록색 핀
#define BLUE_PIN 2  // 파란색 핀

void setup() {
  pinMode(RED_PIN, OUTPUT);
  pinMode(GREEN_PIN, OUTPUT);
  pinMode(BLUE_PIN, OUTPUT);
  
  // 모든 핀을 HIGH로 설정하여 LED를 꺼진 상태로 초기화합니다.
  digitalWrite(RED_PIN, HIGH);
  digitalWrite(GREEN_PIN, HIGH);
  digitalWrite(BLUE_PIN, HIGH);
}

void loop() {
  // 빨강
  analogWrite(RED_PIN, 0);
  analogWrite(GREEN_PIN, 255);
  analogWrite(BLUE_PIN, 255);
  delay(1000);

  // 초록
  analogWrite(RED_PIN, 255);
  analogWrite(GREEN_PIN, 0);
  analogWrite(BLUE_PIN, 255);
  delay(1000);

  // 파랑
  analogWrite(RED_PIN, 255);
  analogWrite(GREEN_PIN, 255);
  analogWrite(BLUE_PIN, 0);
  delay(1000);

  // 백색
  analogWrite(RED_PIN, 0);
  analogWrite(GREEN_PIN, 0);
  analogWrite(BLUE_PIN, 0);
  delay(1000);

  // 끄기
  analogWrite(RED_PIN, 255);
  analogWrite(GREEN_PIN, 255);
  analogWrite(BLUE_PIN, 255);
  delay(1000);
}

```
https://github.com/john020202/SMART-DEVICE_24/assets/91440432/ed4c12cd-7e59-4d27-8981-d85dae32eab1

🖥️analogWrite() 함수는 0에서 255 사이의 값을 받아 해당 핀의 PWM 신호를 조절합니다. 

🖥️값이 낮을수록 LED의 밝기가 강해지고, 값이 높을수록 밝기가 약해집니다. 

🖥️따라서, analogWrite(RED_PIN, 0)은 빨간색 LED를 최대 밝기로 켜고, analogWrite(RED_PIN, 255)는 빨간색 LED를 끕니다.

⭐**학습포인트**⭐

💫 핀 설정: #define을 사용하여 RGB LED에 연결된 핀 번호를 설정합니다.

💫 LED 초기화: digitalWrite() 함수로 모든 LED를 꺼진 상태로 초기화합니다. 

💫 색상 제어: analogWrite() 함수로 각 LED의 밝기를 조절하여 색상을 변경합니다.

💫 시간 지연: delay() 함수로 LED 색상 변경 사이에 일정 시간을 두어 시각적 효과를 줍니다. 

💫 PWM 신호: analogWrite() 함수를 통해 PWM(Pulse Width Modulation) 신호를 조절하여 LED의 밝기를 제어합니다. <br><br><br>

---------------------------------------------------------------------------------------------------------------------------------------------------------

🖥️ **NO.3** BLE통신을 이용한 RGB제어 하기

-준비물 :  ESP32, ESP32 확장 실드, led 모듈, 가변 저항 모듈, 점퍼 케이블

이 코드는 Arduino를 사용하여 BLE(Bluetooth Low Energy)를 통해 RGB LED를 제어하는 간단한 프로젝트를 구현한 것입니다.

```
//라이브러리를 가져옵니다.
#include <BLEDevice.h>
#include <BLEServer.h>
#include <BLEUtils.h>
#include <BLE2902.h>
//서비스와 특성에 대한 UUID를 정의합니다.
#define SERVICE_UUID        "4fafc201-1fb5-459e-8fcc-c5c9c331914b"
#define RGB_CHARACTERISTIC_UUID "beb5483e-36e1-4688-b7f5-ea07361b26a8"
#define NOTYFY_CHARACTERISTIC_UUID "d501d731-f0f9-4121-a7f6-2c0f959f1583"
//RGB LED에 사용될 핀 번호를 정의합니다
#define RED_PIN   4
#define GREEN_PIN 15
#define BLUE_PIN  2
//BLE 관련 객체를 선언합니다.
BLEServer *pServer; //BLE 서버 객체
BLEService *pService; // BLE 서비스 객체
BLECharacteristic *pRGBCharacteristic = NULL; //BLE 특성 객체
BLECharacteristic* pCharacteristic = NULL; //BLE 특성 객체
//RGB 값을 저장할 변수들을 초기화합니
int redValue = 0;
int greenValue = 0;
int blueValue = 0;
//BLE 특성에 대한 콜백 클래스를 정의합니다.
class MyCallbacks : public BLECharacteristicCallbacks {
  //특성의 값을 읽어와 RGB 값을 파싱하고 LED를 제어합니다.
  void onWrite(BLECharacteristic *pCharacteristic) {
    String value = pCharacteristic->getValue().c_str(); //특성의 값을 문자열로 읽어옵니다.
c:\Users\ASUS\OneDrive\바탕 화면\arduino\0327\BLE_RGB_control\BLE_RGB_control.ino
    // 값이 유효한 경우에만 처리
    if (value.length() > 0) {
      // RGB 값을 파싱하여 각각의 변수에 저장
      int delimiterPos1 = value.indexOf(',');
      int delimiterPos2 = value.lastIndexOf(',');

      if (delimiterPos1 != -1 && delimiterPos2 != -1 \
             && delimiterPos2 < value.length() - 1) {
        redValue = value.substring(0, delimiterPos1).toInt();
        greenValue = value.substring(delimiterPos1 + 1, delimiterPos2).toInt();
        blueValue = value.substring(delimiterPos2 + 1).toInt();

        // RGB 값을 LED의 밝기로 변환하여 제어합니다.
        analogWrite(RED_PIN, 255 - redValue);
        analogWrite(GREEN_PIN, 255 - greenValue);
        analogWrite(BLUE_PIN, 255 - blueValue);
      }
    }
  }
};

void setup() {
  // BLE 초기화하고 이름을 "RGB LED Control"로 설정합니다
  BLEDevice::init("RGB LED Control");
  pServer = BLEDevice::createServer();
  pService = pServer->createService(SERVICE_UUID);
  
  // RGB 특성 생성 및 설정
  pRGBCharacteristic = pService->createCharacteristic(
    RGB_CHARACTERISTIC_UUID,
    BLECharacteristic::PROPERTY_WRITE
  );  
  pRGBCharacteristic->setCallbacks(new MyCallbacks());

  // Notify/Indicate 특성 생성 및 설정
  pCharacteristic = pService->createCharacteristic(
                      NOTYFY_CHARACTERISTIC_UUID,
                      BLECharacteristic::PROPERTY_NOTIFY |
                      BLECharacteristic::PROPERTY_INDICATE
                    );
    // Create a BLE Descriptor
  pCharacteristic->addDescriptor(new BLE2902());

  // 서비스를 서버에 추가
  pService->start();

  // BLE 광고 시작
  BLEAdvertising *pAdvertising = pServer->getAdvertising();
  pAdvertising->start();

    // 모든 핀을 HIGH로 설정하여 LED를 꺼진 상태로 초기화합니다.
  digitalWrite(RED_PIN, HIGH);
  digitalWrite(GREEN_PIN, HIGH);
  digitalWrite(BLUE_PIN, HIGH);
}

void loop() {
  // RGB 값을 16진수 형태로 변환하여 Notify
  char hexValue[8]; 
  sprintf(hexValue, "#%02X%02X%02X", redValue, greenValue, blueValue);
  //Notify 특성의 값을 hexValue로 설정합니다.
  pCharacteristic->setValue(hexValue); 
  pCharacteristic->notify(); //Notify를 통해 값을 전달합니다.

  delay(100);  // 알림 간격을 조절할 수 있습니다.
}
              
```

<img src = "https://github.com/john020202/SMART-DEVICE_24/assets/91440432/1f81875e-581b-448b-8a1a-32f48af9d9ad" width="400">

🖥️우선 그림처럼 애플리케이션을 설치 받아준다.

🖥️설치가 완료된 후 애플리케이션에 접속 후 아래 그림처럼 체크박스를 따라 환경 설정을 완료한다

<img src = "https://github.com/john020202/SMART-DEVICE_24/assets/91440432/4d085240-9a70-42ca-a747-88f1b7b316b6" width="700">

🖥️ 그림처럼 잘 따라왔다면 다음 이미지 처럼 TEXT(UTF-8)을 선택해주고, 

<img src = "https://github.com/john020202/SMART-DEVICE_24/assets/91440432/d247011f-a58a-43b1-b735-c37c0dba72af" width="700">

🖥️New value에 값 형식을 255,0,0 / 0,255,0, / 0,0,255/ 255,255,255 라는 값을 한 번씩 넣고 결과 값을 확인하면

🖥️순차적으로 아래에 같은 출력 결과들을 확인 할 수 있다.

<img src = "https://github.com/john020202/SMART-DEVICE_24/assets/91440432/3c1f3f3a-c8d4-4691-8562-7ba0949cafdf" width="500">


⭐**학습포인트**⭐

💫 BLE (Bluetooth Low Energy) 개념 이해: BLE이란 무엇인지, 어떻게 동작하는지 이해합니다. BLE의 장점과 특징을 파악합니다.

💫 Arduino와 BLE 통신:Arduino를 사용하여 BLE 장치를 구현하는 방법을 이해합니다. 

💫 BLE 라이브러리를 사용하여 Arduino 코드에서 BLE 서버 및 특성을 설정하는 방법을 배웁니다.

💫 BLE Callbacks:BLE 특성에 대한 콜백 함수를 작성하는 방법을 이해합니다.

💫 16진수 문자열 처리:문자열을 16진수로 변환하는 방법을 익힙니다. sprintf() 함수를 사용하여 형식화된 문자열을 생성하는 방법을 배웁니다. 

💫 Notify 기능 활용:BLE를 통해 데이터를 중앙 장치에 알리는(Notify) 방법을 이해합니다. 

💫 Notify를 사용하여 중앙 장치에 데이터를 보내는 방법을 배웁니다.<br><br><br>



## 5. 결론
-GPIO(General Purpose Input/Output) 핀은 디지털 신호를 읽고 쓰는 데 사용되며, ESP32 Devkit에서는 이러한 핀을 통해 센서, 액추에이터, 그리고 다른 전자 부품들과 상호작용하는 법을 알게되었고, 또한 GPIO는 마이크로컨트롤러의 기본적인 인터페이스로, 디지털 영역과 물리적 영역 사이의 다리 역할인 것에 대해서도 알게되었습니다.

-DAC(Digital-to-Analog Converter)는 디지털 값을 연속적인 아날로그 신호로 변환하는 기능을 제공합니다. 이는 고해상도의 아날로그 출력이 필요한 오디오, 조명, 그리고 정밀한 전압 제어가 요구되는 다른 응용 분야에서 중요합니다. DAC는 마이크로컨트롤러에서 생성된 디지털 데이터를 실제 영역의 아날로그 신호로 변환하는데 사용됩니다.

-PWM(Pulse Width Modulation)은 디지털 출력을 사용하여 아날로그와 유사한 효과를 내는 기술이고, LED의 밝기 조절이나 모터 속도 제어와 같이 아날로그 출력이 필요한 경우에 사용됩니다. PWM은 듀티 사이클을 조절하여 평균 전압을 변경함으로써 작동하는 법도 알게 되었습니다.




