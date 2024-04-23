OVERVIEW
========
<br>

* **동기(Synchronous)와 비동기(Asynchronous) 방식**
* **IPv4와 IPv6** 
* **포트 포워딩 (Port Forwarding) 그리고 터널링(Tunneling)** 
* **DNS 그리고 DDNS**
* **WEB Server 실습**
* **결론**
-------

## 1. 동기(Synchronous)와 비동기(Asynchronous) 방식

동기와 비동기는 컴퓨터 프로그램이나 시스템에서 작업을 수행하는 방식을 설명하는 개념입니다. 두 방식은 작업의 처리와 완료를 어떻게 다루는지에 따라 구분됩니다.

<strong>⭐동기 방식⭐</strong>

     ➡️ 동기 방식은 작업을 순차적으로 처리하고, 한 작업이 완료될 때까지 다음 작업을 기다리는 방식입니다.
     ➡️ 프로그램이나 시스템은 각 작업이 완료될 때까지 대기 상태에 있으며, 작업이 끝날 때까지 다음 코드 실행이 차단됩니다.
     ➡️ 이는 작업의 순서와 완료 여부를 명확하게 파악할 수 있게 해줍니다.
     ➡️ 일반적으로 동기 방식은 간단하고 직관적이지만, 작업이 오래 걸리거나 블록킹 작업이 있을 경우 전체 프로그램의 성능에 영향을 줄 수 있습니다.

<br/>

<strong>⭐비동기 방식⭐</strong>

     ➡️ 비동기 방식은 작업을 동시에 처리하고, 작업이 완료되지 않았더라도 다음 작업을 진행하는 방식입니다.
     ➡️ 작업이 완료되면 결과를 처리하거나 콜백(callback)을 통해 이벤트를 발생시킵니다.
     ➡️ 이는 대기 시간을 최소화하고 병렬성을 활용하여 시스템의 성능을 향상시킬 수 있습니다.
     ➡️ 비동기 방식은 주로 네트워크 요청, 파일 I/O 등의 작업에 사용되며, 블록킹 작업이나 장기 실행 작업에 적합합니다. 

<br/>

<strong>⭐동기 vs. 비동기⭐</strong>

<img src = "https://github.com/john020202/SMART-DEVICE_24/assets/91440432/5029d499-66ac-44d6-85b3-1a55c94bbcdd" width="670">

📖 동기와 비동기 방식은 프로그램이나 시스템의 작업 처리 방식을 결정하는 중요한 개념입니다. 

📖 각 방식은 다른 상황에 적합하며, 작업의 특성과 요구사항에 따라 적절한 방식을 선택해야 합니다. <br><br><br>

## 2. IPv4와 IPv6

🖥️ 인터넷 프로토콜(IP, Internet Protocol)은 인터넷에서 데이터 패킷의 전달을 관리하는 주요 프로토콜 중 하나입니다. 

🖥️ IPv4와 IPv6는 두 가지 주요한 IP 프로토콜로, 네트워크에서 장치를 식별하고 통신을 가능하게 합니다.

<strong>⭐IPv4⭐</strong>

     ➡️ IPv4는 현재 널리 사용되고 있는 인터넷 프로토콜의 이전 버전입니다.
     ➡️ IPv4 주소는 32비트로 표현되며, 대략 42억개의 주소를 제공합니다.
     ➡️ 그러나 인터넷 사용량의 증가로 IPv4 주소 부족 문제가 발생하고 있습니다.
     ➡️ IPv4 주소는 네트워크에 연결된 각 장치에 고유한 식별자 역할을 합니다. 

<br/>

<strong>⭐IPv6⭐</strong>

     ➡️ IPv6는 다음 세대 인터넷 프로토콜로, IPv4의 한계를 극복하기 위해 개발되었습니다.
     ➡️ IPv6 주소는 128비트로 표현되며, 약 340억개의 주소를 제공합니다.
     ➡️ 이는 IPv4 주소 고갈 문제를 해결하고 더 많은 장치를 인터넷에 연결할 수 있도록 합니다.
     ➡️ IPv6는 향상된 보안, 향상된 품질 및 서비스(QoS), 자동 구성 등의 기능을 제공합니다.

