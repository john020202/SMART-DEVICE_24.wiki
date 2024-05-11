OVERVIEW
========

* **MQTT**
* **IoT(사물인터넷) 무선 통신 프로토콜**
* **CoAP**
* **압전소자**
* **실습**
* **결론**
-------

## 1. MQTT

📖 MQTT (Message Queuing Telemetry Transport)는 경량 메시징 프로토콜로, IoT 및 M2M (Machine-to-Machine) 통신에서 널리 사용됩니다. 

📖 이 프로토콜은 일반적으로 안정적이고 효율적인 통신을 위해 설계되었으며, 특히 제한된 대역폭 및 네트워크 리소스를 가진 환경에서 뛰어난 성능을 발휘합니다.

<img src = "https://github.com/john020202/SMART-DEVICE_24/assets/91440432/4399ab8a-d72b-4450-8a2a-63308d61b723" width="500">

📖 이 그림은 MQTT (Message Queuing Telemetry Transport) 프로토콜을 시각적으로 설명하는 다이어그램입니다. 

📖 MQTT 프로토콜은 장치 간의 경량 통신에 사용됩니다. 

📖 그림의 중앙에는 "MQTT Broker"라고 표시된 큰 빨간 원이 있으며, 이는 메시지 교환을 중재하는 중앙 서버 역할을 합니다. 

📖 중앙 브로커 주변에는 MQTT 클라이언트를 나타내는 작은 원이 여섯 개 있으며, 브로커 양쪽에 각각 세 개씩 배치되어 있습니다. 

📖 각 클라이언트 원에는 예시 장치와 MQTT 브로커와의 데이터 흐름을 나타내는 화살표가 있습니다.

<strong>⭐Broker(중개인)⭐</strong>

     ➡️ Broker는 Publishr (발행자)와 Subscriber (구독자) 사이에 메시지를 관리하여 전송해주는 중앙 관리자입니다.

     ➡️ Publishr가 발행한 Topic을 가지고 있고, Subscriber는 Topic 기준으로 Broker에 구독을 요청합니다.

<strong>⭐Topic(화제)⭐</strong>

     ➡️ Topic은 Publish와 Subscriber가 발행하고 구독할 수 있는 채널입니다.

     ➡️ Publisher와 Subscriber는 Topic을 기준으로 메시지를 발행하거나 구독합니다.

     ➡️ Topic은 문자열로 구성되어 있기 때문에 계층적으로 구성할 수 있어 대량의 센서 기기들을 효율적으로 관리할 수 있습니다.



<br>

<strong>⭐MQTT 주요 특징⭐</strong>

     ➡️ 발행/구독 패턴: MQTT는 발행/구독 (Publish/Subscribe) 패턴을 따르며, 클라이언트는 주제(topic)에 구독하여 메시지를 받거나, 
                        주제에 메시지를 발행하여 다른 클라이언트에게 전달할 수 있습니다.

     ➡️ 경량성: 프로토콜이 경량이므로, 제한된 디바이스 및 네트워크에서도 효율적으로 동작합니다. 
                이로써 IoT 디바이스와 같이 제한된 자원을 가진 환경에서도 사용이 가능합니다.

     ➡️ QoS (Quality of Service): MQTT는 메시지 전달의 품질을 보장하기 위한 QoS 레벨을 지원합니다. 
                                  이는 메시지의 전달을 최소한 한 번, 한 번 또는 정확히 한 번 보장하는 세 가지 레벨로 정의됩니다.

     ➡️ 지속성: MQTT 클라이언트는 서버와의 연결이 끊겨도, 다시 연결될 때까지 메시지를 임시로 보존할 수 있습니다. 
                이는 네트워크 연결이 불안정한 상황에서도 메시지의 유실을 방지합니다.


<strong>⭐프로토콜 구조⭐</strong>

     ➡️ 헤더: MQTT 메시지는 헤더와 바디로 구성됩니다. 헤더에는 메시지 유형, QoS 레벨, 페이로드 길이 등의 정보가 포함됩니다.

     ➡️ 메시지 유형: CONNECT: 클라이언트가 서버에 연결 요청
                     PUBLISH: 메시지 발행
                     SUBSCRIBE: 주제 구독
                     UNSUBSCRIBE: 주제 구독 해제
                     DISCONNECT: 연결 종료 요청

     ➡️ 주제 구조: MQTT 주제는 슬래시('/')로 구분된 계층 구조를 가지며, 각 계층은 와일드카드 '*'와 '+'를 포함할 수 있습니다.

     ➡️ 보안: MQTT는 기본적으로 보안 기능을 제공하지 않지만, TLS/SSL을 통해 데이터의 암호화 및 인증을 지원합니다.

     ➡️ 활용 분야: IoT 시스템
                   센서 네트워크
                   모니터링 및 제어 시스템

<strong>⭐결론⭐</strong>

     ➡️ MQTT는 경량이면서도 효율적인 메시징 프로토콜로, IoT 및 M2M 통신에서 널리 사용되고 있습니다. 
        그러나 보안 및 안전성 측면에서는 추가적인 보완이 필요할 수 있습니다. 그럼에도 불구하고, 
        MQTT는 신속하고 신뢰할 수 있는 통신을 제공하여 다양한 응용 분야에 유용하게 활용될 수 있습니다.

