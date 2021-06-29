### 테스트
<img src="https://user-images.githubusercontent.com/65210145/123739532-c0463580-d8e1-11eb-9f48-da124b4a204a.gif" width="85%" height="60%" >

    1. STS에서 config-server -> 각 마이크로 서비스 순서로 기동
<img src="https://user-images.githubusercontent.com/65210145/123740700-d2c16e80-d8e3-11eb-9224-cab369f413a6.gif" width="85%" height="60%" >

    2. 코드에서 불러올 설정정보 확인
    3. github에 접속하여 'sinsiway/cloud-config' Repositories 안에 해당하는 yml파일 안에 설정정보 확인
    4. 'http://localhost:8080/petra/template/ui/login'로 접속하여 데이터 확인
### config 내용수정
<img src="https://user-images.githubusercontent.com/65210145/123740729-de149a00-d8e3-11eb-9248-3bd88f2385cb.gif" width="85%" height="60%" >

    1. github에 접속하여 'sinsiway/cloud-config' Repositories 안에 변경할 yml파일 클릭 후 수정
    2. cmd 창에서 'curl -X POST http://localhost:8080/actuator/busrefresh' 호출
    3. STS에서 마이크로 서비스 로그 확인
    4. 'http://localhost:8080/petra/template/ui/login'로 재접속하여 변경데이터 확인
### config 파일변경
<img src="https://user-images.githubusercontent.com/65210145/122724413-ddaa4c80-d2ae-11eb-9501-b34d1fd77f2c.gif" width="85%" height="60%" >

    1. github에 접속하여 'sinsiway/cloud-config' Repositories 선택
    2. config 파일안에 {applicationName}-{profile}.yml 생성 및 내용작성
       applicationName(사이트) 예시: studio, studioNH, studioLG
       profile 예시: local, dev, staging, product
<img src="https://user-images.githubusercontent.com/65210145/122728570-3ed41f00-d2b3-11eb-917a-3774aa1eb66a.gif">

    3. 각 서비스 yml파일 config-server 설정정보 수정
       spring.cloud.config.name : {applicationName}
       spring.cloud.config.profile : {profile}
### config-server port 변경
<img src="https://user-images.githubusercontent.com/65210145/123251721-7dbddb00-d526-11eb-9047-ada223dba372.gif" width="95%" height="65%" >

    1. config-server 포트변경시 config-server application.yml파일에 spring.port 수정
    2. config-server에서 변경한 포트로 각 마이크로 서비스 application.yml 파일 수정
