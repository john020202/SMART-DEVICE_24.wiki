OVERVIEW
========
<br>

* **유동 IP**
* **OSI 7계층**
* **DDNS**
* **집에서 웹 서버 운영하기**
* **외부 접속 웹 서버 실습**
* **결론**
-------

## 1. 유동 IP

📖 유동 IP는 인터넷 서비스 제공업체(Internet Service Provider, ISP)가 동적으로 할당하는 IP 주소를 의미합니다. 

<br>

<strong>⭐유동 IP의 특징⭐</strong>

     ➡️ 동적 할당: ISP가 사용자의 장치에 동적으로 할당하는 IP 주소입니다.
     ➡️ 한정된 주기: IP 주소는 일정 기간 동안 유지되며, 이 기간은 ISP에 따라 다를 수 있습니다.
     ➡️ 비용 절감: 고정 IP 주소에 비해 더 저렴하게 제공됩니다.

<strong>⭐유동 IP의 장점⭐</strong>

     ➡️ 비용 절감: ISP가 IP 주소를 효율적으로 관리하고 리소스를 절약할 수 있습니다.
     ➡️ 효율성: ISP는 유동 IP를 통해 더 많은 사용자에게 서비스를 제공할 수 있습니다.

<strong>⭐유동 IP의 단점⭐</strong>

     ➡️ 사용자의 불편: IP 주소가 변경될 때마다 설정을 업데이트해야 할 수 있습니다.
     ➡️ 보안과 관리의 어려움: IP 주소 변경에 따른 보안 및 관리 측면에서 추가적인 주의가 필요합니다.

<strong>⭐유동 IP의 관리⭐</strong>

     ➡️ IP 주소 변경에 대비하여 시스템을 업데이트하고 모니터링하는 프로세스를 수립합니다.
     ➡️ 보안 측면에서 IP 주소 변경으로 인한 잠재적인 위험을 고려하여 보안 정책을 강화합니다.


<strong>⭐결론⭐</strong>

     ➡️ 유동 IP는 ISP가 효율적으로 IP 주소를 관리하고 비용을 절감할 수 있는 방법입니다. 
     ➡️ 하지만 사용자는 IP 주소 변경에 따른 불편함과 보안 및 관리의 어려움을 경험할 수 있습니다. 
     ➡️ 따라서 유동 IP를 사용하는 조직은 이러한 측면을 고려하여 적절한 관리 및 보안 조치를 취해야 합니다.

<br><br><br>

## 2. OSI 7계층

<img src = "https://github.com/john020202/SMART-DEVICE_24/assets/91440432/5da5b770-d8b1-4f52-8a64-162a6b8d9ba2" width="250">

📖 OSI(Open Systems Interconnection) 모델은 네트워크 통신을 7개의 계층으로 나눈 모델입니다. 

📖 각 계층은 특정한 기능을 수행하며, 통신 프로세스를 단계별로 나누어 관리합니다. 

<strong>⭐물리 계층 (Physical Layer)⭐</strong>

     ➡️ 기능: 데이터를 전송하기 위한 물리적인 연결을 담당합니다. 비트의 전송과 신호의 변환 등의 작업을 수행합니다.
     ➡️ 장비: 케이블, 허브 등이 해당 계층에 속합니다.
     ➡️ 프로토콜: Ethernet, USB, HDMI 등이 물리 계층에서 사용됩니다.

<strong>⭐데이터 링크 계층 (Data Link Layer)⭐</strong>

     ➡️ 기능: 물리 계층으로부터 받은 데이터를 프레임(Frame) 단위로 분할하고 관리합니다. 또한 오류 감지와 수정을 수행합니다.
     ➡️ 장비: 스위치, 이더넷 카드 등이 해당 계층에 속합니다.
     ➡️ 프로토콜: Ethernet, MAC 주소 등이 데이터 링크 계층에서 사용됩니다.

