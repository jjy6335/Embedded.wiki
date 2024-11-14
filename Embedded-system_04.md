### 전자회로 기초
**1. 전압과 전류**
* 전압 (Voltage): 전하를 이동시키는 전기적인 힘으로, 전기 회로의 두 지점 사이의 전위 차를 나타냄. 단위- 볼트(V)
* 전류 (Current): 전하가 회로를 따라 흐르는 양을 나타내며, 단위- 암페어(A). 전류는 전압에 의해 발생하며, 회로의 흐름을 나타냄.

**2. 옴의 법칙**
* 옴의 법칙은 전압(V), 전류(I), 저항(R) 간의 관계를 설명. 
*  ( V = I \times R )로 표현. 
* 전압은 전류와 저항의 곱.전기 회로의 기본 원리 중 하나.

**3. 아날로그 신호와 디지털 신호**
* 아날로그 신호: 연속적인 전압이나 전류의 변화를 나타냄, 시간에 따라 무한한 값을 가질 수 있음. ex)소리나 온도 센서의 출력 신호
* 디지털 신호: 이산적인 값, 주로 0과 1로 이루어진 신호. 
* 컴퓨터와 같은 디지털 장치에서 사용, 정보의 처리가 용이.

**4. 직류와 교류**
* 직류 (DC, Direct Current): 전류의 방향이 일정, 전압도 일정하게 유지되는 전류. 배터리나 태양광 패널에서 주로 사용.
* 교류 (AC, Alternating Current): 전류의 방향과 크기가 주기적으로 변하는 전류, 가정용 전원(예: 220V 전원)에서 사용. 변압기를 통해 전압을 쉽게 조절할 수 있음.

**5. 전압 분배 법칙**
* 전압 분배 법칙은 직렬 회로에서 각 저항에 걸리는 전압이 저항의 비율에 따라 분배된다는 원리.
* 닫혀져 있는 회로에서 저항에 걸리게 되는 전압은 옴의 법칙(V = IR)에 의해서 전체 회로에 걸리는 전압과 같음.

**6. PWM (Pulse Width Modulation)**
* PWM은 펄스의 폭(전압이 HIGH 상태인 시간)을 조절하여 평균 전압을 변화시키는 기술.
* 모터의 속도 조절, LED 밝기 조절 등에 사용, 아날로그 신호를 디지털 방식으로 제어할 수 있음.


***
### 전자 부품
**1. 수동 소자와 능동 소자**
* 수동 소자 (Passive Components): 전원을 공급하지 않고 전류나 전압을 조절하는 소자
    * ex) 저항, 인덕터, 커패시터 등등
    *  에너지를 저장하거나 방출하는 역할/ 스스로 전원을 생성하지는 않음.
* 능동 소자 (Active Components): 전원을 공급받아 작동, 신호를 증폭하거나 전환하는 역할을 하는 소자.
    * ex)다이오드, 트랜지스터, 집적회로(IC) 등등
    *  능동 소자는 신호를 조작하고 전력을 증대시킬 수 있음.

**2. 저항(R), 인덕터(L), 커패시터(C)**
* 저항 (R): 전류의 흐름을 방해하는 소자로, 단위- 옴(Ω). 전압과 전류 간의 비율을 나타내고 옴의 법칙에 따라 작동.
* 인덕터 (L): 전류가 흐를 때 자기장을 생성하는 소자로, 전류의 변화를 저항하려고 하며, 단위- 헨리(H). 주로 필터링 및 신호 처리에 사용.
* 커패시터 (C): 전기를 저장하는 소자로, 전압이 걸리면 전하를 저장, 전압이 제거되면 전하를 방출. 단위- 패럿(F). 커패시터는 필터링, 커플링 및 타이밍 회로에 사용.

**3. 저항 읽는 법**
* 저항의 값은 보통 색깔 코드로 표시. 
* 색띠는 일반적으로 4개의 색띠로 구성/첫 두 개는 각 각 10의 자리, 1의 자리 숫자, 세 번째는 곱하기 10의 거듭제곱을 나타내고, 네 번째는 오차(정확도)를 나타냄.
*  5색띠 저항은 첫 3개의 숫자가 각 100의 자리수, 10의 자리수, 1의 자릿수를 뜻하고 4번째 띠가 10의 거듭제곱이며 5번째가 오차를 나타냄.