<br/>

<strong>⭐IPv4 vs. IPv6⭐</strong>

<img src = "https://github.com/john020202/SMART-DEVICE_24/assets/91440432/4b106916-6bcb-4bce-b3ff-972e29af9a9d" width="670">

📖 IPv4와 IPv6는 모두 네트워크에서 장치를 식별하고 통신을 가능하게 하는 중요한 프로토콜입니다. 

📖 IPv6는 IPv4의 주소 고갈 문제를 해결하고 미래의 인터넷 요구 사항을 충족시키기 위해 개발되었습니다. 

📖 현재 전환 과정이 진행 중이며, 앞으로 IPv6의 사용이 더욱 확대될 것으로 예상됩니다. <br><br><br>

## 3.포트 포워딩 (Port Forwarding) 그리고 터널링(Tunneling)

<strong>⭐포트 포워딩 (Port Forwarding)⭐</strong>

🖥️ 포트 포워딩은 네트워크에서 특정 포트로 들어오는 트래픽을 다른 포트로 리디렉션하는 프로세스를 말합니다. 

🖥️ 이는 일반적으로 공유 인터넷 연결이나 방화벽 뒤에 있는 사설 네트워크의 장치들이 외부에서 접근할 수 있도록 하는 데 사용됩니다.

<br/>

<strong>⭐작동 원리⭐</strong>

     ➡️ 라우터나 방화벽은 포트 포워딩 규칙을 설정하여 특정 포트로 들어오는 트래픽을 내부 네트워크의 특정 장치로 전송합니다.
     ➡️ 외부에서 내부 서비스에 접속하려는 경우, 라우터는 외부에서 들어오는 요청을 내부 서비스가 사용하는 포트로 리디렉션하여 내부 서비스에 접속할 수 있도록 합니다.

<br/>

<strong>⭐사용 예시⭐</strong>

     ➡️ 웹 서버 호스팅: 공유 인터넷 연결에 있는 웹 서버에 접근하기 위해 라우터에서 포트 80을 웹 서버의 사설 IP 주소로 포워딩합니다.
     ➡️ 게임 호스팅: 온라인 게임 서버를 호스팅하는 경우, 특정 게임 포트로 들어오는 트래픽을 게임 서버로 포워딩하여 외부 플레이어가 게임에 참여할 수 있게 합니다.

<br/>

<img src = "https://github.com/john020202/SMART-DEVICE_24/assets/91440432/11a0da90-d204-4b05-aee3-23409835c423" width="670">

⭐외부 네트워크에서 웹 서버에 접근하기 위해 포트 80을 내부 웹 서버의 사설 IP 주소로 포워딩하는 것을 보여줍니다.

---------------------------------------------------------------------------------------------------------------------------------------------------------

<strong>⭐터널링 (Tunneling)⭐</strong>

🖥️ 터널링은 하나의 네트워크 연결을 다른 네트워크로 전송하는 기술로, 보안 및 통신을 위해 사용됩니다. 

🖥️ 이를 통해 두 지점 간에 안전한 연결을 만들거나, 네트워크에서 다른 프로토콜을 사용하는 장치 간의 통신을 가능하게 합니다.

<strong>⭐작동 원리⭐</strong>

     ➡️ 터널링은 데이터 패킷을 다른 네트워크로 랩핑하고, 그 안에 새로운 헤더를 추가하여 전송합니다.
     ➡️ 이러한 데이터 패킷은 터널을 따라 전송되며, 도착지에서 원래의 패킷으로 다시 추출됩니다.
     ➡️ 보안 터널링에서는 데이터 암호화 및 인증을 통해 안전한 통신을 보장합니다.

<br/>

<strong>⭐사용 예시⭐</strong>

     ➡️ VPN(Virtual Private Network): 인터넷을 통해 안전한 연결을 제공하는 VPN은 터널링을 사용하여 클라이언트와 서버 간에 안전한 통신을 구축합니다.
     ➡️ IPv6 터널링: IPv6 네트워크 간의 연결을 위해 IPv4 네트워크를 터널링하여 IPv6 패킷을 전송하는 것이 일반적입니다.

<br/>