<strong>⭐네트워크 계층 (Network Layer)⭐</strong>

     ➡️ 기능: 패킷(Packet)을 목적지로 전달하기 위한 경로를 설정하고 관리합니다. 라우팅, IP 주소 할당 등의 작업을 수행합니다.
     ➡️ 장비: 라우터가 해당 계층에 속합니다.
     ➡️ 프로토콜: IP, ICMP, ARP 등이 네트워크 계층에서 사용됩니다.

<strong>⭐전송 계층 (Transport Layer)⭐</strong>

     ➡️ 기능: 송신자와 수신자 간의 신뢰성 있는 데이터 전송을 담당합니다. 데이터의 분할 및 재조립, 오류 복구 등을 수행합니다.
     ➡️ 프로토콜: TCP, UDP 등이 전송 계층에서 사용됩니다.
    

<strong>⭐세션 계층 (Session Layer)⭐</strong>

     ➡️ 기능: 데이터 교환을 관리하고 동기화를 유지합니다. 세션 설정, 유지, 종료 등의 작업을 수행합니다.
     ➡️ 프로토콜: RPC, NetBIOS 등이 세션 계층에서 사용됩니다.

<strong>⭐표현 계층 (Presentation Layer)⭐</strong>

     ➡️ 기능: 데이터의 형식을 변환하고 암호화, 압축 등의 작업을 수행합니다. 데이터의 표현 방식에 대한 형식을 정의합니다.
     ➡️ 프로토콜: JPEG, MPEG 등이 표현 계층에서 사용됩니다.

<strong>⭐응용 계층 (Application Layer)⭐</strong>

     ➡️ 기능: 최종 사용자에게 서비스를 제공합니다. 사용자 인터페이스, 파일 전송, 이메일 등의 서비스를 제공합니다.
     ➡️ 프로토콜: HTTP, FTP, SMTP 등이 응용 계층에서 사용됩니다.

<strong>⭐결론⭐</strong>

     ➡️ OSI 7계층은 네트워크 통신을 단계별로 나누어 관리함으로써 효율적인 통신을 가능하게 합니다. 
     ➡️ 각 계층은 특정한 기능을 수행하며, 이를 통해 다양한 네트워크 서비스를 제공할 수 있습니다.

<br><br><br>


## 3. DDNS

📖 동적 도메인 네임 시스템(DDNS)은 동적으로 변하는 IP 주소를 호스트 네임에 매핑하여 원격 액세스를 가능하게 하는 시스템입니다. 

<strong>⭐DDNS의 개념⭐</strong>

     ➡️ 기능: DDNS는 사용자의 인터넷 서비스 제공자(ISP)가 동적으로 할당하는 IP 주소를 호스트 네임에 매핑하여 원격 액세스를 가능하게 합니다.
     ➡️ 목적: 정적인 IP 주소를 사용하지 않는 경우에도 원격으로 네트워크 장치에 접속할 수 있도록 합니다.
     ➡️ 장점: IP 주소가 변경되어도 호스트 네임은 동일하게 유지되므로 원격 액세스 설정을 쉽게 관리할 수 있습니다.

<strong>⭐DDNS의 동작 원리⭐</strong>

     ➡️ 클라이언트 소프트웨어: 사용자의 라우터나 네트워크 장치에 DDNS 클라이언트 소프트웨어를 설치합니다.
     ➡️ 주기적인 업데이트: 클라이언트 소프트웨어는 정해진 주기로 현재 IP 주소를 DDNS 서버로 보내어 호스트 네임을 업데이트합니다.
     ➡️ DNS서버 업데이트: DDNS 서버는 받은 IP 주소를 해당 호스트 네임에 매핑하여 DNS 레코드를 업데이트합니다.

<strong>⭐DDNS의 활용⭐</strong>

     ➡️ 원격 액세스: 원격으로 네트워크 장치에 접속하여 파일 공유, 원격 데스크톱 등의 작업을 수행할 수 있습니다.
     ➡️ 홈 서버 운영: 집에서 웹 서버, FTP 서버 등을 운영할 때 유용하게 사용될 수 있습니다.
     ➡️ IoT 장치: 인터넷 물건(IoT) 장치에 원격으로 액세스하여 제어할 수 있습니다.