**4. 다이오드와 트랜지스터**
* 다이오드: 전류가 한 방향으로만 흐르도록 하는 능동 소자. 
* 일반적으로 정방향 전압이 가해지면 전류가 흐르고, 역방향 전압이 가해지면 전류가 차단. ex) 정류기 및 신호 변환에 사용.

* 트랜지스터: 전류를 증폭하거나 스위치 역할을 하는 능동 소자. 
* 기본적으로 베이스(B), 컬렉터(C), 이미터(E)의 세 단자를 가지고 있으며, 입력 신호에 따라 출력 전류를 조절할 수 있음. ex) 증폭기 및 디지털 회로에서 사용.


***
### Raspberry Pi GPIO & 통신 프로토콜
### 1. GPIO (General Purpose Input/Output)
* 범용 입출력 핀으로, 전자 회로와 상호작용하며, 디지털 신호를 입력받거나 출력할 수 있는 핀.

**GPIO 핀 설명**

![gpio](https://github.com/user-attachments/assets/583db0eb-16cb-4b77-9e6b-5959b0db8b7f)

* Physical Pin Numbering: 실제 보드의 핀 번호
* BCM Numbering: Broadcom SoC에서 정의된 핀 번호
* 전원 핀: 3.3V 및 5V 전원 공급 핀
* GND (접지) 핀: 접지용 핀

**GPIO 핀 기능**
* 입력: 스위치 같은 외부 장치로부터 신호 입력
* 출력: LED 같은 장치 제어
* PWM (Pulse Width Modulation): 서보 모터의 속도 및 위치 제어
* 통신 프로토콜 지원: I2C, SPI, UART 통신 지원

**GPIO 제어 방법**
* Python의 RPi.GPIO 라이브러리를 사용하여 GPIO 핀을 제어할 수 있음.
* C/C++, Scratch, Node.js 등 다양한 언어로도 제어 가능

### 2. I2C, SPI, UART 통신 프로토콜
**I2C (Inter-Integrated Circuit)**

![i2c](https://github.com/user-attachments/assets/1913e0e2-9188-4703-aebe-16c6d124892d)

* I2C는 마스터-슬레이브 방식의 양방향 통신 프로토콜.
* 두 개의 라인(SDA, SCL)만 사용하여 여러 장치를 연결할 수 있음.
* 주로 온도 센서, RTC(Real-Time Clock), LCD 디스플레이 등에서 사용.

**SPI (Serial Peripheral Interface)**

![spi](https://github.com/user-attachments/assets/ae3c5da0-f339-40bf-bfbc-7df1b1ced651)

* SPI는 마스터-슬레이브 방식의 동기식 통신 프로토콜로, 매우 빠른 데이터 전송이 가능.
* 4개의 주요 핀을 사용하며, 각각의 슬레이브 장치는 CS(Chip Select) 핀을 통해 선택.
    * MOSI (Master Out Slave In): 마스터에서 슬레이브로 데이터 전송
    * MISO (Master In Slave Out): 슬레이브에서 마스터로 데이터 전송
    * SCK (Serial Clock): 마스터가 제공하는 클럭 신호
    * CS (Chip Select): 슬레이브 장치를 선택
* 고해상도 디스플레이, SD 카드, DAC(디지털-아날로그 변환기) 등에 주로 사용.

**UART (Universal Asynchronous Receiver-Transmitter)**
* UART는 비동기식 직렬 통신 프로토콜.
* 1:1 통신을 지원하며 마스터-슬레이브 구조가 없음.
* TX(전송), RX(수신) 두 개의 핀만 사용하여 통신하며, 시리얼 콘솔, GPS 모듈, 블루투스 모듈 등에 활용.

### 3. PCIe(Peripheral Component Interconnect Express)
* 고속 데이터 전송을 위한 직렬 통신 인터페이스.
* 컴퓨터와 외부 하드웨어 장치 간의 연결을 가능하게 함.
**특징**
* 고속 데이터 전송
    * PCIe는 다른 인터페이스(예: PCI 또는 AGP)보다 훨씬 빠른 데이터 전송 속도를 제공.
    * 데이터 전송 속도는 버스의 세대와 레인 수에 따라 다름.
* 직렬 통신
    * PCIe는 병렬 방식이 아닌 직렬 통신 방식을 사용하여 데이터 전송 중 발생할 수 있는 전기적 간섭을 최소화.
* 확장성
    * PCIe 슬롯은 x1, x4, x8, x16 등 다양한 레인 구성을 지원하여 다양한 장치와 연결할 수 있음.
* 호환성
    * 이전 세대의 PCIe 장치와도 호환성이 뛰어나, 오래된 장치도 최신 마더보드에서 사용할 수 있음.

***

### Raspberry Pi 실습

1. 라즈베리파이 연결 후 Programming -> `Thonny` 실행

![1002-1](https://github.com/user-attachments/assets/3f7c1134-8887-486b-bc53-3b8b6910c864)

2. Thonny 실행 후 `회로 구성` -> ` 코드 입력` -> `Run`  -> 결과 확인

![1002-3](https://github.com/user-attachments/assets/b33a183d-543d-43ac-ad06-32e859f3b2d8)


![1002-2](https://github.com/user-attachments/assets/fd3305fc-d9de-438b-9147-61bd8cf0c130)

결과

https://github.com/user-attachments/assets/4ed19847-9f42-470c-a187-e233e9182cf7



***


### 실습2-풀업(Pull-up) 

* 플로팅(floating)현상
    * 저항을 사용하지 않아서 신호가 0(LOW)와 1(HIGH) 사이에 애매한 위치에 떠 있어 발생하는 현상.
    * 플로팅 현상을 없애기 위해 풀업 저항 또는 풀다운 저항을 사용해야함.

* 풀업 저항
    * 저항을 전원쪽에 붙여줘서 플로팅 현상을 해결하는 방법.

![1002-4](https://github.com/user-attachments/assets/139662e7-a40c-4785-8c29-d6b79e0aab16)

* 스위치가 열려(off)있을 때
    * 전류의 방향 : 전원 → IO핀
    * IO 핀의 값 : HIGH(1)
* 스위치가 닫혀(on)있을 때
    * 전류의 방향 : SWITCH 그라운드 쪽으로.
    * IO핀의 값 : LOW(0)$

**회로 구성**

![KakaoTalk_20241002_204624094](https://github.com/user-attachments/assets/0a11b5d5-b1bb-4533-afe0-9da271bd4afd)


**소스 코드 작성**

![1002-5](https://github.com/user-attachments/assets/206752e4-e58e-4ee7-93b0-ceb49c84a040)


https://github.com/user-attachments/assets/ade26e97-8feb-4dd6-b5a6-6142f1eb1680



### 실습3 - 풀다운 (Pull-down)
* 풀다운 저항
    * 저항을 그라운드쪽에 붙여줘서 플로팅 현상을 해결하는 방법.

![화면 캡처 2024-10-02 214044](https://github.com/user-attachments/assets/475249f3-c275-4a54-b503-69e45d7f9747)


* 스위치가 열려(off) 있을 때
    * 전류 방향 : IO핀 → 그라운드
    * INPUT의 값 : LOW(0)
* 스위치가 닫혀(on) 있을 때
    * 전류 방향 : 전원 → IO핀
    * INPUT의 값 : HIGH(1)

**회로 구성**

![1002-6](https://github.com/user-attachments/assets/4bc21321-41dc-4fcb-8f77-296dda023610)


**소스코드 작성**

![1002-6-1](https://github.com/user-attachments/assets/e2754629-d9c1-41ed-8466-b21679df3f73)


https://github.com/user-attachments/assets/4aac9f24-ade9-4629-bac8-ab92f1de00b6

