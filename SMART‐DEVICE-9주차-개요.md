OVERVIEW
========

* **MQTT**
* **IoT(사물인터넷) 무선 통신 프로토콜**
* **COAP**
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

<strong>서버 소프트웨어 선택</strong>

     ➡️ 집에서 웹 서버를 운영하려면 먼저 어떤 서버 소프트웨어를 사용할지 결정해야 합니다.  
     ➡️ 대표적으로 Apache, Nginx, 또는 웹 호스팅 패키지 등을 선택할 수 있습니다.
     ➡️ 이 중에서 Apache나 Nginx를 주로 선택하는데, 이들은 무료이며 유연하게 설정할 수 있는 특징을 가지고 있습니다.

<strong>서버 운영체제 선택</strong>

     ➡️ 서버 소프트웨어를 선택했다면, 이를 실행할 운영체제를 결정해야 합니다. 
     ➡️ 주로 Linux 계열의 운영체제를 사용하는 것이 일반적입니다. Ubuntu, CentOS, Debian 등이 널리 사용되는데, 이들은 무료이며 웹 서버를 운영하기에 적합한 기능을 제공합니다.


<strong>설치 및 설정</strong>

     ➡️ 선택한 서버 소프트웨어와 운영체제를 설치한 후, 해당 서버 소프트웨어를 웹 서버로 구성해야 합니다. 
     ➡️ 이는 주로 설정 파일을 수정하여 진행됩니다. 예를 들어, Apache의 경우 httpd.conf 파일을 편집하여 가상 호스트 설정과 포트 설정 등을 지정할 수 있습니다.

<strong>웹 사이트 작성</strong>

     ➡️ HTML, CSS, JavaScript를 사용하여 웹 페이지를 작성합니다.
     ➡️ 동적인 콘텐츠를 제공하기 위해 PHP, Python, Node.js 등의 서버 측 스크립트 언어를 사용할 수 있습니다.

<strong>도메인 구매 및 DNS 설정</strong>

     ➡️ 집에서 운영하는 웹 서버에 접속하기 위해서는 도메인 이름이 필요합니다. 
     ➡️ 도메인을 구매한 후에는 해당 도메인을 집의 공인 IP 주소와 연결해야 합니다. 이를 위해 DNS 설정을 수행해야 합니다.

<strong>공용 IP 및 도메인 설정</strong>

     ➡️ 인터넷 공유기의 포트포워딩 설정을 통해 외부에서 접속할 수 있도록 합니다.
     ➡️ 도메인을 등록하고 DNS 설정을 통해 도메인을 웹 서버의 공용 IP 주소에 매핑합니다.

<strong>보안 및 백업</strong>

     ➡️ 웹 서버를 운영할 때 보안이 매우 중요합니다.
     ➡️ 방화벽을 설정하고, 정기적인 보안 패치를 적용하며, SSL 인증서를 설치하여 데이터를 암호화하는 등의 보안 조치를 취해야 합니다. 
     ➡️ 또한 정기적인 백업을 수행하여 데이터 손실을 방지해야 합니다.


<strong>서버 모니터링 및 유지보수</strong>

     ➡️ 서버를 운영하는 동안 서버의 성능을 모니터링하고 문제가 발생할 경우 조치해야 합니다.  
     ➡️ CPU 및 메모리 사용량, 네트워크 트래픽 등을 모니터링하여 서버의 안정성을 유지해야 합니다.
     ➡️ 또한 필요에 따라 서버 소프트웨어나 운영체제의 업그레이드를 진행해야 합니다.

<strong>확인사항</strong>

     ⭐크로스 브라우징 문제⭐
     ➡️ 다양한 웹 브라우저에서 일관된 사용자 경험을 제공하기 위해 크로스 브라우징을 고려해야 합니다.   
     ➡️ 각 브라우저는 HTML, CSS, JavaScript를 해석하는 방식이 조금씩 다르기 때문에, 이에 대한 대응책이 필요합니다.
     ➡️ 일부 브라우저에서는 웹 페이지가 올바르게 렌더링되지 않을 수 있습니다.


     ⭐버전 호환성⭐
     ➡️ 사용자가 다양한 버전의 웹 브라우저를 사용할 수 있기 때문에, 서로 다른 브라우저 버전 간의 호환성도 고려해야 합니다.
     ➡️ 특히 오래된 버전의 브라우저에서는 최신 웹 기술이나 보안 패치가 지원되지 않을 수 있습니다.


     ⭐성능 및 리소스 사용⭐
     ➡️ 웹 페이지가 복잡해지면 웹 브라우저의 성능 및 리소스 사용량도 증가합니다. 
     ➡️ 특히 모바일 기기에서는 제한된 하드웨어 자원으로 인해 웹 페이지의 로딩 시간이 길어지거나 브라우저가 느려질 수 있습니다.


     ⭐보안 취약점⭐
     ➡️ 개인 PC에서 웹 서버를 운영할 경우, 보안 취약점에 노출될 수 있습니다.  


     ⭐네트워크 문제⭐
     ➡️ 개인 PC의 인터넷 연결은 집의 일반적인 가정용으로 제공되기 때문에, 불안정할 수 있습니다. 
     ➡️ 네트워크 연결이 끊기거나 불안정할 경우, 웹 서버에 접속할 수 없게 될 수 있습니다.


     ⭐자원 제한⭐
     ➡️ 개인 PC는 일반적으로 서버로서의 역할에는 적합하지 않은 제한된 자원을 가지고 있습니다. 
     ➡️ 따라서 동시에 많은 사용자에게 서비스를 제공하거나 고성능이 요구되는 웹 애플리케이션을 호스팅하기에는 제한이 있을 수 있습니다.


     ⭐인터넷 서비스 제공 제약⭐
     ➡️ 일부 인터넷 서비스 제공자(ISP)는 가정용 인터넷 회선에서 서버 호스팅을 제한할 수 있습니다. 
     ➡️ 따라서 ISP의 정책을 확인하고 서비스 약관을 준수해야 합니다.


📖 이러한 문제점들을 고려하여 개인이 집에서 PC로 웹 서버를 운영할 때는 신중한 계획과 적절한 대책이 필요합니다.

<br><br><br>

## 5. 외부 서버 접속 웹서버 실습

⭐ DHT11 센서의 온도와 습도를 표시하는 웹 서버를 인터넷에 노출하고, 외부에서 접속
하는 실습을 진행해보겠습니다.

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





 