### MagicMirror2 

### 1. MagicMirror2 설치

1-1. 터미널에서 Node.js 설치 스크립트 실행
```
curl -sL https://deb.nodesource.com/setup_14.x | sudo -E bash -
```

1-2. Node.js 설치
```
sudo apt install -y nodejs
```
1-3. MagicMirror 저장소 복제
```
git clone https://github.com/MichMich/MagicMirror
```
1-4. MagicMirror 디렉토리로 이동
```
cd MagicMirror/
```
1-5. 의존성 설치
```
npm install
```
1-6. 설정 파일 복사
```
cp config/config.js.sample config/config.js
```
1-7. MagicMirror 실행
```
npm run start
```
### 결과화면 

![image](https://github.com/user-attachments/assets/bd89a239-8837-465a-932b-777255f260af)

***

### 2. 자동실행 설정

2-1. PM2 설치
```
sudo npm install -g pm2
```
2-2. PM2 시작 스크립트 생성
```
pm2 startup
```
2-3. 출력된 명령어를 복사하여 실행

2-4. 홈 디렉토리로 이동
```
cd ~
```
2-5. 실행 스크립트 생성
```
sudo nano mm.sh
```
2-6. 다음 내용 붙여넣기
```
cd ~/MagicMirror
DISPLAY=:0 npm start
```
붙여넣고 Ctrl+X, Y, Enter로 저장 및 종료

2-7. 스크립트에 실행 권한 부여
```
sudo chmod +x mm.sh
```
2-8. PM2로 스크립트 실행
```
pm2 start mm.sh
```
### 2-9. 자동실행 설정
* 자동실행 중지: pm2 stop mm
* 자동실행 재시작: pm2 restart mm




















