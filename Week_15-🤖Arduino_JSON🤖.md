OVERVIEW
========
<br>

* **JSON** 
* **AWS**
* **실습**
-------

## 1. JSON

📚 JSON (JavaScript Object Notation)은 데이터 교환을 위한 경량의 데이터 형식입니다.

⭐<strong>작동 원리<strong>

    JSON은 텍스트 기반의 데이터 교환 형식으로, 주로 객체와 배열을 사용하여 데이터를 표현합니다.

    ● 텍스트 기반: JSON은 사람이 읽고 쓰기 쉬운 텍스트 형식입니다.

    ● 객체와 배열: JSON은 객체('{}')와 배열('[]')을 사용하여 데이터를 구조화합니다. 
                  객체는 중괄호로 둘러싸여 있고, 키-값 쌍으로 구성됩니다. 배열은 대괄호로 둘러싸여 있고, 값의 리스트입니다.

    ● 데이터 타입: JSON은 문자열, 숫자, 부울, null과 같은 기본 데이터 타입을 지원합니다.

💫<strong>구조<strong>

     ● 객체(Object):

     {
    "key1": "value1",
    "key2": 42,
    "key3": true,
    "key4": ["array", "of", "values"],
    "key5": {"nested": "object"}
    }
    ➡️ 각 키-값 쌍은 콜론(':')으로 구분되고, 쌍 사이에는 쉼표(',')가 있습니다.


    ● 배열(Array):

    ["apple", "banana", "cherry"]
    ➡️ 값들은 쉼표(',')로 구분되어 있습니다.

😊<strong>사용 사례<strong>

     ● 웹 애플리케이션: 클라이언트와 서버 간의 데이터 교환 형식으로 매우 흔히 사용됩니다.

     ● 데이터 저장 및 전송: 데이터를 파일이나 데이터베이스에 저장하고 전송할 때 효과적으로 사용됩니다.

     ● API 통신: 다양한 서비스와의 API 통신에서 JSON을 데이터 포맷으로 많이 사용합니다.

😊<strong>JSON의 장점<strong>

     ● 간결하고 가독성이 좋음: 데이터 표현이 간결하여 전송 및 처리 속도가 빠릅니다.

     ● 언어 독립적: 대부분의 프로그래밍 언어에서 JSON을 쉽게 다룰 수 있는 라이브러리나 함수가 제공됩니다.

     ● 웹 친화적: JavaScript의 객체 표기법을 기반으로 하여 웹 애플리케이션과의 호환성이 뛰어납니다.



😒<strong>JSON의 단점<strong>

     ● 타입 제한: JSON은 기본 데이터 타입만 지원하여 복잡한 데이터 구조 표현에는 한계가 있습니다.

     ● 데이터 크기: 매우 큰 데이터를 처리할 때, JSON의 문자열 기반 구조가 오버헤드로 작용할 수 있습니다.


● <strong>JSON 직렬화(Serialization)와 역직렬화(Deserialization)<strong>

     JSON 직렬화(Serialization)와 역직렬화(Deserialization)는 데이터를 JSON 형식으로 변환하거나 
     JSON 형식의 데이터를 원래 데이터 형식으로 변환하는 과정을 말합니다.

     ● JSON 직렬화 (Serialization)

        JSON 직렬화는 데이터를 JSON 형식으로 변환하는 과정을 의미합니다. 
        일반적으로 객체나 데이터 구조를 JSON 문자열로 변환하여, 이를 파일에 쓰거나 네트워크를 통해 전송할 수 있습니다.

        ➡️ 네트워크 통신: 클라이언트와 서버 간에 데이터를 주고받을 때, JSON 형식으로 데이터를 직렬화하여 전송합니다.
        ➡️ 데이터 저장: 파일이나 데이터베이스에 JSON 형식으로 데이터를 저장할 때 사용됩니다.
        ➡️ 웹 프론트엔드: 웹 애플리케이션에서 서버로부터 받은 데이터를 JavaScript에서 쉽게 다루기 위해 JSON 형식으로 변환합니다.


     ● JSON 역직렬화 (Deserialization)

        JSON 역직렬화는 JSON 형식의 데이터를 원래 데이터 형식으로 변환하는 과정입니다. 
        JSON 문자열을 받아서 이를 기반으로 Python 객체나 다른 프로그래밍 언어의 데이터 구조로 변환합니다.

        ➡️ 네트워크 통신: 서버로부터 받은 JSON 형식의 데이터를 원래의 객체나 데이터 구조로 변환하여 사용합니다.
        ➡️ 파일 로딩: JSON 형식의 파일을 읽어와서 메모리에 로드할 때 사용됩니다.
        ➡️ 웹 백엔드: 클라이언트로부터 받은 JSON 데이터를 데이터베이스에 저장하거나, 비즈니스 로직에서 처리할 때 사용됩니다.

