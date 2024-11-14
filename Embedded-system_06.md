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


**가상 환경 생성 및 활성화**

`python3 -m venv ~/dht11_env`

`source ~/dht11_env/bin/activate`


**라이브러리 설치**

`pip3 install adafruit-circuitpython-dht`


### 하드웨어 연결
DHT11 센서와 라즈베리 파이 연결 구성
* 센서 VCC: 1번 핀 (3.3V)
* 센서 GND: 6번 핀 (Ground)
* 센서 DAT: 7번 핀 (GPIO 4)

![3](https://github.com/user-attachments/assets/14b3c2a8-e16c-4899-8f07-05b1cd16c6aa)



### 소프트웨어 구현
DHT11 센서 데이터 읽기 Python 코드
![1](https://github.com/user-attachments/assets/69939490-3c49-4fba-a8bc-102d23a9a8db)

### 실행 결과
![2](https://github.com/user-attachments/assets/d8e73865-78ba-49e4-a044-ec4272b8fcff)


***

### Node-RED GPIO 실습
### Node-RED 설치 및 설정
**최신 Node.js와 Node-RED 설치**

`bash <(curl -sL https://raw.githubusercontent.com/node-red/linux-installers/master/deb/update-nodejs-and-nodered)`

![4](https://github.com/user-attachments/assets/076a714f-2d32-4ef8-829d-92218aefbd2f)

### Node-RED 실행

![5](https://github.com/user-attachments/assets/65945898-cc94-45c6-885f-b3e67d5940f8)

### GPIO 제어 노드 설치
pi-gpio 라이브러리 설치
`cd ~/.node-red`

`npm install node-red-node-pi-gpio`

**Node-RED 팔레트에서 iiot2k/node-red-gpiox 설치**

![6](https://github.com/user-attachments/assets/304ecc7c-2f76-4096-95ea-244c3abc6fda)

### 플로우 구성 및 테스트
Injection 노드 설정 (Boolean 타입, 0/1 신호)

1 (ON) 신호 주입 시:
![image](https://github.com/user-attachments/assets/d72aa723-da55-4db4-885a-096067354560)

0 (OFF) 신호 주입 시:
![image](https://github.com/user-attachments/assets/e319bd67-03c3-4360-9a5d-0a62ef07ed9f)