<img src = "https://github.com/john020202/SMART-DEVICE_24/assets/91440432/da7515eb-67bb-45a9-acd9-62599ec29acd" width="670">

⭐클라이언트와 서버 간에 VPN 터널을 설정하여 인터넷을 통해 안전한 통신을 가능하게 합니다. 클라이언트와 서버 간의 통신은 터널을 통해 암호화되어 전송됩니다.
<br/><br/>

📖 포트 포워딩과 터널링은 네트워크에서 특정 서비스에 접근하거나, 안전한 통신을 위해 중요한 역할을 합니다. 

📖 이러한 기술들은 네트워크 구성 및 보안 측면에서 중요하며, 각각의 사용 사례에 따라 적절한 방법을 선택해야 합니다.

<br><br><br>

## 4. DNS 그리고 DDNS

<strong>⭐DNS (도메인 이름 시스템)⭐</strong>

🖥️ 도메인 이름 시스템(Domain Name System, DNS)은 인터넷에서 사용되는 주소 해석 시스템입니다. 

🖥️ 이는 사용자가 사람이 이해할 수 있는 도메인 이름(예: www.example.com)을 컴퓨터가 이해할 수 있는 IP 주소(예: 192.0.2.1)로 변환하는 역할을 합니다.

<strong>⭐작동 원리⭐</strong>

     ➡️ 사용자가 도메인 이름을 입력하면 먼저 로컬 DNS 캐시에서 IP 주소를 찾습니다.
     ➡️ 캐시에 없는 경우, DNS 서버에 도메인 이름을 쿼리하여 IP 주소를 요청합니다.
     ➡️ DNS 서버는 계층적인 구조로 구성되어 있으며, 최상위 도메인 서버부터 하위 도메인 서버로 이동하여 도메인 이름에 해당하는 IP 주소를 찾습니다.

<br/>

<strong>⭐사용 예시</strong>

     ➡️ 웹 브라우저에서 도메인 이름을 입력하여 웹 사이트에 접속하는 경우
     ➡️ 이메일 클라이언트에서 이메일 서버의 호스트명을 사용하여 이메일을 보내는 경우

<br/>

<strong>⭐DDNS (다이나믹 도메인 이름 시스템)⭐</strong>

🖥️ 다이나믹 도메인 이름 시스템(Dynamic Domain Name System, DDNS)은 동적 IP 주소를 가진 장치가 항상 일정한 도메인 이름을 통해 액세스할 수 있도록 하는 시스템입니다. 

🖥️ 일반적으로 인터넷 서비스 제공자(ISP)로부터 동적으로 할당된 IP 주소를 사용하는 환경에서 유용합니다.

<br/>

<strong>⭐작동 원리⭐</strong>

     ➡️ DDNS 클라이언트는 동적으로 할당된 IP 주소의 변경을 감지하고, 이를 DDNS 서버에 알립니다.
     ➡️ DDNS 서버는 변경된 IP 주소를 기록하고, 사용자가 설정한 도메인 이름과 해당 IP 주소를 매핑합니다.
     ➡️ 사용자는 항상 일정한 도메인 이름을 통해 DDNS 서버에 연결할 수 있으며, DDNS 서버는 도메인 이름을 해당 IP 주소로 해석하여 사용자를 올바른 장치로 연결합니다.

<br/>

<strong>⭐사용 예시</strong>

     ➡️ 집에서 웹 서버를 운영하는 경우, DDNS를 사용하여 동적 IP 주소로 인해 항상 일정한 도메인 이름으로 웹 서버에 접속할 수 있습니다.
     ➡️ 원격으로 접속해야 하는 IoT 장치를 운영하는 경우, DDNS를 사용하여 장치에 항상 일정한 도메인 이름으로 접근할 수 있습니다.

<br/><br/>

📖 DNS와 DDNS는 인터넷에서 도메인 이름을 IP 주소로 해석하고, 동적 IP 주소를 가진 장치를 식별하기 위해 사용됩니다.
 
📖 DNS는 전 세계적으로 인터넷에서 사용되며, DDNS는 동적 IP 주소를 가진 장치의 접근성을 개선하기 위해 사용됩니다.
 
<br><br><br>

## 5. WEB Server 실습

