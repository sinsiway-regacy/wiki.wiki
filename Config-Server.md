### window 개발환경 셋팅

    1. '설치파일' 폴더 안에 rabbitmq 설치파일 실행 및 압축파일(elasticsearch, logstash, kibana) 압축해제
<img src="https://user-images.githubusercontent.com/65210145/123022815-4f9aa700-d411-11eb-917d-b3a868ca768f.gif" width="95%" height="65%" >

    2. 'http://localhost:15672/' 접속하여 guest/guest 로 입력하여 로그인
    3. 로그인 후 최초 매인화면 하단에 'Import definitions' 클릭하여 '설치파일' 폴더에 'rabbit_DESKTOP-G79566G_2021-6-18.json' 
       파일을 선택하여 'Upload broker definitions' 버튼 클릭
    4. config-server를 기동 후 각 서비스를 기동하여 환경설정 정보를 정상적으로 가져오는지 확인

### config 파일변경
<img src="https://user-images.githubusercontent.com/65210145/122724413-ddaa4c80-d2ae-11eb-9501-b34d1fd77f2c.gif" width="85%" height="60%" >

    1. github에 접속하여 'sinsiway/cloud' Repositories 선택
    2. config 파일안에 {applicationName}-{profile}.yml 생성 및 내용작성
       applicationName(사이트) 예시: studio, studioNH, studioLG
       profile 예시: local, dev, staging, product
<img src="https://user-images.githubusercontent.com/65210145/122728570-3ed41f00-d2b3-11eb-917a-3774aa1eb66a.gif">

    3. 각 서비스 yml파일 config-server 설정정보 수정
       spring.cloud.config.name : {applicationName}
       spring.cloud.config.profile : {profile}

