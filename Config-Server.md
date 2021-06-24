### window 개발환경 셋팅
<img src="https://user-images.githubusercontent.com/65210145/123250876-8a8dff00-d525-11eb-8e74-1195bbefd320.gif" width="95%" height="65%" >

    1. 'cloud/download'경로로 이동하여 'rabbitmq-server-3.8.16.exe' 설치
<img src="https://user-images.githubusercontent.com/65210145/123250956-9ed1fc00-d525-11eb-8893-5ef978661f9b.gif" width="95%" height="65%" >

    2. 'http://localhost:15672/' 접속하여 guest/guest 로 입력하여 로그인
    3. 기존 셋팅정보를 가져오기위해 매인화면 하단에 'Import definitions' 클릭하여 'cloud/ELK/template' 경로에 
       'rabbit_DESKTOP-G79566G_2021-6-18.json'파일(파일이름은 상시 변경될수 있음)을 선택하여 'Upload broker definitions' 버튼 클릭
    4. Exchanges, Queues, Admin 탭에서 기존 설정 정보가 맞는지 확인
### config-server port 변경
<img src="https://user-images.githubusercontent.com/65210145/123251721-7dbddb00-d526-11eb-9047-ada223dba372.gif" width="95%" height="65%" >

    1. config-server 포트변경시 config-server application.yml파일에 spring.port 수정
    2. config-server에서 변경한 포트로 각 마이크로 서비스 application.yml 파일 수정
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