⭐ ESP32의 내장 LED를 제어하는 웹 서버 예제를 실행해 보겠습니다.

📖 이 코드는 ESPAsyncWebServer 라이브러리를 사용하여 비동기적으로 웹 서버를 구축하고, 웹 페이지를 통해 GPIO 핀을 제어할 수 있도록 합니다.

``` c++
#include <WiFi.h>
#include <AsyncTCP.h>
#include <ESPAsyncWebSrv.h>


// Replace with your network credentials
const char* ssid = "John";
const char* password = "102810281028";

// 현재 출력 상태를 저장하는 보조 변수
String output2State = "off";

// GPIO 핀에 출력 변수 할당
const int output2 = 2;

// Create AsyncWebServer object on port 80
AsyncWebServer server(80);

const char index_html[] PROGMEM = R"rawliteral(
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <link rel="icon" href="data:,">
  <style>
    html { font-family: Helvetica; display: inline-block; 
            margin: 0px auto; text-align: center; }
    .button { background-color: #4CAF50; border: none; 
              color: white; padding: 16px 40px; text-decoration: none; 
              font-size: 30px; margin: 2px; cursor: pointer; }
    .button2 { background-color: #555555; }
  </style>
</head>
<body>
  <h1>ESP32 웹 서버</h1>
  <p>GPIO 2 - 상태 %STATE%</p>
  %BUTTON%
</body>
</html>
)rawliteral";

// Replaces placeholder with button section in your web page
String processor(const String& var){
//Serial.println(var);
  if(var == "STATE")
  {
    return output2State;
  }
  if(var == "BUTTON"){
    String buttons = "";
    
    if (output2State == "off")
    {
      buttons += "<p><a href=\"/2/on\"> \
                  <button class=\"button\">ON</button></a></p>";
    }
    else
    {
      buttons += "<p><a href=\"/2/off\"> \
                  <button class=\"button button2\">OFF</button></a></p>";
    }
    return buttons;
  }
  return String();
}

void setup(){
  // Serial port for debugging purposes
  Serial.begin(115200);
  delay(3000);

  // 출력 변수를 출력으로 초기화
  pinMode(output2, OUTPUT);
  // 출력을 LOW로 설정
  digitalWrite(output2, LOW);
  
  // SSID와 비밀번호로 Wi-Fi 네트워크에 연결
  Serial.print("연결 중: ");
  Serial.println(ssid);
  WiFi.begin(ssid, password);
  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }
  // 로컬 IP 주소 출력 및 웹 서버 시작
  Serial.println("");
  Serial.println("Wi-Fi 연결됨.");
  Serial.println("IP 주소: ");
  Serial.println(WiFi.localIP());
  
  // Route for root / web page
  server.on("/", HTTP_GET, [](AsyncWebServerRequest *request){
    request->send_P(200, "text/html", index_html, processor);
  });

  // Send a GET request to <ESP_IP>/2/on 
  server.on("/2/on", HTTP_GET, [] (AsyncWebServerRequest *request) {
    Serial.println("GPIO 2 ON");
    output2State = "on";
    digitalWrite(output2, HIGH);
    request->send_P(200, "text/html", index_html, processor);
  });

  // Send a GET request to <ESP_IP>/2/off
  server.on("/2/off", HTTP_GET, [] (AsyncWebServerRequest *request) {
    Serial.println("GPIO 2 OFF");
    output2State = "off";
    digitalWrite(output2, LOW);
    request->send_P(200, "text/html", index_html, processor);
  });
  
  // Start server
  server.begin();
}

void loop() {

}
```
<strong>⭐작동 원리⭐</strong>

    ➡️ WiFi 및 AsyncTCP 라이브러리는 Wi-Fi 연결 및 비동기 TCP 통신을 지원합니다.
    ➡️ ESPAsyncWebServer 라이브러리는 비동기 웹 서버를 설정하고 관리하는 데 사용됩니다.
    ➡️ %STATE%와 %BUTTON%은 동적으로 변경되는 상태 및 버튼을 나타냅니다.
    ➡️ 루트 경로에 대한 GET 요청을 처리하고, index_html 파일을 응답으로 보냅니다.
    ➡️ /2/on 및 /2/off 경로에 대한 GET 요청을 처리하고, GPIO 2의 상태를 변경합니다.
    ➡️ 웹 페이지의 동적 요소를 처리하는 함수입니다. %STATE%와 %BUTTON%을 각각 상태와 버튼으로 대체합니다.

