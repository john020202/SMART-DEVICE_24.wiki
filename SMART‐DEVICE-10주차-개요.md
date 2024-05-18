OVERVIEW
========
* **Firebase 프로젝트 만들기**
* **Realtime Database 설정**
* **Firebase 인증 등록**
* **실습**
* **결론**
-------
## 2. Firebase 프로젝트 만들기

<img src = "https://github.com/john020202/SMART-DEVICE_24/assets/91440432/1a47890d-8715-4ce0-9a84-29c644af0e9c" width="500">

1. Firebase 콘솔 https://console.firebase.google.com 에 구글 아이디로 로그인합니다.
<br><br>

<img src = "https://github.com/john020202/SMART-DEVICE_24/assets/91440432/de288a34-bd77-4bc2-9db1-845868e99987" width="500">

2. 로그인 첫 화면에서 "프로젝트 만들기"를 선택합니다.
<br><br>

<img src = "https://github.com/john020202/SMART-DEVICE_24/assets/91440432/08aa6cc1-31fa-4bf1-a6dd-2538094b9861" width="500">

3. 프로젝트 이름을 입력한 후, 그안내에 따라 계속 진행합니다.
<br><br><br>

## 3. Realtime Database 설정

<img src = "https://github.com/john020202/SMART-DEVICE_24/assets/91440432/fc812d74-e695-4849-9369-9e6f2420c25c" width="700">

1. "빌드 >Realtime Database" 섹션으로 이동 후, "데이터베이스 만들기"를 클릭합니다.
<br><br>

<img src = "https://github.com/john020202/SMART-DEVICE_24/assets/91440432/a48003ff-6ed1-4a02-8d96-b37fd20593d7" width="650">

2. 데이터베이스 서버의 위치를 설정하고 테스트 모드로 사용 설정 해줍니다.
<br><br>

<img src = "https://github.com/john020202/SMART-DEVICE_24/assets/91440432/1cb0fb00-16aa-4d00-ada5-3a2515ae6356" width="650">

3. 데이터베이스의 URL을 확인하고 복사해 둡니다. 그리고 Database의 읽기, 쓰기 규칙을 설정해 줍니다.
<br><br><br>

## 4. Firebase 인증 등록

<img src = "https://github.com/john020202/SMART-DEVICE_24/assets/91440432/0fb853dc-0853-41a6-8360-357fb9d2a04b" width="700">

1. Firebase 콘솔의 “빌드 → Authentication” 섹션으로 이동하여 시작하기를 클릭합니다.
<br><br>

<img src = "https://github.com/john020202/SMART-DEVICE_24/assets/91440432/be924525-6bb7-4bf3-afd0-31e4961ebb15" width="700">

2. 익명(Anonymous) 방식을 선택하고 사용 설정 On하여 줍니다.
<br><br>

<img src = "https://github.com/john020202/SMART-DEVICE_24/assets/91440432/5047ffea-ac06-4ec0-a6e0-de071288e6c1" width="700">

⭐“프로젝트 설정”으로 이동합니다. 일단 탭에서 웹 API키를 확인하고 복사해 둡니다.⭐





<br><br><br>

## 5. 실습

<img src = "https://github.com/john020202/SMART-DEVICE_24/assets/91440432/87966df4-b4d7-499e-8db9-e685fb063032" width="400">

📖 실습에 앞서 “Firebase ESP32 Client by Mobizt”를 검색하고 설치합니다.

⭐ 이 코드는 ESP32 보드에 Firebase Realtime Database (RTDB)를 사용하여 LED 상태를 제어하는 예시입니다. 

⭐ 코드는 Wi-Fi 네트워크에 연결하고 Firebase에 인증하여 RTDB에 접근합니다. 그리고 RTDB에서 LED 상태를 읽어와 내장 LED 핀을 제어합니다.

⭐ #define FIREBASE_HOST ""코드에는 복사해둔 데이터베이스의 URL를,  

⭐ #define FIREBASE_AUTH "" 코드에는 복사해둔 웹 API키를, 아래 아두이노 코드에 작성합니다.

