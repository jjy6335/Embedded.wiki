### 1. 나만의 뉴스 RSS 주소 만들기

 1-1. [구글 알리미](https://www.google.co.kr/alerts) --> 접속

![image](https://github.com/user-attachments/assets/d21d3fac-825f-40f1-bc95-4d8a349953b2)


 1-2. 검색창에 원하는 검색어 입력 후 --> 옵션 더보기

 1-3. 수신 위치를 `RSS 피드`로 설정

![image](https://github.com/user-attachments/assets/d68807f7-b44b-41e5-a1b0-8e20da368414)

 1-4. 부채모양 오른클릭 --> `링크 복사`

![image](https://github.com/user-attachments/assets/cb8db75a-1f1f-4344-97db-444cb047f233)


 1-5. 터미널에서 
``` 
geany MagicMirror/config/config.js
``` 
 1-6. newsfeed 의 title, url 추가

![image](https://github.com/user-attachments/assets/0887c51f-d7cc-4ccd-9b7c-8f67d509d128)

 1-7. 여러개를 쓰고싶으면 {} 로 구분


### 2. 미세먼지 모듈

2-1 도시 이름 검색

* https://aqicn.org/search 에 방문하여 도시 이름 검색.

* URL에서 city/ 뒤의 주소를 복사하여 저장.

### 결과화면

![image](https://github.com/user-attachments/assets/399a062e-dd0a-4ae9-8747-e131096ac4e4)


***

### 3. 미세먼지 모듈 설치
3-1. 터미널에서
``` 
 cd ~/MagicMirror/modules
``` 
3-2. 
``` 
git clone https://github.com/CFenner/MMM-AirQuality
``` 
3-3. 
``` 
cd MMM-AirQuality
``` 
3-4.  설치
``` 
npm install
``` 
3-5.  홈화면으로 이동
``` 
cd ~  
``` 
3-6. 코드 수정
``` 
geany MagicMirror/config/config.js
``` 
3-7. 97번째 줄을 비우고
``` 
 {
  module: 'MMM-AirQuality',
  position: 'top_right',
  config: {
   location: 'korea/gyeonggi/suwon-si',
   lang: "kr"
  }
 },
``` 
### 결과화면

![image](https://github.com/user-attachments/assets/9065afe2-4130-429a-b326-88c6eb4619b9)