<strong>⭐실행 결과⭐</strong>

https://github.com/john020202/SMART-DEVICE_24/assets/91440432/fdaa8777-0d00-4734-88d7-63deb6233785

<strong>⭐학습포인트⭐</strong>

    ➡️ 비동기 웹 서버 구축: AsyncWebServer 라이브러리를 사용하여 비동기 웹 서버를 구축하는 방법을 배울 수 있습니다. 
    ➡️ 이는 동시에 여러 클라이언트 요청을 처리할 수 있는 효율적인 웹 서버를 구축하는 데 도움이 됩니다.
    ➡️ 웹 서버 핸들러: 웹 서버에서 특정 경로에 대한 요청을 처리하는 방법을 배울 수 있습니다. 
    ➡️ 각 경로에 대한 핸들러 함수를 정의하고, 클라이언트 요청에 대한 응답을 생성하는 방법을 학습합니다.
    ➡️ DDNS 구현: 다이나믹 도메인 이름 시스템(DDNS)을 구현하여 동적 IP 주소를 가진 장치에 항상 일정한 도메인 이름을 제공하는 방법을 배울 수 있습니다.
    ➡️ 웹 페이지 동적 업데이트: 웹 페이지의 내용을 동적으로 업데이트하여 사용자 인터페이스를 변경하는 방법을 학습할 수 있습니다. 

<br><br><br>

---------------------------------------------------------------------------------------------------------------------------------------------------------

⭐ DH11 센서 모듈을 이용해 온습도를 측정하는 실습을 해보겠습니다.

⭐ 준비물 : ESP32, ESP32 확장 실드, DH11 센서 모듈

<img src = "https://github.com/john020202/SMART-DEVICE_24/assets/91440432/f780db58-7a62-43bd-a493-f961803ba549" width="470">

📖 이 코드는 DHT11 온도 및 습도 센서를 사용하여 센서로부터 데이터를 읽고 시리얼 모니터를 통해 출력하는 간단한 예제입니다.

``` c++
#include <DHT.h>

#define DHTPIN 18          // DHT11 센서에 연결된 핀 번호

// 사용 중인 센서 유형으로 변경하세요. DHT11, DHT22, DHT21
#define DHTTYPE DHT11     // DHT 센서 유형

DHT dht(DHTPIN, DHTTYPE);

void setup() {
  Serial.begin(115200);
  dht.begin();
}

void loop() {
  delay(2000);  // 2초마다 센서 값을 읽습니다.

  // 온도 및 습도 값 읽기
  float temperature = dht.readTemperature();
  float humidity = dht.readHumidity();

  // 센서 값 출력
  Serial.print("온도: ");
  Serial.print(temperature);
  Serial.print(" °C, 습도: ");
  Serial.print(humidity);
  Serial.println(" %");
}
```

📖 이 코드를 실행하면 시리얼 모니터에 센서로부터 읽은 온도와 습도 값이 표시됩니다. 

📖 이 예제는 센서를 사용하여 데이터를 읽는 방법을 보여주며, 센서 값을 다른 용도로 사용하려면 이 값을 변수에 저장하고 필요에 따라 처리하면 됩니다.

<strong>⭐작동 원리⭐</strong>

    ➡️ DHT 라이브러리를 사용하여 DHT11 센서와 통신합니다.
    ➡️ DHT 클래스의 객체를 생성하고 설정된 핀 번호와 센서 유형을 전달하여 센서를 초기화합니다.
    ➡️ 시리얼 통신을 시작하고, 속도를 115200으로 설정합니다.
    ➡️ DHT 센서를 초기화하여 데이터 읽기를 준비합니다.
    ➡️ 루프에서는 2초마다 센서 값을 읽도록 delay() 함수를 사용하여 지연을 추가합니다.
    ➡️ dht.readTemperature() 및 dht.readHumidity() 함수를 사용하여 온도와 습도 값을 읽습니다.
    ➡️ 읽은 온도와 습도 값을 시리얼 모니터를 통해 출력합니다.