<img src = "https://github.com/john020202/SMART-DEVICE_24/assets/91440432/427b99ba-504f-4ddb-95c1-2e1dc84574b0" width="700">

MQTT는 Publish/Subscribe 모델을 사용하여 작은 데이터 패킷에 대한 효율적인 통신을 제공하며, 주로 IoT 및 실시간 통신에 적합합니다. 

HTTP는 Request/Response 모델을 사용하여 웹 브라우저와 웹 서버 간의 통신에 사용되며, 대량의 데이터 전송에는 적합하지 않을 수 있습니다.







<strong>⭐QOS에 대한 추가설명⭐</strong>

     MQTT에서의 QoS는 메시지 전달의 품질을 보장하기 위한 레벨을 나타냅니다. 
     이는 메시지가 발행되어서부터 목적지에 도달하는 과정에서 보장되어야 하는 서비스 수준을 정의합니다. 
     MQTT는 세 가지 수준의 QoS를 제공하며, 각 수준은 다른 신뢰성과 성능 특성을 가지고 있습니다.

     ⭐QoS 0 (At most once)⭐
          ➡️ 최대 한 번 메시지 전달을 보장합니다.
          ➡️ 메시지는 한 번만 전송되며, 중복 전송이나 재전송은 보장되지 않습니다.
          ➡️ 최적의 성능을 위해 사용되며, 메시지 유실이 발생할 수 있습니다.

     ⭐QoS 1 (At least once)⭐
          ➡️ 적어도 한 번 메시지 전달을 보장합니다.
          ➡️ 발행자가 메시지를 발행하면, 수신자는 메시지를 최소한 한 번 이상 수신합니다.
          ➡️ 메시지는 중복 전송될 수 있지만, 메시지 유실은 방지됩니다.
          ➡️ 이는 중요한 메시지의 전달을 보장하기 위해 사용됩니다.

     ⭐QoS 2 (Exactly once)⭐
          ➡️ 정확히 한 번 메시지 전달을 보장합니다.
          ➡️ 발행된 메시지가 정확히 한 번만 수신됩니다.
          ➡️ 메시지 전송 및 수신에 대한 완전한 신뢰성을 제공합니다.
          ➡️ 가장 높은 신뢰성을 필요로 하는 응용 프로그램에서 사용됩니다.

📖 QoS 선택

QoS 수준은 응용 프로그램의 요구사항과 특성에 따라 선택되어야 합니다.

네트워크 대역폭, 메시지의 중요도, 시스템 리소스 등을 고려하여 적절한 QoS 레벨을 선택해야 합니다.

📖 QoS의 영향

더 높은 QoS 수준은 더 많은 네트워크 리소스를 소비하며, 더 많은 오버헤드를 유발할 수 있습니다.

따라서 QoS 레벨은 효율성과 신뢰성 사이의 균형을 유지하는 데 중요합니다.

<br><br><br>

## 2. IoT(사물인터넷) 무선 통신 프로토콜

📖 IoT(사물인터넷) 무선 통신 프로토콜은 인터넷에 연결된 장치 간 데이터 통신을 위한 규약입니다. 

📖 이러한 프로토콜은 IoT 디바이스 사이의 효율적이고 안정적인 통신을 보장하기 위해 설계되었습니다. 

📖 주로 무선 기술을 기반으로 하며, 디바이스 간 통신에 필요한 특성을 고려하여 다양한 프로토콜이 개발되었습니다.

<strong>⭐Zigbee⭐</strong>

     ➡️ Zigbee는 저전력의 근거리 무선 통신 기술로, IEEE 802.15.4 표준을 기반으로 하며, IoT 및 스마트 홈 애플리케이션에서 주로 사용됩니다.

     ➡️ 특징: 저전력 통신: 배터리 수명을 연장하는 저전력 모드를 제공합니다.
              자동 메시 네트워킹: 디바이스 간 자동 연결로 네트워크 구성이 간편합니다.
              보안 기능: AES-128 암호화를 통해 안전하고 안정적인 통신을 제공합니다.

     ➡️ 활용 분야: 스마트 홈 자동화
                   산업 제어 및 자동화
                   의료 및 건강 모니터링


<strong>⭐LoRaWAN⭐</strong>

     ➡️ LoRaWAN은 장거리 저전력 무선 통신 프로토콜로, LoRa 기술을 사용하여 멀리 떨어진 디바이스와의 통신에 적합합니다.

     ➡️ 특징: 장거리 통신: 수십 킬로미터의 범위에서 통신이 가능합니다.
              저전력 소비: 장기 배터리 수명을 제공합니다.
              비용 효율성: 인프라 구축 및 유지에 저렴한 비용이 소요됩니다.

     ➡️ 활용 분야: 농업 및 환경 모니터링
                   스마트 시티 및 지능형 교통 시스템
                   LPWAN 애플리케이션

