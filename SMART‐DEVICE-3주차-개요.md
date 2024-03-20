OVERVIEW
========
#### 아두이노는 사용하기 쉬운 하드웨어와 소프트웨어를 기반으로 한 오픈소스 전자 플랫폼입니다. 

#### 아두이노 프로그래밍 언어(와이어링 기반)와 아두이노 소프트웨어(IDE, 프로세싱 기반)를 사용하여 보드에 명령을 전송할 수 있습니다. 

#### ESP32는 다양한 IoT 프로젝트에 사용되는 강력한 시스템 온 칩(SoC)입니다. Wi-Fi와 블루투스 기능을 내장하고 있으며, 듀얼 코어 프로세서와 낮은 전력 소모량으로 많은 개발자들에게 인기가 있습니다. 

#### ESP32를 사용하여 스마트 홈 디바이스, 웨어러블, 센서 네트워크 등을 만들 수 있습니다.<br>

* **아두이노(IDE2.0) 설치하기**
* **아두이노와 ESP32와의 상호작용과 연결 작동 방법** 
* **ESP32 Devkit를 이용한 LED점멸 실습**
* **결론**
-------

## 1. 아두이노(IDE2.0 이상의 버전)설치하기
아두이노 IDE 2.0 부터는 사용자 친화적인 인터페이스와 강력한 기능을 갖춘 최신 오픈소스 개발 환경입니다. 

이는 기존의 아두이노 IDE 1.0 버전에서 크게 발전하여, 개선된 UI, 향상된 보드 및 라이브러리 관리자, 디버거, 자동완성 기능 등을 제공합니다

🖥️ 아두이노IDE 2.0이상 버전의 프로그램은 이 링크를 통해 https://www.arduino.cc/en/software 다운로드 받을 수 있습니다.

<img src = "https://github.com/john020202/SMART-DEVICE_24/assets/91440432/1dedb5d9-3f4d-4d15-bcb2-2018d44951ae" width="500">
<img src = "https://github.com/john020202/SMART-DEVICE_24/assets/91440432/ec3abaf1-c48d-40ca-8013-1103947dc0ca" width="400">

🖥️ 링크를 통해 접속이 이루어지면 체크박스 표시를 클릭 후에 아래와 같은 화면으로 이동하게 된다면 바로 JUST DOWNLOAD를 클릭하여 빠르게 다운로드가 가능합니다!

🖥️ 그리고 설치 중에는 따로 설정할 내용없이 다음 버튼을 클릭하여 계속 다운로드를 진행해나가면 됩니다!<br><br><br>



<img src = "https://github.com/john020202/SMART-DEVICE_24/assets/91440432/8fb2a2c2-6e38-4e20-acf4-83751ab06953" width="500">

🖥️ ESP32 보드 매니저 설정을 위해 왼쪽 상단에 있는 파일 배너를 클릭 한 뒤에 기본 설정으로 진입해 줍니다.

🖥️ 체크박스 안에 https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json 이러한 주소링크를 입력 해주고 확인버튼을 클릭합니다!<br><br><br>




<img src = "https://github.com/john020202/SMART-DEVICE_24/assets/91440432/dcfb96a3-9402-409c-a7cb-4882b7e283cb" width="400">
<img src = "https://github.com/john020202/SMART-DEVICE_24/assets/91440432/2ee05827-d856-4a9e-abfe-e1d9ba1ec2d9" width="400">

🖥️ 왼쪽 사이드 탭에서 보드 매니저 선택을 클릭하고,

🖥️ 오른쪽 화면과 같이 검색칸에 'esp32 by Espressif Systems'를 입력을 한 뒤에 설치를 진행하면 됩니다!<br><br><br>



<img src = "https://github.com/john020202/SMART-DEVICE_24/assets/91440432/54209698-3bf0-4bd5-89f3-aa5ed9c1bdb2" width="400">
<img src = "https://github.com/john020202/SMART-DEVICE_24/assets/91440432/e43f8d2f-2522-454f-8e2e-9594f7194a44" width="400">

🖥️ 상단 툴바에서 보드 및 포트 선택을 하는 배너를 눌러 주고, 

🖥️ 'DOIT ESP32 DEVKIT V1'을 선택을 하면 됩니다!<br><br><br>


<img src = "https://github.com/john020202/SMART-DEVICE_24/assets/91440432/d98a9d37-ca67-4aeb-85b3-7280e76fce9d" width="400">

🖥️ ESP32를 사용하기 위해서는 CP210x 드라이버 다운로드가 필요합니다!

🖥️ ☢️드라이버 다운로드를 하지 않았을 시 프로그램 업로드 즉 컴파일 단계에서 오류 발생에 가장 큰 원인일 수 있습니다!!☢️

🖥️ 위 사진처럼 https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers?tab=downloads 설치링크 접속을 한 뒤 체크박스를 클릭하여 설치를 진행합니다.<br><br><br>



<img src = "https://github.com/john020202/SMART-DEVICE_24/assets/91440432/5d7b132a-954f-4fde-ae84-ed52dfc04926" width="400">

🖥️ 장치 관리자에 들어온 다음 기타 장치에서 CP2102 USB to UART Bridge Contoller 라는 항목을 찾아준 뒤 우클릭 해줍니다!

🖥️ 드라이버 업데이트를 클립해줍니다! <br><br><br>


<img src = "https://github.com/john020202/SMART-DEVICE_24/assets/91440432/161cad0b-6305-4d4a-b031-565ded1a008b" width="400">

🖥️ 찾아보기를 클릭한 뒤에 시리얼 드라이버를 설치받았던 경로를 붙여 넣어주고 확인 버튼을 클릭해 줍니다!<br><br><br>



## 2. 아두이노와 ESP32와의 상호작용과 연결 작동 방법
아두이노와 ESP32는 함께 사용할 때 강력한 IoT 프로젝트를 구현할 수 있는 조합입니다. 

아두이노는 사용자 친화적인 프로그래밍 환경을 제공하며, ESP32는 Wi-Fi 및 블루투스 기능을 내장한 강력한 마이크로컨트롤러입니다. 

이 두 기술을 결합함으로써, 스마트 홈 디바이스, 웨어러블, 센서 네트워크 등 다양한 애플리케이션을 개발할 수 있습니다.<br><br><br>



<img src = "https://github.com/john020202/SMART-DEVICE_24/assets/91440432/c2efbd98-11ea-450d-8531-680a6af35348" width="400">



🖥️ 아두이노 IDE에서 사용할 ESP32 보드를 선택합니다. 

🖥️ ESP32 보드를 연결한 USB포트를 컴퓨터에 연결하고, ‘도구’ 메뉴에서 '포트’를 선택하여 ESP32가 연결된 COM 포트를 선택합니다!<br><br><br>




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