<strong>⭐실행 결과⭐</strong>

<img src = "https://github.com/john020202/SMART-DEVICE_24/assets/91440432/d2a01f9f-5839-43d0-9dec-06cd421f049a" width="200">

<strong>⭐학습포인트⭐</strong>

    ➡️ 라이브러리 사용: DHT 라이브러리를 사용하여 DHT11 센서와 통신하는 방법을 배울 수 있습니다. 
    ➡️ 이 라이브러리는 센서와의 상호 작용을 단순화하고 사용자가 센서에서 데이터를 읽을 수 있도록 합니다.
    ➡️ 센서 초기화: dht.begin()을 호출하여 센서를 초기화하는 방법을 배울 수 있습니다. 이는 센서가 데이터를 읽을 수 있도록 준비 단계를 거치는 것입니다.
    ➡️ 데이터 읽기: dht.readTemperature() 및 dht.readHumidity() 함수를 사용하여 센서에서 온도와 습도 값을 읽는 방법을 배울 수 있습니다.
    ➡️ 주기적인 데이터 수집: loop() 함수에서 delay() 함수를 사용하여 주기적으로 센서 값을 읽는 방법을 배울 수 있습니다. 이것은 센서 값을 지속적으로 모니터링하거나 제어 시스템에서 사용할 때 중요합니다.
    ➡️ 시리얼 통신을 통한 데이터 출력: Serial.print() 함수를 사용하여 시리얼 모니터에 데이터를 출력하는 방법을 배울 수 있습니다. 이를 통해 센서에서 읽은 값들을 모니터링하고 디버깅하는 데 도움이 됩니다.

---------------------------------------------------------------------------------------------------------------------------------------------------------

⭐ DHT11 센서의 온도와 습도를 표시하는 웹 서버 예제를 실행해 보겠습니다.

⭐ 준비물 : ESP32, ESP32 확장 실드, DH11 센서 모듈

<img src = "https://github.com/john020202/SMART-DEVICE_24/assets/91440432/f780db58-7a62-43bd-a493-f961803ba549" width="470">