``` c++
#include <WiFi.h>
#include <FirebaseESP32.h>

// Provide the token generation process info.
#include "addons/TokenHelper.h"
// Provide the RTDB payload printing info and other helper functions.
#include "addons/RTDBHelper.h"

// Firebase 설정
#define FIREBASE_HOST "https://esp32-led-7b9a9-default-rtdb.firebaseio.com/"
#define FIREBASE_AUTH "AIzaSyB_otVJETnFx0TU80oWxUtdkR6OQyZEAys"
#define WIFI_SSID "Wifi5.0"
#define WIFI_PASSWORD "102810281028"

// 내장 LED 핀 설정
#define LED_PIN 2

// Firebase 객체 생성
FirebaseData firebaseData;

FirebaseAuth auth;
FirebaseConfig config;
bool signupOK = false;
unsigned long sendDataPrevMillis = 0;

void setup_wifi() {
  delay(10);
  // Wi-Fi 네트워크에 연결 시작
  Serial.println();
  Serial.print("연결 중인 Wi-Fi: ");
  Serial.println(WIFI_SSID);

  WiFi.begin(WIFI_SSID, WIFI_PASSWORD);

  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }

  Serial.println("");
  Serial.println("Wi-Fi 연결됨");
  Serial.println("IP 주소: ");
  Serial.println(WiFi.localIP());
}

void setup() {
  // 시리얼 통신 초기화
  Serial.begin(115200);

  // WiFi 연결
  setup_wifi();

  // API 키를 할당합니다.(필수)
  config.api_key = FIREBASE_AUTH;

  // RTDB URL을 할당합니다.(필수)
  config.database_url = FIREBASE_HOST;

  /* Sign up */
  if (Firebase.signUp(&config, &auth, "", "")){
    Serial.println("ok");
    signupOK = true;
  }
  else{
    Serial.printf("Sign up error: %s\n", config.signer.signupError.message.c_str());
  }

  // 긴 실행 시간이 필요한 토큰 생성 작업을 위한 콜백 함수를 할당합니다.
  config.token_status_callback = tokenStatusCallback; 

  Firebase.begin(&config, &auth);
  Firebase.reconnectWiFi(true);

  // 내장 LED 핀 설정
  pinMode(LED_PIN, OUTPUT);

  // "/ledState" 경로를 0으로 초기화
  if (Firebase.ready() && signupOK)
  {
    if (Firebase.RTDB.setInt(&firebaseData, "/ledState", 0)){
      Serial.println("PASSED");
      Serial.println("PATH: " + firebaseData.dataPath());
      Serial.println("TYPE: " + firebaseData.dataType());
    }
    else {
      Serial.println("FAILED");
      Serial.println("REASON: " + firebaseData.errorReason());
    }
  }
}

void loop() {
  // Firebase.ready() 함수는 인증 작업을 처리하기 위해 반복적으로 호출되어야 합니다.
  if (Firebase.ready() && signupOK && \
  (millis() - sendDataPrevMillis > 2000 || sendDataPrevMillis == 0))
  {
    sendDataPrevMillis = millis();

    // Firebase에서 LED 상태 가져오기
    int ledState = 0;
    if (Firebase.RTDB.getInt(&firebaseData, "/ledState")) {
      if (firebaseData.dataType() == "int") {
        ledState = firebaseData.intData();
        Serial.println(ledState);
        if (ledState == 1) {
          digitalWrite(LED_PIN, HIGH);
        } else {
          digitalWrite(LED_PIN, LOW);
        }
      }
    }
    else {
      Serial.println(firebaseData.errorReason());
    }
  }
}
```
<br><br>

⭐실행 결과⭐

<img src = "https://github.com/john020202/SMART-DEVICE_24/assets/91440432/5c2f4f6b-07a1-4a09-b79b-aa4bb2323c16" width="700">

📖 Firebase의 ledState값에 따라 ESP32의 내장 LED가 켜지거나 꺼짐을 확인할 수 있습니다.