<strong>⭐NB-IoT (Narrowband IoT)⭐</strong>

     ➡️ NB-IoT는 저전력 네트워크 표준으로, 셀룰러 네트워크를 기반으로 하며, 주로 대규모 IoT 서비스에 사용됩니다.

     ➡️ 특징: 셀룰러 네트워크 기반: 안정성과 신뢰성이 높습니다.
              저전력 통신: 배터리 수명을 연장하며 장거리 통신이 가능합니다.
              대규모 배포에 적합: 대량의 디바이스를 지원하고 네트워크 용량을 효율적으로 관리합니다.

     ➡️ 활용 분야: 스마트 미터링 및 에너지 관리
                   스마트 시티 및 공공 안전
                   스마트 물류 및 자산 추적

📖 각 기술은 다른 특성을 가지고 있으며, 응용 프로그램의 요구에 따라 선택되어야 합니다. 

📖 Zigbee는 스마트 홈과 산업 제어에 적합하며, LoRaWAN은 장거리 통신이 필요한 응용 프로그램에 유용하며, NB-IoT는 대규모 IoT 서비스에 적합합니다.



## 3. CoAP

<img src = "https://github.com/john020202/SMART-DEVICE_24/assets/91440432/3d44578e-2a8d-4353-a8e4-7952d47557a7" width="700">

📖 CoAP(Constrained Application Protocol)은 제한된 네트워크 환경에서 동작하는 장치들 간의 효율적인 통신을 위한 경량 프로토콜입니다. 

📖 주로 인터넷에 연결된 IoT(Internet of Things) 디바이스와 같은 제한된 자원을 가진 장치들 간의 통신에 사용됩니다.

📖 CoAP는 HTTP와 유사한 기능을 제공하지만, HTTP보다 더 가볍고 간소화된 프로토콜입니다. 

<strong>⭐CoAP 특징⭐</strong>

     ➡️ 경량성: 작은 패킷 크기와 적은 오버헤드를 가지고 있어, 제한된 자원을 가진 장치들 간의 효율적인 통신을 가능하게 합니다.

     ➡️ RESTful 인터페이스: HTTP와 유사한 RESTful 아키텍처를 따르며, URI(Uniform Resource Identifier)를 사용하여 리소스를 식별합니다. 
                            이를 통해 간편한 개발 및 통신이 가능합니다.

     ➡️ 요청-응답 메시지: 클라이언트가 서버에 요청을 보내고, 서버는 그에 대한 응답을 반환합니다. 이를 통해 실시간 통신 및 상호작용이 가능합니다.

     ➡️ 메시지 유형: CoAP는 Confirmable, Non-confirmable, Acknowledgment, Reset 네 가지 유형의 메시지를 제공하여 통신의 신뢰성과 효율성을 제어할 수 있습니다.

     ➡️ 실시간 통신: 작은 패킷 크기와 빠른 전송 속도를 통해 실시간 응용 프로그램에 적합합니다.

     ➡️ 보안: 보안 기능을 위해 DTLS(Datagram Transport Layer Security)를 지원하여 통신의 보안을 제공합니다. 
              이는 데이터의 기밀성과 무결성을 보장하며, 인증 및 암호화를 지원합니다.

📖 CoAP는 이러한 특성들을 통해 IoT 및 M2M 환경에서 다양한 응용 프로그램과 서비스를 제공하며, 작고 경량화된 장치들 간의 효율적인 통신을 가능하게 합니다.


<br><br><br>

## 4. 압전소자

📖 압전소자는 압력에 반응하여 전기적 신호를 생성하거나 반대로 전기적 신호를 가해 압력을 생성하는 장치입니다. 

📖 압전 효과(Piezoelectric Effect)를 이용하여 동작합니다. 

📖 압전 효과는 일정한 결정 구조를 가진 결정성 재료에 압력이 가해지면 그 결정 구조의 내부에 전하가 분포되는 현상을 말합니다.

<img src = "https://github.com/john020202/SMART-DEVICE_24/assets/91440432/e5bc95a8-94f5-47df-840a-30341a37060d" width="300">

<strong>⭐일반적인 압전소자 유형⭐</strong>

     ➡️ 압전 센서: 외부 압력을 감지하여 전기적 신호로 변환합니다. 이러한 센서는 음향, 진동, 압력 등을 감지하는 데 사용됩니다. 
                   자동차의 주차 센서나 의료 기기에서의 음향 이미징 장치 등에 활용될 수 있습니다.
  
     ➡️ 압전 변환기: 전기적 신호를 가하여 압력을 생성합니다. 이러한 변환기는 초음파 발생기나 진동 기기 등에 사용될 수 있습니다.

     ➡️ 압전 발전기: 기계적 에너지를 전기적 에너지로 변환합니다. 
                     이러한 발전기는 진동 에너지를 전기 에너지로 변환하여 전기 장치나 배터리를 충전하는 데 사용될 수 있습니다.

📖 압전 소자는 피에조전성 재료인 세라믹(예: 피에조전 세라믹)나 일정한 유리나 결정성 폴리머 등을 사용하여 제작됩니다. 

📖 이러한 소자는 정확한 제어와 강한 내구성을 제공하여 다양한 응용 분야에서 사용됩니다.


<br><br><br>

