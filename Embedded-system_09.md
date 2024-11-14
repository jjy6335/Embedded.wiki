### 1. Node-RED에서 USB 카메라 사용을 위한 패키지 및 fswebcam 설치
`sudo apt-get install fswebcam`

![image](https://github.com/user-attachments/assets/d81e506d-a2b8-48eb-ab37-e9a1ab3bca42)

### 연결 확인
`v4l2-ctl --list-devices`

![image](https://github.com/user-attachments/assets/6235f8b7-f747-41b0-b4f3-471f35035342)

### 테스트
`fwsebcam -d /dev/video0 test_image.jpg`

![image](https://github.com/user-attachments/assets/7d5cf1c0-4076-4e41-a922-911fa3e723aa)

### 노드 설치 
![image](https://github.com/user-attachments/assets/1103db3e-24cc-4951-a690-8eb98821b022)
![image](https://github.com/user-attachments/assets/14922209-0a85-44e2-ba48-b512bd62fbaf)
![image](https://github.com/user-attachments/assets/e24b2275-0ec1-4ce6-975b-6bd8b6692e22)

### usb 카메라 노드 구성
![image](https://github.com/user-attachments/assets/9403b4db-897a-4f42-8c63-2f0b1c6e8f87)

### image preview 노드 구성
![image](https://github.com/user-attachments/assets/499042cf-4c37-4663-b289-894307e9ed43)

### base64 노드
![image](https://github.com/user-attachments/assets/138e099c-2f60-4c9e-b100-05b0e1068958)

### 주황색 탬플릿 노드
![image](https://github.com/user-attachments/assets/415c3b52-7d13-49a4-b0c3-71678ca18043)

### 파란색 탬플릿 노드
![image](https://github.com/user-attachments/assets/e39e399a-997d-4c33-9a25-9a69a7b7310d)

### 전체 노드 구성도
![image](https://github.com/user-attachments/assets/65549cf2-dc57-4778-b886-a8e53c50a4c3)

추후에 다시 해보겠습니다
![image](https://github.com/user-attachments/assets/27fa272b-8ecb-41b7-844a-f298ac45184a)

### 프로젝트-식물 성장 모니터링
### 프로젝트 목표
* 식물의 성장 과정을 카메라로 주기적으로 촬영하여 기록
* 온도, 습도, 조도를 측정하고, 일정 기준 이상/이하일 때 알림이나 제어 기능 추가
* 웹 대시보드 또는 앱을 통해 실시간으로 데이터를 모니터링

### 필요한 구성 요소
* 라즈베리파이 4
* 카메라 모듈 (라즈베리파이 카메라 모듈 또는 USB 카메라)
* 온습도 센서 (DHT11 또는 DHT22)
* 조도 센서 (광 센서): 식물에게 필요한 빛의 양을 체크하기 위해
* LED 조명 (선택): 부족한 빛을 보충하기 위한 조명
* 물 펌프 (선택): 일정 수준 이하의 습도가 감지되면 물을 주기 위한 자동 물 공급 시스템
* Python (프로그램 작성용) 및 Flask (웹 대시보드 구성)