<strong>⭐작동원리와 간단한 코드설명⭐</strong>

     ➡️ 이 코드는 Wi-Fi 및 Firebase 관련 라이브러리를 포함합니다.

     ➡️ Firebase 호스트 URL, API 키, Wi-Fi SSID, Wi-Fi 비밀번호를 정의합니다. 내장 LED 핀은 2번 핀으로 설정됩니다.

     ➡️ 그리고 Firebase에 인증하고 RTDB URL을 할당합니다. 회원 가입을 시도하고 성공하면 signupOK 변수를 true로 설정합니다.

     ➡️ 토큰 생성 작업을 위한 콜백 함수를 할당하고 Firebase를 초기화합니다.

     ➡️ Wi-Fi 재연결을 활성화하고 내장 LED 핀을 출력으로 설정합니다. 그리고 "/ledState" 경로에 0 값을 초기화합니다.

     ➡️ 마지막으로 루프에서 Firebase가 준비된 경우 LED 상태를 읽어와 내장 LED 핀을 제어합니다. 

     ➡️ LED 상태에 따라 내장 LED 핀을 HIGH 또는 LOW로 설정합니다.

<strong>⭐학습포인트⭐</strong>

     ➡️ Firebase 호스트 URL, API 키, Wi-Fi SSID, Wi-Fi 비밀번호를 정의하는 방법.

     ➡️ Firebase에 인증하고 RTDB URL을 할당하는 방법.

     ➡️ 토큰 생성 작업을 위한 콜백 함수를 할당하는 방법.

     ➡️ "/ledState" 경로에 0 값을 초기화하는 방법.
 
     ➡️ RTDB에서 LED 상태를 읽어와 내장 LED 핀을 제어하는 방법.

     ➡️ Firebase가 준비된 경우 LED 상태를 읽어와 내장 LED 핀을 제어하는 방법.

     ➡️ 최종적으로 Firebase Realtime Database (RTDB)를 사용하여 LED 상태를 제어하는 방법.

---------------------------------------------------------------------------------------------------------------------------------------------------------

No.2 빛 감지 센서값 읽기

⭐ 빛 감지 센서 값을 일정 시간 간격으로 읽어 오는 프로젝트를 해봅시다.

⭐ 준비물 : ESP32, ESP32 확장 실드, 빛 감지 센서

<img src = "https://github.com/john020202/SMART-DEVICE_24/assets/91440432/4578991e-e4b8-4099-812e-2d2fa7e4c850" width="300">

``` c++
int sensorPin = 34;
int value = 0;

void setup() {
  Serial.begin(115200);
}

void loop() {
  value = analogRead(sensorPin);

  Serial.println(value);

  delay(500);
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

---------------------------------------------------------------------------------------------------------------------------------------------------------

No.3 빛 센서값 데이터 로깅

⭐ ESP32의 타임스탬프를 사용하여 Firebase 실시간 데이터베이스에 데이터 로깅하는 법을 알아보겠습니다.

⭐ 준비물 : ESP32, ESP32 확장 실드, 빛 감지 센서

``` c++
#include <WiFi.h>
#include <FirebaseESP32.h>

// 토큰 생성 프로세스 정보 제공
#include "addons/TokenHelper.h"
// RTDB 페이로드 출력 정보 및 기타 도움 함수 제공
#include "addons/RTDBHelper.h"

// Firebase 설정
#define FIREBASE_HOST "https://esp32-light-sensor-1d4ac-default-rtdb.firebaseio.com/"
#define FIREBASE_AUTH "AIzaSyBdCib1Kf28yUcY481joIVVpnY1kdxUSf4"
#define WIFI_SSID "Wifi5.0"
#define WIFI_PASSWORD "102810281028"


// Firebase 객체 정의
FirebaseData fbdo;
FirebaseAuth auth;
FirebaseConfig config;
bool signupOK = false;

// 데이터베이스 주 경로
String databasePath = "/room1";
String sensorPath = "/lightsensor";
String timePath = "/timestamp";

/// 부모 노드 (현재 시간 정보로 매 루프마다 업데이트)
String parentPath;

int timestamp;
FirebaseJson json;

