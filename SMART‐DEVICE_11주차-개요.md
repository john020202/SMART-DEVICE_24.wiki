OVERVIEW
========
* **Firebase**
* **Firebase 프로젝트 만들기**
* **Realtime Database 설정**
* **Firebase 인증 등록**
* **실습**
* **결론**
-------

## 1. Firebase

Firebase는 웹 및 모바일 애플리케이션을 구축하는 데 사용되는 백엔드 플랫폼입니다. 

2014년에 Google에 인수된 후로 웹 및 모바일 애플리케이션을 구축하는 개발자들에게 인기 있는 선택지가 되었습니다. 

Firebase는 애플리케이션을 빠르게 구축, 배포 및 관리할 수 있도록 다양한 기능과 도구를 제공합니다.

<img src = "https://github.com/john020202/SMART-DEVICE_24/assets/91440432/ab8db392-c3a0-4f55-b5ac-0f44da9a9a03" width="300">

📖 Firebase는 애플리케이션을 구축, 배포 및 관리할 수 있도록 다양한 기능을 제공합니다.

<strong>⭐Firebase 다양한 기능⭐</strong>

     ➡️ Realtime Database: Firebase의 Realtime Database는 실시간 데이터베이스입니다. 
        이 기능을 사용하면 애플리케이션의 데이터를 실시간으로 업데이트할 수 있습니다.

     ➡️ Authentication: Firebase의 Authentication 기능은 사용자 인증을 처리하는 데 사용됩니다. 
        이 기능을 사용하면 사용자의 로그인, 회원가입, 비밀번호 재설정 등의 기능을 구현할 수 있습니다.
                         
     ➡️ Cloud Storage: Firebase의 Cloud Storage는 클라우드 스토리지입니다. 
        이 기능을 사용하면 애플리케이션의 파일을 저장, 관리 및 공유할 수 있습니다.

     ➡️ Cloud Functions: Firebase의 Cloud Functions는 서버리스 컴퓨팅 기능입니다. 
        이 기능을 사용하면 애플리케이션의 서버측 로직을 구현할 수 있습니다.

     ➡️ Hosting: Firebase의 Hosting 기능은 애플리케이션의 호스팅을 처리하는 데 사용됩니다. 
        이 기능을 사용하면 애플리케이션을 쉽게 배포 및 관리할 수 있습니다.

     ➡️ Analytics: Firebase의 Analytics 기능은 애플리케이션의 분석을 처리하는 데 사용됩니다. 
        이 기능을 사용하면 애플리케이션의 사용자 행동, 성능, 오류 등의 분석을 할 수 있습니다.

<br><br>

<strong>⭐Firebase 유능한 점⭐</strong>

     ➡️ 빠른 개발: Firebase의 다양한 기능과 도구를 사용하면 애플리케이션을 빠르게 구축할 수 있습니다.

     ➡️ 실시간 데이터베이스: Firebase의 Realtime Database 기능을 사용하면 애플리케이션의 데이터를 실시간으로 업데이트할 수 있습니다.
                         
     ➡️ 안정적인 호스팅: Firebase의 Hosting 기능을 사용하면 애플리케이션을 안정적으로 호스팅할 수 있습니다.

     ➡️ 강력한 분석: Firebase의 Analytics 기능을 사용하면 애플리케이션의 분석을 강력하게 할 수 있습니다.

<br><br>


<strong>⭐IOT 시스템에서 데이터베이스를 사용시 장점⭐</strong>

      1. 데이터 저장: 데이터베이스를 사용하여 장치에서 생성된 데이터를 저장.
                      데이터를 장기적으로 보존하고 분석, 추세 식별 및 장치 성능 모니터링에 활용.

      2. 데이터 공유: 데이터베이스를 사용하여 장치 간에 데이터를 공유하여 장치간 상호 작용 및 정보를 공유

      3. 데이터 분석: 생성된 데이터를 분석을 통해 추세를 파악하고 분석 결과를 바탕으로 장치 성능을 개선.

      4. 데이터 보안: 데이터베이스는 무단 액세스, 사용, 공개, 중단, 수정 또는 파괴로부터 데이터를 보호.

      5. 데이터 백업: 데이터 손실로부터 데이터를 보호하고, 중요한 정보를 복구할 수 있는 안정성을 제공.
                      대표적인 데이터 베이스인 Firebase에 ESP32의 센서값을 저장하는 프로젝트를 해보겠습니다.


<br><br><br>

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

⭐No.2 빛 감지 센서값 읽기⭐ 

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

⭐No.3 빛 센서값 데이터 로깅⭐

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

     ➡️ loop() 함수를 구현하여 일정한 간격으로 센서 데이터를 Firebase Realtime Database에 전송하는 방법.

     ➡️ databasePath 변수를 사용하여 Realtime Database의 부모 노드를 생성하는 방법을 이해.

     ➡️ parentPath 및 json 변수를 사용하여 Realtime Database에 데이터를 저장하는 방법을 구현.

     ➡️ fbdo.errorReason() 함수를 사용하여 에러를 처리하는 방법.

     ➡️ Firebase.ready() 및 signupOK 변수를 사용하여 Firebase 작업 중 에러를 확인하는 방법을 이해.

---------------------------------------------------------------------------------------------------------------------------------------------------------

## ⭐Firebase의 데이터 활용⭐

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

⭐No.4 Firebase 웹 앱 호스팅⭐