## 5. 실습

No.1 초음파 센서 거리 측정

⭐ 초음파 센서는 음파 파동을 사용하여 거리를 측정하는 센서입니다.

⭐ 초음파 센서를 ESP32에 연결해 거리를 측정해 보겠습니다 

⭐ 준비물 : ESP32, ESP32 확장 실드, 초음파 센서

<img src = "https://github.com/john020202/SMART-DEVICE_24/assets/91440432/86814624-2fc5-4a21-8d1c-09f546e2a463" width="400">

``` c++
const int trigPin = 12;  // 초음파 센서의 트리거 핀
const int echoPin = 14;  // 초음파 센서의 에코 핀

long duration;          // 음파의 왕복 시간(마이크로초)
float distanceCm;       // 거리(cm)
float distanceInch;     // 거리(인치)

void setup() {
  Serial.begin(115200); // 시리얼 통신 시작 (통신 속도: 115200bps)
  pinMode(trigPin, OUTPUT);  // 트리거 핀을 출력으로 설정
  pinMode(echoPin, INPUT);   // 에코 핀을 입력으로 설정
}

void loop() {
  digitalWrite(trigPin, LOW);           // 트리거 핀 LOW로 초기화
  delayMicroseconds(2);                 // 2 마이크로초 대기
  digitalWrite(trigPin, HIGH);          // 트리거 핀 HIGH로 설정하여 초음파 송신
  delayMicroseconds(10);                // 10 마이크로초 동안 
  digitalWrite(trigPin, LOW);           // 초음파 송신 종료
  
  duration = pulseIn(echoPin, HIGH);     // 에코 핀에서 초음파의 왕복 시간 측정
  
  distanceCm = duration * 0.034/2; // 거리 계산
  
  distanceInch = distanceCm * 0.393701; // 인치로 변환
  
  Serial.print("Distance: ");
  Serial.print(distanceCm);              // 거리 (cm)
  Serial.print("(cm)  ");
  Serial.print(distanceInch);            // 거리 (인치)
  Serial.println("(inch)");
  
  delay(1000);                           // 1초 대기
}
```
<img src = "https://github.com/john020202/SMART-DEVICE_24/assets/91440432/d2a37997-b77b-466e-9cd1-58c658a18097" width="570">

📖 이러한 출력 결과를 통해 사용자는 센서로부터 얻은 거리를 쉽게 확인할 수 있습니다.

<strong>⭐작동원리와 간단한 코드설명⭐</strong>

     ➡️ trigPin과 echoPin을 12번 핀과 14번 핀으로 설정합니다. 초음파 센서는 트리거 핀을 통해 초음파를 발사하고, 
        에코 핀을 통해 초음파가 되돌아오는 시간을 측정합니다.

     ➡️ duration은 초음파의 왕복 시간을 저장하는 변수입니다. 
         distanceCm은 거리를 센티미터 단위로, distanceInch는 거리를 인치 단위로 저장하는 변수입니다.

     ➡️ loop() 함수에서는 다음과 같은 작업을 반복합니다 ->

         trigPin을 LOW로 설정하여 초음파 송신을 위한 초기화를 합니다.

         2마이크로초 동안 대기한 후, trigPin을 HIGH로 설정하여 초음파를 발사합니다.

         10 마이크로초 동안 초음파를 발사한 후, 다시 trigPin을 LOW로 설정하여 초음파 송신을 종료합니다.

         pulseIn() 함수를 사용하여 에코 핀에서 초음파의 왕복 시간을 측정합니다. 

         이 시간은 초음파가 발사되고 되돌아오는 데 걸린 시간을 나타냅니다.

         왕복 시간을 이용하여 거리를 계산합니다. 음속이 34cm/ms로 가정하고, 왕복 시간을 2로 나누어서 실제 거리를 구합니다.

         거리를 센티미터와 인치로 변환하여 시리얼 모니터에 출력합니다.

         1초의 딜레이를 준 후 작업을 반복합니다.

<strong>⭐학습포인트⭐</strong>

     ➡️ 초음파 센서 동작 이해: 초음파 센서가 어떻게 작동하며, 
         왜 초음파가 물체에 부딪혀 돌아오면 거리를 측정할 수 있는지에 대한 이해를 얻습니다.

     ➡️ 아날로그-디지털 신호 처리: 센서가 반환하는 디지털 시간 값을 거리로 변환하는 방법을 배우고, 
         이를 통해 센서로부터 수신된 정보를 해석하는 능력을 키웁니다.

     ➡️ 측정 값의 단위 변환: 센서에서 얻은 측정 값의 단위를 변환하고 이를 활용하여 다양한 응용을 구현합니다.

---------------------------------------------------------------------------------------------------------------------------------------------------------

No.2 초음파센서값 Publish

⭐ 초음파 센서 데이터를 발행하는 Publisher를 만들어 보겠습니다.

⭐ 이 코드는 ESP32 보드를 사용하여 WiFi 네트워크에 연결하고 MQTT 브로커에 연결하여 초음파 센서의 값을 읽어 MQTT 토픽에 발행하는 예제입니다.
 
