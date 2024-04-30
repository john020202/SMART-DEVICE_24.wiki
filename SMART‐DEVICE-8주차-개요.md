OVERVIEW
========
<br>

* **WEB Server 실습**
* **결론**
-------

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

## 6. 결론

이번 7주차에는 네트워크와 관련된 다양한 주제를 다뤄보았습니다. 먼저, 동기(Synchronous)와 비동기(Asynchronous) 방식에 대해 공부했습니다. 동기 방식은 작업이 순차적으로 실행되어야 하고, 각 작업이 완료될 때까지 다음 작업을 실행하지 않는 반면, 비동기 방식은 작업이 병렬적으로 실행되거나 이벤트에 의해 트리거되어 순차적으로 실행되지 않습니다.

IPv4와 IPv6에 대해서도 알아보았습니다. IPv4는 주소 고갈 문제가 있어서 IPv6로 전환되고 있는데, IPv6는 더 많은 주소를 제공하여 더 많은 장치를 지원할 수 있습니다.

또한, 포트 포워딩(Port Forwarding)과 터널링(Tunneling)에 대해서도 살펴보았습니다. 포트 포워딩은 외부에서 내부 네트워크로 연결 요청을 전달하는 기술로, 터널링은 두 개의 다른 네트워크를 연결하여 가상 네트워크를 만드는 기술입니다.

그리고 DNS와 DDNS에 대해서도 알아보았습니다. DNS는 도메인 이름과 IP 주소를 매핑하는 시스템이고, DDNS는 동적 IP 주소를 사용하는 네트워크 환경에서 도메인 이름과 IP 주소를 연결하는 기술입니다.

마지막으로, 오늘의 실습을 통해 네트워크에 대한 기본적인 개념과 기술을 이해할 수 있었습니다.