● 결론

JSON은 데이터 교환 형식으로서 간결함과 유연성을 제공하여 현대의 웹 개발에서 중요한 역할을 합니다. 

데이터의 직렬화와 역직렬화를 통해 다양한 환경에서 데이터를 효과적으로 처리할 수 있습니다. 

그러나 복잡한 데이터 구조를 다룰 때는 고려해야 할 사항이 있습니다.



<br><br><br>

## 2. AWS

📚 Amazon Web Services(AWS)는 전 세계적으로 클라우드 컴퓨팅 서비스를 제공하는 리더입니다. 

2006년에 첫 서비스를 시작한 AWS는 오늘날 거의 모든 산업 분야에 걸쳐 다양한 클라우드 기반 솔루션을 제공하고 있습니다.


📖<strong>역사<strong>

    ● AWS는 2006년 3월에 첫 번째 서비스인 Amazon S3(Simple Storage Service)를 출시하며 시작되었습니다. 
      이후 EC2(Elastic Compute Cloud), RDS(Relational Database Service), SQS(Simple Queue Service) 등 
      다양한 서비스를 연속적으로 출시하면서 클라우드 컴퓨팅 시장에서의 입지를 확립했습니다.

🖥️<strong>주요 서비스<strong>

    ● AWS는 컴퓨팅, 스토리지, 데이터베이스, 네트워킹, 분석, 머신러닝, 보안 등 다양한 분야의 서비스를 제공합니다. 
      이들은 모두 고도로 확장 가능하고, 탄력적인 인프라를 기반으로 합니다.

<br><br>

⭐<strong>AWS의 핵심 서비스<strong>⭐

💻컴퓨팅🖥️

    ● Amazon EC2

       Amazon EC2는 가상 서버 인스턴스를 제공하는 서비스로, 다양한 크기와 사양의 인스턴스를 선택할 수 있습니다. 
       사용자는 인스턴스를 통해 서버의 성능과 용량을 유연하게 조정할 수 있습니다.


    ● AWS Lambda

       AWS Lambda는 서버리스 컴퓨팅 서비스를 제공하여, 사용자가 서버를 관리할 필요 없이 코드 실행을 할 수 있게 합니다. 
       이벤트 기반으로 자동으로 코드를 실행할 수 있으며, 사용한 만큼만 비용을 지불합니다.

🫙스토리지🫙

    ● Amazon S3

       Amazon S3는 확장성이 뛰어난 객체 스토리지 서비스로, 데이터 백업, 복원, 분석 등 다양한 용도로 사용됩니다. 
       S3는 높은 가용성과 내구성을 제공하며, 글로벌 분산 저장소를 통해 데이터를 안전하게 저장할 수 있습니다.


    ● Amazon EBS
       Amazon EBS(Elastic Block Store)는 EC2 인스턴스에 연결할 수 있는 블록 스토리지 서비스입니다. 
       EBS는 고성능과 고가용성을 제공하며, 데이터베이스, 파일 시스템, 애플리케이션의 데이터를 저장하는 데 적합합니다.

🪪데이터베이스📟

    ● Amazon RDS

       Amazon RDS(Relational Database Service)는 MySQL, PostgreSQL, MariaDB, Oracle, SQL Server 등 
       다양한 관계형 데이터베이스를 관리형으로 제공하는 서비스입니다. 자동 백업, 패치 관리, 복구 등 데이터베이스 관리의 번거로움을 줄여줍니다.


    ● Amazon DynamoDB
 
       Amazon DynamoDB는 NoSQL 데이터베이스 서비스로, 빠르고 확장성이 뛰어난 데이터 저장 솔루션을 제공합니다. 
       서버리스 환경에서 사용이 가능하며, 자동으로 데이터를 분산 저장하고, 성능을 최적화합니다.