const char* ntpServer = "pool.ntp.org";

// 빛 센서 핀
int sensorPin = 34;

// 타이머 변수 (새로운 측정 값을 20초마다 전송)
unsigned long sendDataPrevMillis = 0;
unsigned long timerDelay = 60000;  //1 minutes

// WiFi 초기화
void setup_wifi() {
  delay(10);
  // Wi-Fi 네트워크에 연결 시작
  Serial.println();
  Serial.print("연결 중인 Wi-Fi: ");
  Serial.println(WIFI_SSID);

  WiFi.begin(WIFI_SSID, WIFI_PASSWORD);

  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }

  Serial.println("");
  Serial.println("Wi-Fi 연결됨");
  Serial.println("IP 주소: ");
  Serial.println(WiFi.localIP());
}
// 현재 epoch 시간을 가져오는 함수
unsigned long getTime() {
  time_t now;
  struct tm timeinfo;
  if (!getLocalTime(&timeinfo)) {
    //Serial.println("Failed to obtain time");
    return (0);
  }
  time(&now);
  return now;
}

void setup() {
  Serial.begin(115200);

  // WiFi 연결
  setup_wifi();
  configTime(0, 0, ntpServer);

  // API 키 할당 (필수)
  config.api_key = FIREBASE_AUTH;

  // RTDB URL 할당 (필수)
  config.database_url = FIREBASE_HOST;

  Firebase.reconnectWiFi(true);
  fbdo.setResponseSize(4096);

  /* 회원 가입 */
  if (Firebase.signUp(&config, &auth, "", "")) {
    Serial.println("ok");
    signupOK = true;
  } else {
    Serial.printf("%s\n", config.signer.signupError.message.c_str());
  }

  // 장기 실행 토큰 생성 작업에 대한 콜백 함수 할당
  config.token_status_callback = tokenStatusCallback;

  // 토큰 생성 최대 재시도 횟수 할당
  config.max_token_generation_retry = 5;

  // Firebase 인증 및 설정과 함께 라이브러리 초기화
  Firebase.begin(&config, &auth);
}

void loop() {

  // Send new readings to database
  if (Firebase.ready() && signupOK
      && (millis() - sendDataPrevMillis > timerDelay
          || sendDataPrevMillis == 0)) {
    sendDataPrevMillis = millis();

    // 현재 타임스탬프 가져오기
    timestamp = getTime();
    Serial.print("time: ");
    Serial.println(timestamp);

    parentPath = databasePath + "/" + String(timestamp);

    json.set(sensorPath.c_str(), String(analogRead(sensorPin)));
    json.set(timePath, String(timestamp));
    Serial.println("Set json... ");
    if (Firebase.setJSON(fbdo, parentPath.c_str(), json))
      Serial.println("ok");
    else
      Serial.println(fbdo.errorReason());
  }
}