⭐ 준비물 : ESP32, ESP32 확장 실드, 초음파 센서

📖 실습에 앞서 플레이스토어에서 “MQTT”를 검색하고 IoT MQTT Panel을 설치합니다.

<img src = "https://github.com/john020202/SMART-DEVICE_24/assets/91440432/de7205ee-ba44-4b8a-865f-fcd008870ea5" width="300">

<br><br>

📖 설치가 완료되면 앱을 실행하여 mqtt 브로커 연결 설정을 먼저 해야 합니다.


📖 SETUP A CONNECTION를 클릭하고 오른쪽 그림을 참고하여,

📖 Connection name에는 "모스키토", Broker web/IP address에는 "test.mosquitto.org", 그리고 Port에는 "1883"포트를 추가 작성해줍니다.

📖 그리고 "Add Dashboard" 영역에 "+"를 클릭하여 "초음파 센서" 대시 보드도 추가합니다.

📖 "Create"버튼을 클릭하고 connection리스트로 넘어갑니다.

<img src = "https://github.com/john020202/SMART-DEVICE_24/assets/91440432/2261076a-eec5-4952-beb1-c0a61f150caf" width="500">

<br><br>

📖 "모스키토"를 클릭하여 "초음파 센서" 대시보드로 진입합니다.

📖 "ADD PANNEL"을 눌러 "Text Log" 판넬을 추가해 줍니다.

<img src = "https://github.com/john020202/SMART-DEVICE_24/assets/91440432/fe62d002-b16d-4b92-8278-e56ab1f4af89" width="500">

<br><br>

📖 판넬 이름, 구독할 Topic이름 정보 등을 설정하고 ‘CREATE’버튼을 클릭해 줍니다.

<img src = "https://github.com/john020202/SMART-DEVICE_24/assets/91440432/a1ed6eaa-1b9b-4971-bcb3-47a240a82f8c" width="250">

<br><br>

``` c++
#include <WiFi.h>          //Wi-Fi 연결 관련 라이브러리
#include <PubSubClient.h>  //MQTT 프로토콜을 사용하기 위한 라이브러리

// 다음 변수들을 당신의 SSID와 비밀번호로 대체하세요.
const char* ssid = "Wifi5.0";          // 사용하는 WiFi 네트워크 이름 (SSID)
const char* password = "102810281028";  // 사용하는 WiFi 네트워크 비밀번호

const int trigPin = 12;  // 초음파 센서의 트리거 핀
const int echoPin = 14;  // 초음파 센서의 에코 핀

// MQTT 브로커 IP 주소를 여기에 입력하세요 (예: "192.168.1.144")
const char* mqtt_server = "test.mosquitto.org";
const int mqttPort = 1883;

WiFiClient espClient;
PubSubClient client(espClient);

long lastMsgTime = 0;

void setup() {
  Serial.begin(115200);
  setup_wifi();
  client.setServer(mqtt_server, mqttPort);

  pinMode(echoPin, INPUT);  // 에코 핀을 입력으로 설정
  // 트리거 핀 초기화
  pinMode(trigPin, OUTPUT);
  digitalWrite(trigPin, LOW);
  delayMicroseconds(2);
}

void setup_wifi() {
  delay(10);
  // Wi-Fi 네트워크에 연결 시작
  Serial.println();
  Serial.print("연결 중인 Wi-Fi: ");
  Serial.println(ssid);

  WiFi.begin(ssid, password);

  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }

  Serial.println("");
  Serial.println("Wi-Fi 연결됨");
  Serial.println("IP 주소: ");
  Serial.println(WiFi.localIP());
}

void reconnect() {
  // 연결이 될 때까지 반복
  while (!client.connected()) {
    Serial.print("MQTT 연결 시도 중...");
    // 랜덤 클라이언트 ID 생성
    String clientId = "ESP32Client-";
    clientId += String(random(0xffff), HEX);
    Serial.print("클라이언트 ID: ");
    Serial.println(clientId);
    // 연결 시도
    if (client.connect(clientId.c_str())) {
      Serial.println("연결됨");
    } else {
      Serial.print("실패, rc=");
      Serial.print(client.state());
      Serial.println(" 5초 후 다시 시도");
      // 5초 대기 후 다시 시도
      delay(5000);
    }
  }
}

void loop() {
  if (!client.connected()) {
    reconnect();
  }
  // 클라이언트가 메시지를 처리하고 서버와 연결 유지
  client.loop();

  long now = millis();
  if (now - lastMsgTime > 1000) {  //1초 간격
    lastMsgTime = now;
    // 초음파 센서 값을 읽어옵니다.
    float sensorValue = readUltrasonicSensor();
    char sensorString[8];
    dtostrf(sensorValue, 1, 2, sensorString);
    client.publish("user1/esp32/ultra", sensorString);
  }
}

float readUltrasonicSensor() {
  // 트리거 핀을 10 마이크로초 동안 HIGH로 설정하여 초음파를 발사합니다.
  digitalWrite(trigPin, HIGH);
  delayMicroseconds(10);
  digitalWrite(trigPin, LOW);

  // 에코 핀에서 펄스의 지속 시간을 측정합니다.
  pinMode(echoPin, INPUT);
  float duration = pulseIn(echoPin, HIGH);

  // 소리의 속도를 기준으로 거리를 계산합니다.(343m/s로 가정)
  float distance = duration * 0.0343 / 2.0;

  return distance;
}

```
<img src = "https://github.com/john020202/SMART-DEVICE_24/assets/91440432/bc4563f9-6040-49d1-9047-e9137df75c05" width="450">