🛜네트워킹🛜

    ● Amazon VPC

       Amazon VPC(Virtual Private Cloud)는 가상 네트워크를 생성하여 AWS 리소스를 안전하게 분리하고 관리할 수 있는 서비스입니다. 
       사용자 지정 IP 주소, 서브넷, 라우팅 테이블 등을 구성할 수 있습니다.


    ● Amazon CloudFront

       Amazon CloudFront는 AWS의 콘텐츠 전송 네트워크(CDN) 서비스로, 전 세계적으로 콘텐츠를 빠르고 안전하게 전달할 수 있도록 지원합니다. 
       다양한 엣지 로케이션을 통해 지연 시간을 최소화하고, 콘텐츠를 전송합니다.

✅분석☑️

    ● Amazon Redshift

       Amazon Redshift는 대규모 데이터 웨어하우스 서비스로, SQL 기반의 쿼리 성능을 최적화하여 대용량 데이터를 빠르게 분석할 수 있게 합니다. 
       복잡한 쿼리를 처리하고, 분석 결과를 실시간으로 제공합니다.


    ● Amazon EMR

       Amazon EMR(Elastic MapReduce)는 대규모 데이터를 처리하기 위한 분산 컴퓨팅 서비스입니다. 
       Apache Hadoop, Spark, HBase 등을 사용하여 빅데이터 분석, 데이터 웨어하우징, 머신러닝 작업을 수행할 수 있습니다.

🤖AI 및 머신러닝🤖

    ● Amazon SageMaker

       Amazon SageMaker는 머신러닝 모델 개발, 학습, 배포를 위한 완전 관리형 서비스입니다. 
       다양한 알고리즘과 도구를 제공하여 개발자가 쉽고 빠르게 모델을 개발하고 운영할 수 있도록 지원합니다.


    ● Amazon Rekognition

       Amazon Rekognition은 이미지 및 비디오 분석 서비스로, 얼굴 인식, 객체 탐지, 활동 분석 등을 제공합니다. 
       사용자는 비디오에서 특정 객체나 사람을 감지하고 분석할 수 있습니다.

<br><br>

<strong>AWS의 작동 원리<storng>

    ● 글로벌 인프라

      AWS는 전 세계에 분포된 데이터 센터를 통해 서비스를 제공합니다. 이 데이터 센터들은 리전(Region)과 가용 영역(Availability Zone)으로 나뉩니다.

      ➡️리전 (Region): 특정 지리적 위치에 존재하는 데이터 센터의 모음입니다. 각 리전은 다른 리전과 완전히 독립적입니다.

      ➡️가용 영역 (Availability Zone): 리전 내에 있는 하나 이상의 데이터 센터입니다. 각 가용 영역은 서로 독립적이지만, 짧은 지연 시간으로 연결됩니다.

<strong>글로벌 리전 및 가용 영역<strong>

     리전은 물리적으로 분리된 데이터 센터 집합체로, 각 리전은 여러 가용 영역(AZ)으로 구성됩니다. 
     가용 영역은 지리적으로 분리된 데이터 센터로, 하나의 리전 내에서 장애 발생 시에도 다른 가용 영역에서 서비스를 계속 제공할 수 있도록 합니다.


<strong>비용 및 가격 책정 모델<strong>

     ● 가격 책정 전략

       AWS는 사용한 만큼만 비용을 지불하는 '종량제' 모델을 채택하고 있습니다. 
       이는 고객이 자원을 실제 사용량에 따라 비용을 지불할 수 있게 하여, 비용 효율성을 극대화합니다.


     ● 비용 관리 도구

       AWS는 비용 관리 및 최적화를 위한 다양한 도구를 제공합니다. 
       AWS Cost Explorer, AWS Budgets, AWS Trusted Advisor 등을 통해 고객은 자원의 사용량과 비용을 실시간으로 모니터링하고, 최적화할 수 있습니다.

<img src = "https://github.com/john020202/SMART-DEVICE_24/assets/91440432/38955a9f-797e-48b4-a384-14d64fce41c1" width="300">
<br><br>