<strong>⭐보안 고려사항⭐</strong>

     ➡️ 인증: DDNS 서버와 클라이언트 간의 인증이 필요합니다.
     ➡️ 보안 프로토콜: 데이터 전송 중에 암호화된 프로토콜을 사용하여 보안을 유지해야 합니다.
     ➡️ 액세스 제어: 필요한 경우 액세스를 제한하고 보안 정책을 수립해야 합니다.

<strong>⭐결론⭐</strong>

     ➡️ DDNS는 동적인 IP 주소를 가진 네트워크 장치에 원격 액세스를 가능하게 하고, 호스트 네임을 통해 쉽게 관리할 수 있는 유용한 기술입니다. 
     ➡️ 그러나 보안을 유지하기 위해서는 적절한 보안 조치를 취해야 합니다.


<br><br><br>

## 4. 집에서 웹 서버 운영하기

<strong>1. 서버 소프트웨어 선택</strong>

     ➡️ 집에서 웹 서버를 운영하려면 먼저 어떤 서버 소프트웨어를 사용할지 결정해야 합니다.  
     ➡️ 대표적으로 Apache, Nginx, 또는 웹 호스팅 패키지 등을 선택할 수 있습니다.
     ➡️ 이 중에서 Apache나 Nginx를 주로 선택하는데, 이들은 무료이며 유연하게 설정할 수 있는 특징을 가지고 있습니다.

<strong>2. 서버 운영체제 선택</strong>

     ➡️ 서버 소프트웨어를 선택했다면, 이를 실행할 운영체제를 결정해야 합니다. 
     ➡️ 주로 Linux 계열의 운영체제를 사용하는 것이 일반적입니다. Ubuntu, CentOS, Debian 등이 널리 사용되는데, 이들은 무료이며 웹 서버를 운영하기에 적합한 기능을 제공합니다.


<strong>3. 설치 및 설정</strong>

     ➡️ 선택한 서버 소프트웨어와 운영체제를 설치한 후, 해당 서버 소프트웨어를 웹 서버로 구성해야 합니다. 
     ➡️ 이는 주로 설정 파일을 수정하여 진행됩니다. 예를 들어, Apache의 경우 httpd.conf 파일을 편집하여 가상 호스트 설정과 포트 설정 등을 지정할 수 있습니다.


<strong>4. 도메인 구매 및 DNS 설정</strong>

     ➡️ 집에서 운영하는 웹 서버에 접속하기 위해서는 도메인 이름이 필요합니다. 
     ➡️ 도메인을 구매한 후에는 해당 도메인을 집의 공인 IP 주소와 연결해야 합니다. 이를 위해 DNS 설정을 수행해야 합니다.

<strong>5. 보안 및 백업</strong>

     ➡️ 웹 서버를 운영할 때 보안이 매우 중요합니다.
     ➡️ 방화벽을 설정하고, 정기적인 보안 패치를 적용하며, SSL 인증서를 설치하여 데이터를 암호화하는 등의 보안 조치를 취해야 합니다. 
     ➡️ 또한 정기적인 백업을 수행하여 데이터 손실을 방지해야 합니다.


<strong>6. 서버 모니터링 및 유지보수</strong>

     ➡️ 서버를 운영하는 동안 서버의 성능을 모니터링하고 문제가 발생할 경우 조치해야 합니다.  
     ➡️ CPU 및 메모리 사용량, 네트워크 트래픽 등을 모니터링하여 서버의 안정성을 유지해야 합니다.
     ➡️ 또한 필요에 따라 서버 소프트웨어나 운영체제의 업그레이드를 진행해야 합니다.

<br><br><br>

## 5. 외부 접속 웹 서버 실습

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

## 6. 결론






