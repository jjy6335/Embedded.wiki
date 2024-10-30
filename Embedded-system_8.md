### DHT11-라즈베리파이 4 Node-RED & Maria DB 연동

### MariaDB Server 설치

`sudo apt-get install mariadb-server`

![8](https://github.com/user-attachments/assets/d81edc75-d2b0-481d-9d50-73a7bccaedc5)

`sudo service mysql start`

`sudo service mysql status`

### MySQL 로그인 & 데이터베이스 생성
`sudo mysql -u root -p`

![9](https://github.com/user-attachments/assets/b7655503-dcb9-44f5-a6e2-f2634fb37196)



### 사용자 생성 및 권한 설정
![10](https://github.com/user-attachments/assets/bd29f30b-2e97-460f-bf1b-6b2604b68912)


### Node-RED MySQL 노드 설정

`npm install node-red-node-mysql`

![11](https://github.com/user-attachments/assets/74199505-8e09-4786-8462-cbdcf8bb2244)

### 노드 확인

![image](https://github.com/user-attachments/assets/6b412c1f-0f5a-4412-9df1-a14941e55e28)

### 데이터베이스 연결 설정
![image](https://github.com/user-attachments/assets/9a516823-5a53-4911-8df5-16d374f403da)