● <strong>결론<strong>

     Amazon Web Services(AWS)는 전 세계 클라우드 컴퓨팅 시장에서 독보적인 위치를 차지하고 있으며, 다양한 서비스와 강력한 인프라를 통해 고객들에게 
     유연하고 확장 가능한 솔루션을 제공하고 있습니다. 

     AWS의 주요 서비스인 컴퓨팅, 스토리지, 데이터베이스, 네트워킹, 분석, AI 및 머신러닝은 각기 다른 요구사항을 가진 다양한 산업 분야의 
     고객에게 적합한 솔루션을 제공합니다.

     AWS는 보안과 컴플라이언스, 비용 관리 측면에서도 우수한 지원을 제공하여 고객이 안정적이고 효율적으로 클라우드 환경을 활용할 수 있도록 돕고 있습니다. 
     또한, 글로벌 리전과 가용 영역을 통해 높은 가용성과 내결함성을 보장하며, 지속적인 서비스 개선과 확장을 통해 미래의 클라우드 컴퓨팅 시장을 
     선도할 준비가 되어 있습니다.

     경쟁이 치열한 클라우드 시장에서 AWS는 혁신적인 기술과 서비스를 바탕으로 계속해서 성장하고 있으며, 
     고객의 다양한 요구를 충족시키기 위한 노력을 지속하고 있습니다. 3

<br><br><br>

## 3. 실습

No.1 ArduinoJson라이브러리

📚 실습에 앞서 Arduinojson by Benoit Blanchon 라이브러리 설치합니다.

<img src = "https://github.com/john020202/SMART-DEVICE_24/assets/91440432/7d719500-a374-4434-9714-dc1281e0c9d3" width="400">

<br><br>

📚 버퍼 사이즈 계산을 위해서 링크로 이동합니다. https://arduinojson.org/v6/assistant/#/

📚 Step1: 그림과 같이 Processor와 Mode, Input type 설정을 합니다.

<img src = "https://github.com/john020202/SMART-DEVICE_24/assets/91440432/ee723fa6-32bd-44c3-bef5-3771d78d2c6d" width="600">

<br><br>

📚 Step2: 밑에 코드를 복사 및 붙여넣기를 하여 샘플 Json데이터 입력을 합니다.

```c++
"token_type":"bearer",
"access_token":"c281d73b097",
"expires_in":43199,
"refresh_token":"0a0c90af08f",
"refresh_token_expires_in":5184000,
"scope":"account_email profile"
```
<img src = "https://github.com/john020202/SMART-DEVICE_24/assets/91440432/c5a6f09f-7aa4-4306-8c61-35aee437c6c2" width="600">

<br><br>

📚 Step3: 권장 버퍼 크기를 확인합니다.

<img src = "https://github.com/john020202/SMART-DEVICE_24/assets/91440432/5f107097-7e65-4660-8a28-231d14e73e5b" width="600">

<br><br>
📚 아두이노 실습 코드
```c++
#include <ArduinoJson.h>
void setup() {
  // Initialize serial port
  Serial.begin(115200);
  while (!Serial) continue;
  delay(3000);
  // JSON 문서 할당
  //
  // 괄호 안의 200은 메모리 풀의 용량(바이트)입니다.
  // JSON 문서와 일치하도록 이 값을 변경하는 것을 잊지 마십시오.
  // https://arduinojson.org/v6/assistant 를 사용하여 용량을 계산합니다.
  StaticJsonDocument<256> doc;
  // StaticJsonDocument<N>은 스택에 메모리를 할당합니다.
  // 힙에 할당하는 DynamicJsonDocument로 대체할 수 있습니다.
  // DynamicJsonDocument doc(200);
  // JSON 입력 문자열.
  char json[] = R"rawliteral({
    "token_type":"bearer",
    "access_token":"c281d73b097",
    "expires_in":43199,
    "refresh_token":"0a0c90af08f",
    "refresh_token_expires_in":5184000,
    "scope":"account_email profile"
  })rawliteral";
  Serial.println(json);
  // Deserialize the JSON document
  DeserializationError error = deserializeJson(doc, json);
  // Test if parsing succeeds.
  if (error) {
    Serial.print(F("deserializeJson() failed: "));
    Serial.println(error.f_str());
    return;
  }
  // Fetch values.
  const char* access_token = doc["access_token"];
  const char* refresh_token = doc["refresh_token"];
  long expires_in = doc["expires_in"];
  // Print values.
  Serial.print("Access token : ");
  Serial.println(access_token);
  Serial.print("Refresh token : ");
  Serial.println(refresh_token);
  Serial.print("Expire time : ");
  Serial.println(expires_in);
}
void loop() {
  // not used in this example
}
```

⭐실행 결과⭐