📖 시리얼 모니터에 "연결됨"이 표시되면 Publisher는 메세지 전송을 시작합니다. 

📖 MQTT Dashboard앱을 확인합니다. 초음파센서에 물체를 가까이 대어보며 위젯에서 센서값의 변화를 관찰합니다. 

📖 Broker가 외부에 있으므로 ESP32가 있는 장소 밖에서도 대시보드가 동작합니다.

⭐대시보드 출력화면⭐

https://github.com/john020202/SMART-DEVICE_24/assets/91440432/7043d661-07cd-4714-84cb-cef91b9841d3


<strong>⭐작동원리와 간단한 코드설명⭐</strong>

     ➡️ trigPin과 echoPin: 초음파 센서의 트리거 핀과 에코 핀의 핀 번호입니다.

     ➡️ mqtt_server와 mqttPort: MQTT 브로커의 IP 주소와 포트 번호입니다.

     ➡️ client.setServer(mqtt_server, mqttPort): MQTT 브로커의 IP 주소와 포트 번호를 설정합니다.


<strong>⭐Reconnect 함수⭐</strong>

          1. reconnect() 함수는 MQTT 연결이 끊어졌을 때 호출됩니다. 이 함수에서는 MQTT 브로커에 다시 연결을 시도합니다.

          2. while (!client.connected()): MQTT 연결이 될 때까지 기다립니다.

          3. Serial.print("MQTT connection attempt..."): 시리얼 모니터에 메시지를 출력합니다.

          4. String clientId = "ESP32Client-": 랜덤 클라이언트 ID를 생성합니다.

          5. clientId += String(random(0xffff), HEX): 랜덤 16진수 값을 클라이언트 ID에 추가합니다.

          6. Serial.print("Client ID: "): 시리얼 모니터에 클라이언트 ID를 출력합니다.

          7. if (client.connect(clientId.c_str())): MQTT 브로커에 연결을 시도합니다.

          8. Serial.println("Connected"): MQTT 연결이 되었음을 출력합니다.

          9. else: 연결이 실패할 경우 5초 후에 다시 시도합니다.

<strong>⭐Loop 함수⭐</strong>

         1. if (!client.connected()): MQTT 연결이 끊어졌을 때 다시 연결을 시도합니다.

         2. reconnect(): reconnect() 함수를 호출하여 MQTT 브로커에 다시 연결을 시도합니다.

         3. client.loop(): MQTT 메시지를 처리합니다.

         4. long now = millis(): 현재 시간을 밀리초 단위로 가져옵니다.

         5. if (now - lastMsgTime > 1000): 1초가 경과했을 때 초음파 센서의 값을 읽어 MQTT 토픽에 발행합니다.

         6. lastMsgTime = now: 마지막 메시지 시간을 업데이트합니다.

         7. float sensorValue = readUltrasonicSensor(): 초음파 센서의 값을 읽어옵니다.

         8. char sensorString[8]: 센서 값을 문자열로 변환합니다.

         9. dtostrf(sensorValue, 1, 2, sensorString): 센서 값을 1자리 소수점으로 문자열로 변환합니다.

         10. client.publish("user1/esp32/ultra", sensorString): MQTT 토픽에 센서 값을 발행합니다.


<strong>⭐학습포인트⭐</strong>

     ➡️ PubSubClient.h 라이브러리를 사용하여 MQTT 프로토콜을 구현합니다.

     ➡️ client 객체를 생성하여 MQTT 브로커에 연결합니다.

     ➡️ reconnect() 함수에서는 MQTT 브로커에 연결을 시도하고, 연결이 성공하면 클라이언트 ID를 출력합니다.

     ➡️ MQTT 프로토콜을 사용하여 메시지를 발행하고 구독하는 방법을 알게됩니다.

---------------------------------------------------------------------------------------------------------------------------------------------------------

No.3 능동 부저 제어 실습

⭐ 능동 부저는 전기 신호를 가지고 직접 소리를 발생시키는 부저입니다.

⭐ ESP로 부저를 켜고 끄는 간단한 예제를 실행해 보겠습니다.

⭐ 준비물 :  ESP32, ESP32 확장 실드, 능동부저

``` c++
const int buzzerPin = 2; //led 핀 번호 설절
 
void setup (){
  pinMode (buzzerPin,OUTPUT );//buzzerPin 을 출력으로 설정
}
 
void loop (){
  digitalWrite (buzzerPin, HIGH ); //buzzerPin 에 HIGH 값 쓰기
  delay (500 ); // 0.5 초 기다리기
  digitalWrite (buzzerPin, LOW ); //buzzerPin 에 LOW 값 쓰기
  delay (1000 ); // 1 초 기다리기
}
```
https://github.com/john020202/SMART-DEVICE_24/assets/91440432/1867a32a-66a1-4013-989a-03ca6c8580be

