### 3. 날씨 정보와 한글 설정하기

1. 먼저 `https://openweathermap.org/` -> 가입

2. 가입된 계정으로 로그인 후 계정 -> `My API Keys`

![image](https://github.com/user-attachments/assets/3bc09814-3229-4363-9e4b-c62f90e9e915)

 -> API Key 복사

![image](https://github.com/user-attachments/assets/dbce23fb-cec4-4a2c-9d44-1c21f31c6062)


3. 지역 loacation, ID 값  - `1835553  / Suwon`

4. 터미널에서 설정 파일 열기

``` 
geany MagicMirror/config/config.js 
```


5. [config.js](https://drive.google.com/file/d/1sC5OhlHUg6ft6manzTRRZR6nrnW6Unxn/view?pli=1) 내용을 복사하여 붙여넣기

6.` cd MagicMirror` 입력 후 `npm start`로 실행 확인

결과화면 

![image](https://github.com/user-attachments/assets/d73eda96-ab4d-4976-9a29-774d6c10f16b)

* 문제 1) 한글이 깨짐
해결 방법

![image](https://github.com/user-attachments/assets/d16fc7ab-f592-4331-94d6-e51c03a8e83f)

* 문제 2) 날씨 정보 오류

![image](https://github.com/user-attachments/assets/b7ea3ad6-acd5-4c4f-aa44-afa881146ea7)

*  코드 추가 작성 -> ` apiVersion: "2.5",` 

***

### 4. 구글 캘린더 연동

4-1. 크롬에서 Google 캘린더 열기

4-2.왼쪽 '내 캘린더' 아래 `캘린더 설정` 열기

4-3.'비공개 주소' 복사

![image](https://github.com/user-attachments/assets/71cc8690-8846-4828-af2b-d5dc49f883e1)


4-4.라즈베리파이 터미널에서 설정 파일 열기
```
geany MagicMirror/config/config.js
```

4-5.calendar 부분에서 header를 ‘`원하는 이름`’으로 수정
4-6.url에 복사한 캘린더 주소 붙여넣기

***

### 5. 달력 추가

5-1. 모듈 디렉토리로 이동
```
cd ~/MagicMirror/modules
```
5-2. 월간 달력 모듈 복제
```
git clone https://github.com/PalatinCoder/MMM-MonthCalendar.git
```
5-3. 모듈 디렉토리로 이동
```
cd MMM-MonthCalendar
```
5-4. 의존성 설치
```
npm install
```
5-5. 홈 디렉토리로 이동
```
cd ~
```
5-6. 설정 파일 열기
```
geany MagicMirror/config/config.js
```
5-7. calendar 모듈 바로 위에 다음 내용 추가

![image](https://github.com/user-attachments/assets/8a2297ec-2fff-4494-9595-e3275c37b0f2)


```
{
    module: 'MMM-MonthCalendar',
    position: "top_left",
    header: "",
    config: {
        updateDelay: 60,
        showAdjacentMonths: true
    }
},
```
### 결과화면

![image](https://github.com/user-attachments/assets/e80fdb25-ee37-4f72-9d16-77d11964b97a)