• JSON문자열의 데이터을 파싱하여 각각의 값으로 출력된 것을 확인할 수 있습니다.

<img src = "https://github.com/john020202/SMART-DEVICE_24/assets/91440432/0cfc1d25-a6ad-49c5-891b-063113d28428" width="400">

<br><br>

<strong>⭐작동원리와 간단한 코드설명⭐</strong>

    1. #include <ArduinoJson.h>:

      • ArduinoJson 라이브러리를 포함합니다. 이 라이브러리는 JSON 데이터를 파싱하고 생성하는 데 사용됩니다.


    2. StaticJsonDocument<256> doc;:

       • JSON 데이터를 저장할 StaticJsonDocument 객체를 선언합니다. 이 객체는 256바이트의 메모리를 할당받아 스택에 저장됩니다. 
       • JSON 데이터의 크기에 따라 필요한 메모리 크기를 적절히 조정해야 합니다.

    3. JSON 입력 문자열:

       • 파싱할 JSON 데이터를 문자열 형태로 정의합니다. 여기서 JSON 데이터는 여러 키-값 쌍으로 이루어져 있습니다.


    4. DeserializationError error = deserializeJson(doc, json);:

       • JSON 문자열을 doc 객체로 파싱합니다. 이 과정에서 오류가 발생하면 error 객체에 오류 정보가 저장됩니다.


    5. 값 추출:

       • const char* access_token = doc["access_token"];: JSON 데이터에서 access_token 값을 추출합니다.
       • const char* refresh_token = doc["refresh_token"];: JSON 데이터에서 refresh_token 값을 추출합니다.
       • long expires_in = doc["expires_in"];: JSON 데이터에서 expires_in 값을 추출합니다.

JSON 데이터를 파싱하여 특정 값을 추출하고, 이를 시리얼 모니터에 출력하는 과정을 보여줍니다. 

JSON 데이터를 저장할 `StaticJsonDocument` 객체를 선언하고, 파싱할 JSON 문자열을 정의합니다. 

JSON 문자열에는 `token_type`, `access_token`, `expires_in`, `refresh_token`, `refresh_token_expires_in`, `scope` 등의 키-값 쌍이 포함되어 있습니다. 

문자열을 시리얼 모니터에 출력한 후, `deserializeJson` 함수를 사용하여 JSON 문자열을 `doc` 객체로 파싱합니다.

파싱 과정에서 오류가 발생하면, 오류 메시지를 시리얼 모니터에 출력하고 `setup` 함수를 종료합니다. 

오류가 없다면, JSON 데이터에서 `access_token`, `refresh_token`, `expires_in` 값을 추출합니다. 

추출한 값을 시리얼 모니터에 출력하여 사용자가 확인할 수 있도록 합니다.

---------------------------------------------------------------------------------------------------------------------------------------------------------
No.2 📚 Access token을 요청하는 코드를 Json Library를 활용하도록 실습 해보겠습니다.

📚 버퍼 사이즈 계산을 위해서 링크로 이동합니다. https://arduinojson.org/v6/assistant/#/

📚그림과 같이 Processor와 Mode, Input type 설정을 합니다.

<img src = "https://github.com/john020202/SMART-DEVICE_24/assets/91440432/a75f295f-979d-4c66-aa75-18e50f760386" width="600">

<br><br>

📚 아두이노 실습 코드
```c++
#include <ArduinoJson.h>

void setup() {
  // Initialize Serial port
  Serial.begin(115200);
  while (!Serial) continue;

  delay(3000);

   // JSON 문서 할당
   //
   // 괄호 안의 200은 이 문서에 할당된 RAM입니다.
   // 요구 사항에 맞게 이 값을 변경하는 것을 잊지 마십시오.
   // https://arduinojson.org/v6/assistant를 사용하여 용량을 계산합니다.
  StaticJsonDocument<256> doc;

   // StaticJsonObject는 스택에 메모리를 할당하고,
   // 힙에 할당하는 DynamicJsonDocument로 대체할 수 있습니다.
   //
   // DynamicJsonDocument doc(200);

   // 문서에 값 추가
  doc["object_type"] = "text";
  doc["text"] = "텍스트 영역입니다. 최대 " + String(200)+ "자 표시 가능합니다.";

  doc["link"]["web_url"]  = "https://developers.kakao.com";
  doc["link"]["mobile_web_url"] = "https://developers.kakao.com";

  doc["button_title"] = "바로 확인";

  String jsonString ;
  String jsonPretyString ;

  // 최소화된 JSON을 생성하여 직렬 포트로 보냅니다.
  //
  serializeJson(doc, jsonString);
  Serial.println(jsonString);
  // The above line prints:
  /*
   { "object_type": "text", "text": "텍스트 영역입니다. 최대 200자 표시 가능합니다.", "link": { "web_url": "https://developers.kakao.com", "mobile_web_url": "https://developers.kakao.com" }, "button_title": "바로 확인" }
  */

  // Start a new line
  Serial.println();

  // prettified JSON을 생성하고 직렬 포트로 보냅니다.
  //
  serializeJsonPretty(doc, jsonPretyString);
  Serial.println(jsonPretyString);
  /*
   {
        "object_type": "text",
        "text": "텍스트 영역입니다. 최대 200자 표시 가능합니다.",
        "link": {
            "web_url": "https://developers.kakao.com",
            "mobile_web_url": "https://developers.kakao.com"
        },
        "button_title": "바로 확인"
    }
  */
}

void loop() {
  // not used in this example
}
```

