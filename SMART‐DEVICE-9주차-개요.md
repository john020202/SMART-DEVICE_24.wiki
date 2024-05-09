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

<strong>⭐Broker(중개인)⭐</strong>

     ➡️ Broker는 Publishr (발행자)와 Subscriber (구독자) 사이에 메시지를 관리하여 전송해주는 중앙 관리자입니다.

     ➡️ Publishr가 발행한 Topic을 가지고 있고, Subscriber는 Topic 기준으로 Broker에 구독을 요청합니다.

<strong>⭐Topic(화제)⭐</strong>

     ➡️ Topic은 Publish와 Subscriber가 발행하고 구독할 수 있는 채널입니다.

     ➡️ Publisher와 Subscriber는 Topic을 기준으로 메시지를 발행하거나 구독합니다.

     ➡️ Topic은 문자열로 구성되어 있기 때문에 계층적으로 구성할 수 있어 대량의 센서 기기들을 효율적으로 관리할 수 있습니다.

📖 이 그림은 MQTT (Message Queuing Telemetry Transport) 프로토콜을 시각적으로 설명하는 다이어그램입니다. 

📖 이 프로토콜은 장치 간의 경량 통신에 사용됩니다. 

📖 그림의 중앙에는 "MQTT Broker"라고 표시된 큰 빨간 원이 있으며, 이는 메시지 교환을 중재하는 중앙 서버 역할을 합니다. 

📖 중앙 브로커 주변에는 MQTT 클라이언트를 나타내는 작은 원이 여섯 개 있으며, 브로커 양쪽에 각각 세 개씩 배치되어 있습니다. 

📖 각 클라이언트 원에는 예시 장치와 MQTT 브로커와의 데이터 흐름을 나타내는 화살표가 있습니다.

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

## 5. No.1 초음파 센서 거리 측정

⭐ 초음파 센서는 음파 파동을 사용하여 거리를 측정하는 센서입니다.

⭐ 초음파 센서를 ESP32에 연결해 거리를 측정해 보겠습니다 

⭐ 준비물 : ESP32, ESP32 확장 실드, 초음파 센서

<img src = "https://github.com/john020202/SMART-DEVICE_24/assets/91440432/86814624-2fc5-4a21-8d1c-09f546e2a463" width="470">