📖 이러한 과정을 반복함으로써 부저가 0.5초 간격으로 울리고, 1초 간격으로 쉬는 패턴을 만듭니다. 이렇게 하면 부저를 사용하여 간단한 소리 패턴을 생성할 수 있습니다.


<strong>⭐작동원리와 간단한 코드설명⭐</strong>

     ➡️ buzzerPin는 부저가 연결된 핀 번호를 설정합니다. 이 경우에는 2번 핀을 사용합니다.

     ➡️ setup() 함수에서는 buzzerPin을 출력 핀으로 설정합니다. 이렇게 함으로써 아두이노에게 해당 핀을 통해 출력을 보낼 것임을 알립니다.

     ➡️ loop() 함수는 계속 반복됩니다.

        digitalWrite(buzzerPin, HIGH);: 이 코드는 buzzerPin에 HIGH 값을 출력하여 부저를 켭니다. 부저는 전원을 받아 소리를 내게 됩니다.

        delay(500);: 이 코드는 0.5초 동안 실행을 지연시킵니다. 이 시간 동안 부저는 켜진 상태로 유지됩니다.

        digitalWrite(buzzerPin, LOW);: 이 코드는 buzzerPin에 LOW 값을 출력하여 부저를 끕니다. 부저는 전원이 차단되므로 소리를 내지 않습니다.

        delay(1000);: 이 코드는 1초 동안 실행을 지연시킵니다. 이 시간 동안 부저는 꺼진 상태로 유지됩니다.

<strong>⭐학습포인트⭐</strong>

     ➡️ 부저 제어 기술: 부저를 켜고 끄는 방법을 배우고, 부저를 사용하여 원하는 소리를 만드는 방법을 익힙니다.

     ➡️ 디지털 출력 설정: 디지털 핀을 출력으로 설정하는 방법을 배우고, 아두이노에서 부저를 제어하기 위해 어떤 핀을 사용해야 하는지 식별합니다.
                         이를 통해 센서로부터 수신된 정보를 해석하는 능력을 키웁니다.

     ➡️ 시간 지연 기술: delay() 함수를 사용하여 프로그램의 실행을 지연시키는 방법을 익힙니다. 
                        이를 통해 부저를 특정 시간 동안 켜거나 끄는 타이밍을 제어합니다.
  
---------------------------------------------------------------------------------------------------------------------------------------------------------

No.4 능동 부저 MQTT Subcriber

⭐ 준비물 :  ESP32, ESP32 확장 실드, 능동부저

📖 이 코드는 ESP32 보드를 사용하여 Wi-Fi 네트워크에 연결하고, MQTT 프로토콜을 사용하여 메시지를 발행하고 구독합니다. 또한, 부저를 제어하는 코드를 포함합니다.

📖 같은 브로커를 사용할 예정이므로 점 세 개를 클릭하여 “Add new dashboard”를 선택해 줍니다.

📖 대시보드 이름을 입력하고 ‘CREATE’버튼을 클릭해 줍니다.

<img src = "https://github.com/john020202/SMART-DEVICE_24/assets/91440432/b1f6c036-27bc-4da1-a769-008f2709750a" width="450">

<br><br>

📖 화면 아래 쪽에서 ‘부저’ 대시 보드를 클릭해 줍니다.

📖 ‘Add Panel’을 클릭하고 ‘Switch’를 추가하여 줍니다.

<img src = "https://github.com/john020202/SMART-DEVICE_24/assets/91440432/c98191e0-1c15-4035-9777-48a5a8d514e2" width="450">

<br><br>

📖 Topic”값을 “user1/esp32/buzzer”로 정하여 줍니다.

<img src = "https://github.com/john020202/SMART-DEVICE_24/assets/91440432/bce5ca50-7620-41cf-bc2f-14bd9c50406b" width="300">

<br><br>

📖 위젯에서 Toggle on하면 “user1/esp32/buzzer 1” 메시지가 전달되고 부저가 울립니다. 

📖 Toggle off하면 “user1/esp32/buzzer 0” 메시지가 전달되고 부저가 꺼집니다.

<img src = "https://github.com/john020202/SMART-DEVICE_24/assets/91440432/d734179f-e4ac-4139-a041-3dfbe1d18dcb" width="400">