📖 Firebase 호스팅은 개발자가 웹 애플리케이션의 정적 및 동적 콘텐츠를 배포할 수 있게 해주는 서비스입니다.

📖 이는 Google의 글로벌 콘텐츠 전송 네트워크(CDN)를 기반으로 하며, SSL을 통해 콘텐츠를 안전하게 제공합니다.

1. **Firebase 프로젝트 생성**: 사용자는 Firebase 콘솔을 통해 새 프로젝트를 생성합니다.
2. **Firebase CLI 설치**: 사용자의 로컬 시스템에 Firebase CLI를 설치하여 Firebase와의 상호작용을 가능하게 합니다.
3. **프로젝트 초기화**: `firebase init` 명령어를 사용하여 로컬 프로젝트 디렉토리를 Firebase 프로젝트에 연결합니다.
4. **사이트 배포**: `firebase deploy` 명령어를 사용하여 정적 파일을 Firebase 호스팅 서비스에 배포합니다. 이러한 파일은 `PROJECT_ID.web.app` 및 `PROJECT_ID.firebaseapp.com` 하위 도메인을 통해 접근할 수 있습니다.

<br><br>


📖 Firebase 웹 앱을 어디서나 접속하여 조회할 수 있도록 웹사이트 호스팅을 해보겠습니다.

<br><br>

<img src = "https://github.com/john020202/SMART-DEVICE_24/assets/91440432/d64be4a8-8200-4351-99f5-545b2ba7764c" width="500">

1. https://firebase.google.com/docs/cli?hl=ko에서 cli 실행 파일을 다운로드 받습니다. C: 드라이브의 영문 폴더에 다운로드 받습니다.        

<br><br>

<img src = "https://github.com/john020202/SMART-DEVICE_24/assets/91440432/7cbfd818-ae53-4405-9e29-38e63a326601" width="500">
               
2. firebase-tools-instant-win.exe를 더블 클릭하여 실행 해 줍니다.

<br><br>

<img src = "https://github.com/john020202/SMART-DEVICE_24/assets/91440432/7922ac30-2e0c-437b-acfc-d9d3a40aa1e2" width="500">

3. 실행하면 Firebase 로그인 메시지가 발생하고 인터넷 브라우저 창이 열립니다. 

4. 로그인을 실행할 수 있게 됩니다. 로그인이 완료되면, Firebase 프롬프트를 사용할 수 있게 됩니다.

<br><br>

<img src = "https://github.com/john020202/SMART-DEVICE_24/assets/91440432/81e5da1f-c9bf-4efd-8d1e-a5e6b688697d" width="500">

5. 위에 그림처럼 실행을 해줍니다.

<br><br>

<img src = "https://github.com/john020202/SMART-DEVICE_24/assets/91440432/e854f4a9-9780-4a21-b63b-9c50f3e3cc8a" width="600">

6. 다음 명령어를 실행하여 프로젝트 및 hosting 설정을 진행합니다.

<br><br>

<img src = "https://github.com/john020202/SMART-DEVICE_24/assets/91440432/7e5c7d39-7613-49f8-a0fa-eccbc861756b" width="600">

7. Use an existing project”를 선택합니다.
8. 화살표 키로 “ESP32-LIGHT-SENSOR”를 선택 후 엔터를 칩니다.
9. 호스팅 설정은 기본값을 사용할 예정이므로 다음 질문에 모두 엔터를 쳐 종료합니다.

<br><br>

<img src = "https://github.com/john020202/SMART-DEVICE_24/assets/91440432/e179e931-4e49-4382-8d6c-bb36a579e57c" width="600">

10. 작성한 index.html을 d:\project\public 폴더로 복사합니다.

<br><br>

<img src = "https://github.com/john020202/SMART-DEVICE_24/assets/91440432/bca89543-9ff7-4719-aa89-01973aae6cdf" width="600">

11. "firebase deploy" 다음 명령어를 사용하여 웹 앱 호스팅을 시작합니다.

<br><br>

<img src = "https://github.com/john020202/SMART-DEVICE_24/assets/91440432/1bc636c7-c568-4672-b97e-2b5fb08c49d4" width="700">

12. CLI화면에 표시된 Hosting URL을 브라우저에 입력해 주면 세계 어디서나 ESP32에서 보내는 빛 센서 값을 모니터링할 수 있습니다.


## 6. 결론

이번 실습을 통해 파이어베이스를 사용하여 IoT 프로젝트를 구축하는 과정을 경험했습니다. 프로젝트 시작부터 끝까지 다양한 단계를 거쳤는데, 가장 먼저 파이어베이스 프로젝트를 설정하고 Realtime Database를 설정했습니다. 이후에는 Firebase 인증을 등록하여 보안을 강화했습니다.

그 다음은 아두이노 보드를 사용하여 센서 데이터를 읽고 파이어베이스에 연결하는 작업을 했습니다. 이 과정에서는 실시간 데이터베이스를 활용하여 센서 데이터를 저장하고 관리하는 방법을 배웠습니다.

프로젝트를 진행하면서 어려움도 있었지만, 이를 극복하고 새로운 기술을 익히며 실력이 향상되었습니다. 파이어베이스의 다양한 기능을 활용하여 보안을 강화하고 데이터를 실시간으로 관리하는 것은 매우 중요하다는 것을 느꼈습니다.

이번 경험을 통해 파이어베이스와 IoT를 결합한 프로젝트에 대한 이해와 능력이 향상되었습니다.





 