```
<br><br>

⭐실행 결과⭐

<img src = "https://github.com/john020202/SMART-DEVICE_24/assets/91440432/4384ea1e-c879-441f-a7b1-85aacb617562" width="500">

📖 이 코드는 Firebase Realtime Database와 Arduino ESP32 보드를 사용하여 실시간으로 센서 데이터를 전송하는 시스템을 구현합니다.


<strong>⭐작동원리와 간단한 코드설명⭐</strong>

     ➡️ 먼저 WiFi와 Firebase 설정을 합니다. WiFi SSID와 비밀번호, Firebase 호스트와 인증 정보를 정의합니다.

     ➡️ getTime() 함수에서는 현재의 epoch 시간을 가져옵니다. 이 함수는 NTP 서버를 사용하여 현재 시간을 가져옵니다.

     ➡️ Firebase API 키와 RTDB URL을 할당하고, 회원 가입을 시도합니다.

     ➡️ Firebase가 준비되고, 회원 가입이 성공하면, 1분마다 센서 데이터를 전송합니다.

     ➡️ 센서 데이터를 읽어와 JSON 형식으로 변환하고, Firebase Realtime Database에 전송합니다.

<strong>⭐학습포인트⭐</strong>

     ➡️ Arduino ESP32 보드의 클록을 NTP (Network Time Protocol) 서버와 동기화하는 방법.

     ➡️ configTime() 함수를 사용하여 NTP 서버 설정 및 클록 동기화를 이해.
                         
     ➡️ getTime() 함수를 구현하여 NTP 동기화를 사용하여 현재 에포크 시간을 가져오는 방법.

     ➡️ FirebaseJson 클래스를 사용하여 센서 데이터를 JSON 형식으로 변환하는 방법을 이해.

     ➡️ loop() 함수를 구현하여 일정한 간격으로 센서 데이터를 Firebase Realtime Database에 전송했습니다.

     ➡️ databasePath 변수를 사용하여 Realtime Database의 부모 노드를 생성하는 방법을 이해.

     ➡️ parentPath 및 json 변수를 사용하여 Realtime Database에 데이터를 저장하는 방법을 구현.

     ➡️ fbdo.errorReason() 함수를 사용하여 에러를 처리하는 방법을 배웠습니다.

     ➡️ Firebase.ready() 및 signupOK 변수를 사용하여 Firebase 작업 중 에러를 확인하는 방법을 이해했습니다.

---------------------------------------------------------------------------------------------------------------------------------------------------------

## Firebase의 데이터 활용

📖 EPS32에 시간대별로 저장된 빛 센서의 변화량을 실시간으로 표시해 주는 앱을 만들어 보겠습니다.

<br><br>

1. “ESP32-LIGHT-SENSOR” 프로젝트를 클릭합니다.

2. 웹 앱 아이콘을 선택하여 앱 설정으로 진입합니다.

<img src = "https://github.com/john020202/SMART-DEVICE_24/assets/91440432/751f048c-5a82-4a3c-b04e-7101c0c3241b" width="700">

<br><br>

3. 앱 이름을 정해 주고 “Register” 버튼을 클릭해 줍니다.

4. “Use a <script>tag”를 선택해 줍니다. 아래에 나타나는 script는 copy해 둡니다. 나중에 html 파일 작성 시에 사용합니다.

<img src = "https://github.com/john020202/SMART-DEVICE_24/assets/91440432/2505d9d1-c4dd-4ab5-b028-85b8e7131742" width="700">

⭐복사해둔 코드를 아래에 index.html 파일 내 코드에 올바르게 수정해줍니다.⭐

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8" />
    <meta http-equiv="Cache-Control" content="no-cache, no-store, must-revalidate" />
    <meta http-equiv="Pragma" content="no-cache" />
    <meta http-equiv="Expires" content="0" />
    <title>ESP 데이터 기록 Firebase 앱</title>
    <style>
        #chart_div {
            width: 1200px;
            height: 500px;
        }

        #gauge_div {
            height: 300px;
        }

        div {
            display: table;
            margin-right: auto;
            margin-left: auto;
        }
    </style>
    <!-- Firebase SDK 포함 -->
    <script src="https://www.gstatic.com/firebasejs/8.10.1/firebase-app.js"></script>

    <!-- 필요한 Firebase 기능만 포함 -->
    <script src="https://www.gstatic.com/firebasejs/8.10.1/firebase-auth.js"></script>
    <script src="https://www.gstatic.com/firebasejs/8.10.1/firebase-database.js"></script>

    <script type="module">
      import { initializeApp } from "https://www.gstatic.com/firebasejs/10.12.0/firebase-app.js";
    // 웹 앱의 Firebase 구성
    const firebaseConfig = {
        apiKey: "AIzaSyBdCib1Kf28yUcY481joIVVpnY1kdxUSf4",
        authDomain: "esp32-light-sensor-1d4ac.firebaseapp.com",
        databaseURL: "https://esp32-light-sensor-1d4ac-default-rtdb.firebaseio.com",
        projectId: "esp32-light-sensor-1d4ac",
        storageBucket: "esp32-light-sensor-1d4ac.appspot.com",
        messagingSenderId: "379814279957",
        appId: "1:379814279957:web:5fda92ec607e9e063f871c"
    };

    // Firebase 초기화
    firebase.initializeApp(firebaseConfig);

    // 인증과 데이터베이스 참조 생성
    // const auth = firebase.auth();
    // const db = firebase.database();
    const app = initializeApp(firebaseConfig);
    </script>
</head>
<body>
    <!-- 차트를 위한 컨테이너 -->
    <div>
        <div id="chart_div"></div>
    </div>
    <div>
        <div id="gauge_div"></div>
    </div>
    <script type="text/javascript"
            src="https://www.gstatic.com/charts/loader.js"></script>
    <script>
        // 현재 차트 패키지 로드
        google.charts.load('current', {
        packages: ['corechart', 'line', 'gauge'],
        });
		    // API가 로드되었을 때 콜백 함수 설정
    google.charts.setOnLoadCallback(drawChart);

    function drawChart() {
    // 기본 값으로 데이터 객체 생성
    let data = google.visualization.arrayToDataTable([
    ['Time', 'Light Sensor'],
    ["00:00", 0],
    ]);

    let gauge_data = google.visualization.arrayToDataTable([
    ['Light Sensor'],
    [0],
    ]);

    // 제목, 색상 등이 포함된 옵션 객체 생성
    let options = {
    max: 2048, //4096,
    hAxis: {
    //textPosition: 'none',
    },
    vAxis: {

    },
    };

    // 차트 그리기
    let chart = new google.visualization.LineChart(
    document.getElementById('chart_div')
    );
    chart.draw(data, options);

    let gauge_chart = new google.visualization.Gauge(
        document.getElementById('gauge_div')
    );
    gauge_chart.draw(gauge_data, options);

    // 데이터베이스 경로
    var dbPath = 'room1';

    // 데이터베이스 참조
    var dbRef = firebase.database().ref(dbPath);

    // 표시할 최대 데이터 행 수
    let maxDatas = 50;

    // 최신 측정값 가져와서 차트에 표시 (표시되는 측정값 수는 chartRange 값에 해당)
    dbRef.orderByKey().limitToLast(maxDatas).on('child_added', snapshot =>{
    var jsonData = snapshot.toJSON(); // 예: {lightsensor: 2502, timestamp:1641317355}

    // 값 저장
    var lightsensor = Number(jsonData.lightsensor);
    var timestamp = epochToDateTime(jsonData.timestamp);

    // 차트에 값 표시
    if (data.getNumberOfRows() > maxDatas) {
    data.removeRows(0, data.getNumberOfRows() - maxDatas);
    }
    data.addRow([timestamp, lightsensor]);
    chart.draw(data, options);

    gauge_data.setValue(0, 0, lightsensor);
    gauge_chart.draw(gauge_data, options);
    });
    }
    // 에포크 Time을 JavaScript Date 객체로 변환
    function epochToJsDate(epochTime){
    return new Date(epochTime*1000);
    }

    // Time을 사람이 읽을 수 있는 형식 (HH:MM)으로 변환
    function epochToDateTime(epochTime) {
    var epochDate = new Date(epochToJsDate(epochTime));
    var dateTime =
    ("00" + epochDate.getHours()).slice(-2) +
    ":" +
    ("00" + epochDate.getMinutes()).slice(-2);
    return dateTime;
    }
    </script>
</body>
</html>
```
<br><br>

⭐실행 결과⭐

📖 chrome 등 브라우저 창에서 열어 줍니다.

📖 ESP32에서 보내서 Firebase에 저장되는 데이터들이 실시간으로 그래프로 그려지는 것을 관찰할 수 있습니다.

<img src = "https://github.com/john020202/SMART-DEVICE_24/assets/91440432/65e4b05b-d6d1-4528-954e-afba0e758129" width="600">


  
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

이번 실습은 저에게 좋은 학습 경험이었습니다. ESP32 보드, Wi-Fi 연결, MQTT 프로토콜을 사용하여 부저를 제어하는 방법을 배웠습니다. 이번 실습은 어려웠지만, 온라인 커뮤니티와 학습자료의 도움으로 어려움을 극복하고 실습을 완성할 수 있었습니다.



 