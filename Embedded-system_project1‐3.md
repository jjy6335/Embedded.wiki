### 1. 미세먼지 모듈

1-1 도시 이름 검색

* https://aqicn.org/search 에 방문하여 도시 이름 검색.

* URL에서 city/ 뒤의 주소를 복사하여 저장.

### 2. 미세먼지 모듈 설치
2-1. 터미널에서
``` 
 cd ~/MagicMirror/modules
``` 
2-2. 
``` 
git clone https://github.com/CFenner/MMM-AirQuality
``` 
2-3. 
``` 
cd MMM-AirQuality
``` 
2-4.  설치
``` 
npm install
``` 
2-5.  홈화면으로 이동
``` 
cd ~  
``` 
2-5. 코드 수정
``` 
geany MagicMirror/config/config.js
``` 
2-6. 97번째 줄을 비우고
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