📖 이 코드는 ESP32를 사용하여 DHT11 온습도 센서로부터 데이터를 읽고, 웹 서버를 통해 해당 데이터를 표시하는 예제입니다.
``` c++
#include <WiFi.h>
#include <AsyncTCP.h>
#include <ESPAsyncWebSrv.h>
#include <Adafruit_Sensor.h>
#include <DHT.h>

// 실습 환경의 WIFI아이디와 비밀번호로 수정하세요.
const char* ssid = "네트워크_SSID";
const char* password = "네트워크_비밀번호";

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

📖 이 코드를 실행하면 ESP32가 WiFi 네트워크에 연결되고, DHT11 센서에서 온도와 습도 값을 읽어 웹 페이지에 표시합니다. 

📖 브라우저에서 ESP32의 IP 주소를 입력하면 웹 페이지가 표시되며, 실시간으로 센서 값을 업데이트할 수 있습니다.

<strong>⭐작동 원리⭐</strong>

    ➡️ 라이브러리 임포트: 필요한 라이브러리들을 임포트합니다. WiFi, AsyncTCP, ESPAsyncWebServer, Adafruit_Sensor, DHT 등의 라이브러리를 사용합니다.
    ➡️ 웹 서버 설정: AsyncWebServer 객체를 생성하고, 포트 80에서 서버를 시작합니다.
    ➡️ 인덱스 HTML 페이지: 웹 페이지의 HTML 코드를 설정합니다. 온도와 습도 값을 출력하는 부분에는 %TEMPERATURE%와 %HUMIDITY% 플레이스홀더를 사용하여 동적으로 값을 업데이트할 수 있도록 합니다.
    ➡️ DHT 온습도 읽기 함수: readDHTTemperature() 및 readDHTHumidity() 함수를 사용하여 DHT 센서에서 온도와 습도 값을 읽습니다. 센서 값이 유효하지 않은 경우 "--"을 반환합니다.
    ➡️ 웹 페이지 프로세서 함수: processor() 함수를 사용하여 HTML 페이지의 플레이스홀더를 센서 값으로 대체합니다. 웹 페이지가 요청될 때마다 이 함수가 호출되어 센서 값으로 업데이트된 페이지를 반환합니다.
    ➡️ 웹 페이지 라우팅: "/" 경로에 대한 GET 요청을 처리하는 핸들러를 등록합니다. 또한 "/temperature" 및 "/humidity" 엔드포인트에 대한 GET 요청을 처리하는 핸들러도 등록합니다.
    ➡️ 루프 함수: 루프 함수에서는 아무 작업도 수행하지 않습니다. 모든 동작은 이벤트에 의해 처리됩니다.

<strong>⭐실행 결과⭐</strong>

<img src = "https://github.com/john020202/SMART-DEVICE_24/assets/91440432/ef7fda32-b45d-4fec-923e-2655d519dd90" width="600">

<strong>⭐학습포인트⭐</strong>

    ➡️ HTTP GET 요청 처리: 클라이언트의 HTTP GET 요청을 처리하는 방법을 배울 수 있습니다. 웹 페이지를 요청할 때마다 특정 엔드포인트에 대한 처리 함수가 호출되어 응답을 생성합니다.
    ➡️ 웹 서버 설정: ESPAsyncWebServer를 사용하여 ESP32에 웹 서버를 설정하는 방법을 배울 수 있습니다. AsyncWebServer 객체를 생성하고, 라우팅을 설정하여 클라이언트 요청에 응답할 수 있습니다.
    ➡️ 동적 웹 페이지 생성: 웹 페이지의 플레이스홀더를 사용하여 동적으로 데이터를 업데이트하는 방법을 배울 수 있습니다. JavaScript를 사용하여 일정한 간격으로 서버에 데이터를 요청하고, 응답을 받아와 페이지를 업데이트합니다.
    ➡️ 시리얼 통신을 통한 디버깅: 시리얼 모니터를 사용하여 디버깅 메시지를 출력하는 방법을 배울 수 있습니다. Serial.println() 함수를 사용하여 센서 값이나 연결 상태를 확인하고 디버깅할 수 있습니다.
    ➡️ 웹 기반 모니터링 시스템: 온습도 센서 값을 웹 페이지를 통해 실시간으로 모니터링하는 방법을 배울 수 있습니다. 이를 통해 IoT 기기를 제어하거나 모니터링하는 데 활용할 수 있습니다.
    ➡️ 웹 프로세서 함수: 플레이스홀더를 사용하여 웹 페이지를 동적으로 생성하는 방법을 배울 수 있습니다. 웹 페이지가 요청될 때마다 특정 함수를 호출하여 센서 값을 페이지에 삽입합니다.

<br><br><br>

## 6. 결론

이번 6주차에는 네트워크와 관련된 다양한 주제를 다뤄보았습니다. 먼저, 동기(Synchronous)와 비동기(Asynchronous) 방식에 대해 공부했습니다. 동기 방식은 작업이 순차적으로 실행되어야 하고, 각 작업이 완료될 때까지 다음 작업을 실행하지 않는 반면, 비동기 방식은 작업이 병렬적으로 실행되거나 이벤트에 의해 트리거되어 순차적으로 실행되지 않습니다.

IPv4와 IPv6에 대해서도 알아보았습니다. IPv4는 주소 고갈 문제가 있어서 IPv6로 전환되고 있는데, IPv6는 더 많은 주소를 제공하여 더 많은 장치를 지원할 수 있습니다.

또한, 포트 포워딩(Port Forwarding)과 터널링(Tunneling)에 대해서도 살펴보았습니다. 포트 포워딩은 외부에서 내부 네트워크로 연결 요청을 전달하는 기술로, 터널링은 두 개의 다른 네트워크를 연결하여 가상 네트워크를 만드는 기술입니다.

그리고 DNS와 DDNS에 대해서도 알아보았습니다. DNS는 도메인 이름과 IP 주소를 매핑하는 시스템이고, DDNS는 동적 IP 주소를 사용하는 네트워크 환경에서 도메인 이름과 IP 주소를 연결하는 기술입니다.

마지막으로, 오늘의 실습을 통해 네트워크에 대한 기본적인 개념과 기술을 이해할 수 있었습니다.