``` c++
#include <WiFi.h>
#include <PubSubClient.h>
 
// 다음 변수들을 당신의 SSID와 비밀번호로 대체하세요.
const char* ssid = "Wifi5.0";
const char* password = "102810281028";

// MQTT 브로커 IP 주소를 여기에 입력하세요 (예: "192.168.1.144")
const char* mqtt_server = "test.mosquitto.org";
const int mqttPort = 1883 ;
const char * mqttTopic = "user1/esp32/buzzer"; // 사용자에 맞게 변경
const int buzzerPin = 2 ; // 부저에 연결된 GPIO 핀 번호
 
WiFiClient espClient;
PubSubClient client(espClient);

void setup_wifi() {
  delay(10);
  // Wi-Fi 네트워크에 연결 시작
  Serial.println();
  Serial.print("연결 중인 Wi-Fi: ");
  Serial.println(ssid);

  WiFi.begin(ssid, password);

  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }

  Serial.println("");
  Serial.println("Wi-Fi 연결됨");
  Serial.println("IP 주소: ");
  Serial.println(WiFi.localIP());
}
 
void setup(){
    // 시리얼 통신 초기화
  Serial.begin(115200);
  // Wi-Fi 연결 설정
  setup_wifi();

  client.setServer(mqtt_server, mqttPort);
  client.setCallback(callback);
 
  // 부저 핀을 출력 모드로 설정
  pinMode(buzzerPin,OUTPUT);
}
 
void loop(){
  if(!client.connected()){
    reconnect();
  }
  client.loop();//MQTT 클라이언트를 유지하기 위해 호출
}
 
void callback(char*topic , byte *payload , unsigned int length){
  Serial.print("Receivedmessage: ");
  Serial.print(topic);
  Serial.print(" ");
  for(int i = 0 ; i <length;i++){
    Serial.print((char)payload[i]);
  }
  Serial.println();
 
  if(strcmp(topic, mqttTopic)== 0){
    if(payload[0] == '1'){
     // 부저를 켜는 코드 작성
     digitalWrite(buzzerPin, HIGH); 
    }else if(payload[0] == '0'){
     // 부저를 끄는 코드 작성
     digitalWrite(buzzerPin, LOW); 
    }
  }
}
 
void reconnect(){
  while(!client.connected()){
    Serial.print("Connectingto MQTT Broker...");
   String clientId = "ESP32Client-";
   clientId += String(random(0xffff), HEX);
    if(client.connect(clientId.c_str())){
     Serial.println("Connected to MQTT Broker");
     client.subscribe(mqttTopic);
    }else {
     Serial.print("Failed, rc=");
     Serial.print(client.state());
     Serial.println("Retrying in 5 seconds...");
     delay(5000);
    }
  }
}
```

https://github.com/john020202/SMART-DEVICE_24/assets/91440432/605c3c7e-9ab4-4318-8483-ce4353127f3a

<strong>⭐작동원리와 간단한 코드설명⭐</strong>

         1. ESP32 보드가 Wi-Fi 네트워크에 연결됩니다.

         2. ESP32 보드가 MQTT 브로커에 연결됩니다.

         3. ESP32 보드가 구독된 토픽에 구독됩니다.

         4. MQTT 메시지가 수신되면 콜백 함수가 호출됩니다.

         5. 콜백 함수가 페이로드를 확인하고 부저를 켜거나 끕니다.

         6. MQTT 연결이 끊어질 때 재연결 함수가 호출됩니다.

         7. 메인 루프는 MQTT 연결을 유지하고 수신된 메시지를 확인합니다.


<strong>⭐MQTT 연결⭐</strong>

     ➡️ Wi-Fi 네트워크에 연결된 후, setup() 함수는 MQTT 연결을 설정합니다.

     ➡️ client.setServer() 함수를 사용하여 MQTT 브로커의 IP 주소와 포트 번호를 설정합니다.

     ➡️ client.setCallback() 함수를 사용하여 콜백 함수를 설정합니다. 콜백 함수는 MQTT 메시지를 수신할 때 호출됩니다. 

<strong>⭐콜백 함수⭐</strong>  

     ➡️ callback() 함수는 MQTT 메시지를 수신할 때 호출됩니다. 이 함수는 세 개의 매개변수를 받습니다. 

     ➡️ topic 매개변수는 수신된 메시지의 토픽 이름입니다. payload 매개변수는 메시지의 페이로드입니다. length 매개변수는 페이로드의 길이입니다.

     ➡️ 콜백 함수가 수신된 토픽이 구독된 토픽과 동일한지 확인합니다. 

     ➡️ 동일하면 페이로드를 확인합니다. 페이로드가 '1'이면 부저를 켜고, 페이로드가 '0'이면 부저를 끕니다.

<strong>⭐학습포인트⭐</strong>

     ➡️ 콜백 함수의 개념을 이해합니다.

     ➡️ MQTT 메시지를 수신할 때 콜백 함수가 호출되는 방법을 배웁니다.
 
     ➡️ MQTT 프로토콜을 사용하여 메시지를 발행하고 받는 방법을 배웠습니다.
                        

## 6. 결론

이번 실습를 통해 ESP32 보드를 Wi-Fi 네트워크에 연결하고 MQTT 프로토콜을 사용하여 부저를 제어하는 방법을 배웠습니다. 이를 통해 PubSubClient 라이브러리를 사용하여 MQTT 토픽에 구독하고 메시지를 받는 방법도 익혔습니다. 또한, Wi-Fi 연결의 중요성을 이해했습니다.

이번 실습은 저에게 좋은 학습 경험이었습니다. ESP32 보드, Wi-Fi 연결, MQTT 프로토콜을 사용하여 부저를 제어하는 방법을 배웠습니다. 이번 실습은 어려웠지만, 온라인 리 커뮤니티와 학습자료의 도움으로 어려움을 극복하고 프로젝트를 완성할 수 있었습니다.



 