⭐실행 결과⭐

• 주어진 data를 JSON문자열로 출력합니다. 줄바꿈 없는 양식이나 줄바꿈 있는 양식을 선택하여 출력할 수 있습니다.

<img src = "https://github.com/john020202/SMART-DEVICE_24/assets/91440432/53abca48-541d-4479-bee1-f18bd3f5a7d6" width="800">

<br><br>

<strong>⭐작동원리와 간단한 코드설명⭐</strong>

    1. JSON 문서 구성:

      • doc["object_type"] = "text";, doc["text"] = "텍스트 영역입니다. 최대 200자 표시 가능합니다.";: JSON 문서에 키-값 쌍을 추가합니다.
      • doc["link"]["web_url"] = "https://developers.kakao.com";, doc["link"]["mobile_web_url"] = "https://developers.kakao.com";: 
        중첩된 구조로 웹 URL을 추가합니다.
      • doc["button_title"] = "바로 확인";: 버튼 제목을 추가합니다.



    2. 직렬화 및 출력

       • String jsonString;, String jsonPretyString;: 직렬화된 JSON을 저장할 문자열 변수를 선언합니다.
       • serializeJson(doc, jsonString);: 최소화된 형식의 JSON을 생성하여 jsonString에 저장하고, 이를 시리얼 모니터에 출력합니다.
       • serializeJsonPretty(doc, jsonPretyString);: 보기 좋게 포맷팅된 JSON을 생성하여 jsonPretyString에 저장하고, 이를 시리얼 모니터에 출력합니다.

    3. 결과 확인

       • Serial.println(jsonString); 및 Serial.println(jsonPretyString);: 각각 최소화된 JSON과 보기 좋게 포맷팅된 JSON을 출력합니다.

코드는 먼저 ArduinoJson 라이브러리를 포함하고, 시리얼 통신을 초기화하여 Arduino와 컴퓨터 사이의 통신을 준비합니다. 

JSON 데이터는 `StaticJsonDocument` 객체를 사용하여 메모리에 할당하고, 여기에 필요한 데이터를 추가합니다. 

코드 예제에서는 텍스트, 링크 URL, 버튼 제목 등의 필드를 포함한 JSON 데이터를 구성합니다.

JSON 데이터를 최소화된 형식과 보기 좋은 포맷으로 직렬화하여 각각의 문자열 변수에 저장하고, 시리얼 모니터에 출력합니다. 

최소화된 형식의 JSON은 한 줄로 압축된 상태로 출력되며, 보기 좋은 포맷의 JSON은 들여쓰기와 줄바꿈을 포함하여 구조적으로 보기 쉽게 출력됩니다.

---------------------------------------------------------------------------------------------------------------------------------------------------------

No.3 📚 카카오톡 서버에서 받은 JSON을Decoding하여 Expire 값을 확인하는 예제를 진행하겠습니다.