📖 이 코드는 ESP32를 사용하여 DHT11 온습도 센서로부터 데이터를 읽고, 웹 서버를 통해 해당 데이터를 표시하는 예제입니다.
``` c++
#include <WiFi.h>
#include <AsyncTCP.h>
#include <ESPAsyncWebSrv.h>
#include <Adafruit_Sensor.h>
#include <DHT.h>

// 실습 환경의 WIFI아이디와 비밀번호로 수정하세요.
const char* ssid = "WIFI 이름";
const char* password = "WIFI 비밀번호";

#define DHTPIN 18     // DHT 센서에 연결된 디지털 핀

// 사용 중인 센서 유형으로 변경하세요. DHT11, DHT22, DHT21
#define DHTTYPE    DHT11     // 
// 온습도 센서 객체 생성
DHT dht(DHTPIN, DHTTYPE);

// 80번 포트에서 AsyncWebServer 객체 생성
AsyncWebServer server(80);

// DHT 온도 읽기 함수
String readDHTTemperature() {
  // 센서 읽기는 최대 2초가 소요될 수 있습니다. (센서가 매우 느립니다.)
  // 기본값으로 섭씨로 온도 읽기
  float t = dht.readTemperature();
  // 화씨로 온도 읽으려면 매개 변수를 true로 설정
  //float t = dht.readTemperature(true);
  // 읽기 실패 시 조기에 종료하고 다시 시도합니다.
  if (isnan(t)) {
    Serial.println("DHT 센서에서 읽기 실패!");
    return "--";
  }
  else {
    Serial.println(t);
    return String(t);
  }
}

// DHT 습도 읽기 함수
String readDHTHumidity() {
  // 센서 읽기는 최대 2초가 소요될 수 있습니다. (센서가 매우 느립니다.)
  float h = dht.readHumidity();
  if (isnan(h)) {
    Serial.println("DHT 센서에서 읽기 실패!");
    return "--";
  }
  else {
    Serial.println(h);
    return String(h);
  }
}

// 인덱스 HTML 페이지
const char index_html[] PROGMEM = R"rawliteral(
<!DOCTYPE HTML>
<html>
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <link rel="stylesheet" 
    href="https://use.fontawesome.com/releases/v5.7.2/css/all.css" 
    integrity=
    "sha384-fnmOCqbTlWIlj8LyTjo7mOUStjsKC4pOpQbqyi7RrhN7udi9RwhKkMHpvLbHG9Sr" 
    crossorigin="anonymous">
  <style>
    html {
      font-family: Arial;
      display: inline-block;
      margin: 0px auto;
      text-align: center;
    }
    h2 { font-size: 3.0rem; }
    p { font-size: 3.0rem; }
    .units { font-size: 1.2rem; }
    .dht-labels {
      font-size: 1.5rem;
      vertical-align: middle;
      padding-bottom: 15px;
    }
  </style>
</head>
<body>
  <h2>ESP32 DHT Server</h2>
  <p>
    <i class="fas fa-thermometer-half" style="color:#059e8a;"></i>
    <span class="dht-labels">온도</span>
    <span id="temperature">%TEMPERATURE%</span>
    <sup class="units">&deg;C</sup>
  </p>
  <p>
    <i class="fas fa-tint" style="color:#00add6;"></i>
    <span class="dht-labels">습도</span>
    <span id="humidity">%HUMIDITY%</span>
    <sup class="units">&percnt;</sup>
  </p>
</body>
<script>
setInterval(function() {
  // XMLHttpRequest 객체를 사용하여 "/temperature" 엔드포인트로 GET 요청을 전송
  var xhttp = new XMLHttpRequest();
  xhttp.onreadystatechange = function() {
    if (this.readyState == 4 && this.status == 200) {
      // 요청이 완료되고 성공적인 응답을 받았을 때, 온도 값을 업데이트합니다.
      document.getElementById("temperature").innerHTML = this.responseText;
    }
  };
  xhttp.open("GET", "/temperature", true);
  xhttp.send();
}, 2000); // 2초 간격으로 업데이트합니다.

setInterval(function() {
  // XMLHttpRequest 객체를 사용하여 "/humidity" 엔드포인트로 GET 요청을 전송
  var xhttp = new XMLHttpRequest();
  xhttp.onreadystatechange = function() {
    if (this.readyState == 4 && this.status == 200) {
      // 요청이 완료되고 성공적인 응답을 받았을 때, 습도 값을 업데이트합니다.
      document.getElementById("humidity").innerHTML = this.responseText;
    }
  };
  xhttp.open("GET", "/humidity", true);
  xhttp.send();
}, 2000); //2초 간격으로 업데이트합니다.
</script>
</html>
)rawliteral";

// 플레이스홀더를 DHT 값으로 대체하는 함수
String processor(const String& var){
  if(var == "TEMPERATURE"){
    return readDHTTemperature();
  }
  else if(var == "HUMIDITY"){
    return readDHTHumidity();
  }
    return String();
}

void setup(){
  // 디버깅용 시리얼 포트 설정
  Serial.begin(115200);

  dht.begin();

  // Wi-Fi 연결
  WiFi.begin(ssid, password);
  while (WiFi.status() != WL_CONNECTED) {
    delay(1000);
    Serial.println("Wi-Fi에 연결 중...");
}

// ESP32 로컬 IP 주소 출력
Serial.println(WiFi.localIP());

// 루트(/) 웹 페이지 라우팅
server.on("/", HTTP_GET, [](AsyncWebServerRequest *request){
  request->send_P(200, "text/html", index_html, processor);
});

// "/temperature" 엔드포인트에 대한 GET 요청 처리
server.on("/temperature", HTTP_GET, [](AsyncWebServerRequest *request){
  request->send_P(200, "text/plain", readDHTTemperature().c_str());
});

// "/humidity" 엔드포인트에 대한 GET 요청 처리
server.on("/humidity", HTTP_GET, [](AsyncWebServerRequest *request){
  request->send_P(200, "text/plain", readDHTHumidity().c_str());
});

// 서버 시작
server.begin();
}

void loop(){

}
```
<img src = "https://github.com/john020202/SMART-DEVICE_24/assets/91440432/083e50d4-24b5-42e1-96e9-5a92c9f9e31b" width="570">
<img src = "https://github.com/john020202/SMART-DEVICE_24/assets/91440432/5601a59a-eae1-4bd3-94f4-dee5e7daf777" width="570">

<strong>⭐Ngrok를 이용한 외부 서버 이용방법⭐</strong>

     ➡️ 웹 서버를 외부에서 운영하기 위해서는 먼저 Ngrok에 가입해야 합니다.
     ➡️ Ngrok에서 가입이 완료되면 "Your Authtoken" 메뉴에서 인증 키를 복사하고, Ngrok 프로그램을 다운로드해야 합니다.
     ➡️ 다운로드가 완료되면 명령 프롬프트 창을 실행하여 인증 키 값을 저장합니다. 
     ➡️ 정상적으로 실행한다면 명령 프롬프트 창에서 'ngrok http http://localhost:8080'과 같은 형식으로 저장해주세요.
     ➡️ 결론적으로 외부 서버로 호스팅한 URL을 할당받게 되면 외부 네트워크에 있는 브라우저 주소창에 URL을 입력하여 결과를 확인할 수 있습니다. 
     ➡️ 이렇게 포워딩한 주소를 사용하여 외부에서 쉽게 자신이 만든 웹 서버에 접속할 수 있습니다.
  
<br><br><br>

## 6. 결론

이번 8주차 학습에서는 포트 포워딩을 통해 내부 네트워크의 서버를 외부로 노출하고, Ngrok와 같은 서비스를 활용하여 서버를 외부로 연결하는 방법에 대해 배웠습니다. 또한 웹 애플리케이션을 외부로 배포하여 다수의 사용자에게 서비스를 제공하는 유사한 경험을 했습니다. 이를 통해 실제 인터넷 환경에서의 웹 개발과 배포에 대한 경험을 쌓을 수 있었으며, 네트워크 관리와 웹 개발에 대한 실전 경험을 얻을 수 있어 매우 유익한 시간이었습니다.





 