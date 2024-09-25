###  Raspberry pi 접속 환경 구축
### 1. 핫스팟 설정
* 모바일 핫스팟을 활성화시켜 보드와 컴퓨터를 무선으로 연결
* 핫스팟 밴드는 2.4GHz, 이름과 암호를 설정해 놓은 SD카드를 설치해서 전원을 연결

![핫스팟](https://github.com/user-attachments/assets/41349265-89bd-4ca6-b197-19627a3ba0c8)

### Putty
핫스팟 설정이 완료-> 해당 장치의 IP주소를 복사

![푸티1](https://github.com/user-attachments/assets/3881248c-7d7c-44a0-8044-783bcad60e89)


id -> `pi`, password -> `raspberry` 입력

![pi,rasberry](https://github.com/user-attachments/assets/36622f07-bb75-4e3d-90cc-dfab797795a6)

`sudo raspi-config` 입력

![sudo](https://github.com/user-attachments/assets/df4f80c1-6e93-4cde-9963-05bb22896cbe)

3. Interface Options -> enter

![3](https://github.com/user-attachments/assets/bbf085ba-f9f9-4aef-9cd4-c492bf9ffcf1)

VNC -> enter

![33](https://github.com/user-attachments/assets/0c38e84a-e8e5-46a5-ac8e-812c9cd82219)

Yes -> enter

![y](https://github.com/user-attachments/assets/34b81ed1-55a0-4392-8f7c-9079239276e6)

### VNC 사용
사이트에 들어가 뷰어를 다운로드

![v ](https://github.com/user-attachments/assets/75f391b3-3b08-44f3-a44a-404178ddb8e4)

좌측 상단의 File -> New Connection 클릭

![파일](https://github.com/user-attachments/assets/719e1b88-f050-4156-9694-c5ff95bea7db)

 Raspberry pi IP 연결 주소를 입력 -> OK 버튼

![5](https://github.com/user-attachments/assets/2f698ac0-7693-4b88-a97d-1c387ac37246)


로그인 창에서 
id-> `pi` 
password -> `raspberry` 입력

![7](https://github.com/user-attachments/assets/7644f46f-d386-4d17-8838-6191e16eb60f)


![8](https://github.com/user-attachments/assets/8693982a-5fde-4a25-b366-080d85110721)