📚 아두이노 실습 코드
```c++
#include <ArduinoJson.h>

#include <WiFi.h>
#include <HTTPClient.h>
#include <ArduinoJson.h>

const char* ssid = "Your_SSID";          // 사용하는 WiFi 네트워크 이름 (SSID)
const char* password = "Your_Password";  // 사용하는 WiFi 네트워크 비밀번호

const String rest_api_key = "REST API KEY";
String access_token = "Access token";
String refresh_token = "Refresh token";

#define MsgSendInterval 3600  // 60 * 60 초, 즉 한시간 간격으로 전송
long timeout = 3600;          //시간을 초로 나타냄
int sensorValue = 0;
int sensorPin = 34;

void setup() {
  Serial.begin(115200);

  WiFi.begin(ssid, password);
  Serial.println("Connecting");
  while (WiFi.status() != WL_CONNECTED) {
    Serial.print(".");
    delay(1000);
  }
  Serial.print("\nConnected to WiFi : ");
  Serial.println(WiFi.localIP());
}
void loop() {
  if (timeout++ > MsgSendInterval)  // 1시간(60 * 60)에 1번씩 전송
  {
    if (isAccessTokenExpired() == true) {
      if (update_access_token() == false) {
        Serial.println("Access token update failed");
      }
    }
    sensorValue = analogRead(sensorPin);
    send_message();
    timeout = 0;
  }

  delay(1000);
}


// str문자열에서 start_string와 end_string사이의 문자열을 추출하는 함수
/*
String extract_string(String str, String start_string, String end_string)
{
  int index1 = str.indexOf(start_string) + start_string.length();
  int index2 = str.indexOf(end_string, index1);
  String value = str.substring(index1, index2);
  return value;
}
*/

bool isAccessTokenExpired() {
  HTTPClient http;
  bool returnVal = true;

  StaticJsonDocument<100> doc;
  /*
curl -v -X GET "https://kapi.kakao.com/v1/user/access_token_info" \
  -H "Authorization: Bearer ${ACCESS_TOKEN}"
*/
  if (!http.begin("https://kapi.kakao.com/v1/user/access_token_info")) {
    Serial.println("\nfailed to begin http\n");
  }
  http.addHeader("Authorization", "Bearer " + access_token);

  int httpCode = http.GET();

  // httpCode will be negative on error
  if (httpCode > 0) {
    // file found at server
    if (httpCode == HTTP_CODE_OK) {
      String payload = http.getString();
      Serial.println(payload);
      // Deserialize the JSON document
      DeserializationError error = deserializeJson(doc, payload);
      long expire_time = doc["expires_in"];
      Serial.println(expire_time);
      if (expire_time > 0) {
        returnVal = false;
      } else {
        returnVal = true;
      }
    }
  } else {
    Serial.printf("[HTTP] GET... failed, error: %s\n",
                  http.errorToString(httpCode).c_str());
  }
  http.end();
  return returnVal;
}

void send_message() {
  HTTPClient http;

  StaticJsonDocument<300> doc;

  String url = "https://kapi.kakao.com/v2/api/talk/memo/default/send";
  if (!http.begin(url)) {
    Serial.println("\nfailed to begin http\n");
  }

  http.addHeader("Authorization", "Bearer " + access_token);
  http.addHeader("Content-Type", "application/x-www-form-urlencoded");

  int http_code;
  /* 카카오톡 default 템플릿
   template_object={
        "object_type": "text",
        "text": "텍스트 영역입니다. 최대 200자 표시 가능합니다.",
        "link": {
            "web_url": "https://developers.kakao.com",
            "mobile_web_url": "https://developers.kakao.com"
        },
        "button_title": "바로 확인"
    }
    */
  doc["object_type"] = "text";
  doc["text"] = "토양 센서 값 :" + String(sensorValue);
  //doc["link"]["web_url"] = "https://www.naver.com";
  JsonObject obj = doc.createNestedObject();
  doc["link"] = obj;

  String data;
  // Generate the minified JSON and send it to the Serial port.
  //
  serializeJson(doc, data);
  Serial.println(data);

  http_code = http.POST("template_object=" + data);
  Serial.print("HTTP Response code: ");
  Serial.println(http_code);

  String response;
  if (http_code > 0) {
    response = http.getString();
    Serial.println(response);
  }

  http.end();
}

/*
curl -v -X POST "https://kauth.kakao.com/oauth/token" \
 -H "Content-Type: application/x-www-form-urlencoded" \
 -d "grant_type=refresh_token" \
 -d "client_id=${REST_API_KEY}" \
 -d "refresh_token=${USER_REFRESH_TOKEN}"
*/
bool update_access_token() {
  HTTPClient http;
  bool retVal = false;
  StaticJsonDocument<400> doc;

  String url = "https://kauth.kakao.com/oauth/token";
  String nrefresh_token = "";
  if (!http.begin(url)) {
    Serial.println("\nfailed to begin http\n");
  }
  http.addHeader("Content-Type", "application/x-www-form-urlencoded");
  int http_code;
  String data = "grant_type=refresh_token&client_id=" + rest_api_key + "&refresh_token=" + refresh_token;
  Serial.println(data);
  http_code = http.POST(data);
  Serial.print("HTTP Response code: ");
  Serial.println(http_code);

  String response;
  if (http_code > 0) {
    response = http.getString();
    Serial.println(response);

    // Deserialize the JSON document
    DeserializationError error = deserializeJson(doc, response);

    const char* atoken = doc["access_token"];
    const char* rtoken = doc["refresh_token"];

    Serial.print("Access token : ");
    Serial.println(atoken);
    Serial.print("New refresh token : ");
    Serial.println(rtoken);

    access_token = atoken;
    //만료 1개월전부터 갱신되므로 data가 없을 수도 있음
    if (rtoken != NULL) {
      refresh_token = rtoken;
    }

    retVal = true;
  } else {
    retVal = false;
  }
  http.end();
  return retVal;
}

```

