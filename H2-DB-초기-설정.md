# H2 설치 파일을 다운로드 받습니다.
https://www.h2database.com/html/main.html

!["모든 플랫폼" 버전으로 다운받도록 합니다.](https://user-images.githubusercontent.com/4157497/80190785-cabace80-864f-11ea-9428-6bfb1a1961ad.png)

모든 플랫폼 버전으로 다운 받고, 다운로드 받는 버전을 잘 기록하도록 합시다.

해당 버전은: 1.4.200

<br/>


# H2 서버모드 실행하기
`/h2/bin/h2.sh` 또는 `/h2/bin/h2.bat`를 실행합니다!

![자동으로 브라우저에 뜸](https://user-images.githubusercontent.com/4157497/80190900-ed4ce780-864f-11ea-8ba3-8e6dfa85b881.png)

자동으로 브라우져에 콘솔이 실행됩니다.

<br/>


# H2 데이터베이스 생성하기

JDBC URL에 `jdbc:h2:~/christoper2` 입력하고
저같이 습관적으로 "연결 시험" 누르면 아래와 같은 에러가 발생합니다.

![에러남, 멘붕, 삽질시작](https://user-images.githubusercontent.com/4157497/80190937-fc339a00-864f-11ea-971c-e2346a7968db.png)

하지만, 이것은 데이터베이스를 만들지 않았기 때문에 발생하는 에러에요.
그냥 심플하게 "연결" 누르시면 자동으로 만들어짐.

<br/>

# H2 서버 모드 JDBC URL
위에서 데이터베이스 생성한 이후에는 JDBC URL을 아래와 같이 입력합니다.

`jdbc:h2:tcp://localhost/~/christoper2`

<br/>


# H2 Gradle Driver 설정
`compile "com.h2database:h2:1.4.200"`

h2드라이브 버전과 다운로드 받은 실행 파일 버전이 동일해야합니다!

<br/>
