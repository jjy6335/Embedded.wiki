### DHT11 센서
* DHT11은 저비용, 저전력의 디지털 온습도 센서입니다. 이 센서는 주변 환경의 온도와 상대습도를 측정하여 디지털 신호로 출력합니다.

* 특징
    * 측정 범위: 온도 0-50°C, 습도 20-90% RH
    * 정확도: 온도 ±2°C, 습도 ±5% RH
    * 분해능: 온도 1°C, 습도 1% RH
    * 응답 시간: 6초 이내
    * IoT 프로젝트, 홈 오토메이션, 기상 관측 등 다양한 분야에서 활용

### Node-RED
* Node-RED는 IBM에서 개발한 오픈소스 프로그래밍 도구로, 하드웨어 장치, API 및 온라인 서비스를 연결하는 플로우 기반의 개발 환경을 제공

* 특징
    * 브라우저 기반 플로우 에디터
    * 노드 기반 프로그래밍
    * JSON 형식의 플로우 저장
    * 확장 가능한 노드 라이브러리
    * Node-RED는 IoT 디바이스 제어, 데이터 수집 및 분석, API 통합 등 다양한 용도로 사용


### DHT11 온습도 센서 실습
**1. 실습 환경 구성**

`sudo apt-get update`

`sudo apt-get upgrade`

**Adafruit Python DHT 라이브러리 설치**

홈 디렉토리에서 라이브러리 클론

`git clone https://github.com/adafruit/Adafruit_Python_DHT.git`

**설치 스크립트 실행**

`cd Adafruit_Python_DHT`

`sudo python setup.py install`

**libgpiod 설치**

`sudo apt-get install -y libgpiod-dev`