⭐실행 결과⭐

이전에 진행했었던 실습과 동일하게 토양 센서 값이 일정한 

시간 간격으로 카카오톡 메세지로 전송되는 것을 확인할 수 있습니다.

<img src = "https://github.com/john020202/SMART-DEVICE_24/assets/91440432/312e91ef-e7fb-472f-bb49-963622dbfe6f" width="500">

➡️토양 센서 값이 0으로 측정되는 이유는 토양센서를 화분이 있는 흙 또는 토양에 직접적으로 접촉하지 않았기 때문입니다!


<br><br>

<strong>⭐작동원리와 간단한 코드설명⭐</strong>

    1. 메인 루프 (loop 함수)

      • MsgSendInterval (한 시간)마다 센서 데이터를 수집하고 서버로 전송합니다.
      • timeout 변수를 사용하여 메시지 전송 간격을 제어합니다.


    2. AccessToken 만료 여부 확인 (isAccessTokenExpired 함수)

       • https://kapi.kakao.com/v1/user/access_token_info 엔드포인트에 access_token을 사용하여 GET 요청을 보냅니다.
       • 요청 성공 시 반환된 JSON에서 expires_in 값을 확인하여 AccessToken의 유효성을 검사합니다.


    3. 메시지 전송 (send_message 함수)

       • https://kapi.kakao.com/v2/api/talk/memo/default/send 엔드포인트에 access_token을 사용하여 POST 요청을 보냅니다.
       • JSON 형식의 메시지 데이터를 구성하고, template_object 필드에 데이터를 담아 전송합니다.

    4. AccessToken 갱신 (update_access_token 함수)

       • https://kauth.kakao.com/oauth/token 엔드포인트에 refresh_token을 사용하여 POST 요청을 보냅니다.
       • 요청 성공 시 반환된 JSON에서 새로운 access_token과 refresh_token을 추출하여 변수에 업데이트합니다.


코드는 먼저 WiFi 네트워크에 접속을 시도하고, 연결이 완료되면 할당된 IP 주소를 시리얼 모니터에 출력합니다. 

메인 루프에서는 지정된 간격(MsgSendInterval 마다)으로 센서에서 데이터를 읽어와 카카오톡 API를 사용해 메시지를 전송합니다.

AccessToken의 만료 여부를 확인하는 isAccessTokenExpired 함수는 

https://kapi.kakao.com/v1/user/access_token_info 엔드포인트에 access_token을 사용하여 GET 요청을 보내고, 

반환된 JSON에서 expires_in 값을 통해 유효성을 판단합니다.

메시지를 전송하는 send_message 함수는 

https://kapi.kakao.com/v2/api/talk/memo/default/send 엔드포인트에 access_token을 사용하여 

JSON 형식의 데이터를 POST 요청으로 전송합니다. 이때 센서에서 읽은 데이터를 포함시켜 전송합니다.

AccessToken을 갱신하는 update_access_token 함수는 

https://kauth.kakao.com/oauth/token 엔드포인트에 저장된 refresh_token을 사용하여 POST 요청을 보내고, 

반환된 JSON에서 새로운 access_token과 필요시 refresh_token을 업데이트합니다.
