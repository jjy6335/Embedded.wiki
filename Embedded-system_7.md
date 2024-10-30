### DHT11 - Raspberry Pi 4 + Node-RED

### DHT11 
* DHT11- 간단하고 저렴한 디지털 온습도 센서, 온도와 습도를 측정하는 데  사용
    * 온도 측정 범위: 0–50°C (정확도 ±2°C)
    * 습도 측정 범위: 20–80% RH (정확도 ±5% RH)
    * 데이터 전송 주기: 최소 1초 간격
* 통신 프로토콜- 단일 와이어 디지털 통신으로, 하나의 데이터 핀으로 라즈베리파이와 연결 가능

### DHT11 작동 원리
* 내부에 습도와 온도를 측정하는 센서를 포함
* 습도 센서: 저항의 변화를 통해 상대 습도를 측정 
* 온도 센서: NTC(저항이 온도에 따라 변하는 소자)를 사용하여 온도를 측정

* 데이터 형식- DHT11은 수집한 데이터를 40비트 패킷으로 전송
    * 패킷-습도 16비트, 온도 16비트, 체크섬 8비트로 구성
    * Node-RED는 이러한 데이터를 처리하여 실시간으로 대시보드에 출력

###  Raspberry Pi와 Node-RED에서 DHT11 설정
**DHT 센서 라이브러리 설치**

`sudo npm install --unsafe-perm -g node-dht-sensor`

`sudo npm install --unsafe-perm -g node-red-contrib-dht-sensor`

**대시보드 노드 설치**
`node-red-dashboard`

![image](https://github.com/user-attachments/assets/2fa74a72-b57a-4f16-997c-0e81b4d6fe11)


![7](https://github.com/user-attachments/assets/bae860f7-838d-47bc-bec6-8373d9d4a747)


![image](https://github.com/user-attachments/assets/d6f06a01-d4b5-4dff-8f31-a18a6fb140f0)
