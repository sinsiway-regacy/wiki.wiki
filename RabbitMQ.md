### 설치
<img src="https://user-images.githubusercontent.com/65210145/123616868-a9500680-d841-11eb-9e09-2d069df72895.gif" width="95%" height="65%" >

    1. 'cloud/download'경로로 이동하여 'otp_win64_24.0' 파일을 작업할 경로에 압축해제
    2. 압축을 해제한 경로로 이동후 'otp_win64_24.0.exe' 파일을 실행
<img src="https://user-images.githubusercontent.com/65210145/123619726-6e030700-d844-11eb-9613-27305dd24fb0.gif" width="95%" height="65%" >

    3. 고급 시스템 설정으로 이동하여 환경 변수가 설치 폴더를 제대로 지정하는지 확인 및 설정
       변수이름 : ERLANG_HOME, 변수 값 : otp_win64_24.0 설치경로(ex=> C:\Program Files\erl-24.0 )  
<img src="https://user-images.githubusercontent.com/65210145/123250876-8a8dff00-d525-11eb-8e74-1195bbefd320.gif" width="95%" height="65%" >

    4. 'cloud/download'경로로 이동하여 'rabbitmq-server-3.8.16.exe' 설치
<img src="https://user-images.githubusercontent.com/65210145/123720670-9b40cb00-d8bf-11eb-9b52-abc4f664b9f1.gif" width="95%" height="65%" >

    5. 시작 - RabbitMQ Server - Command Prompt (sbin dir) 실행
    6. console창에 'rabbitmq-plugins enable rabbitmq_management' 입력
    7. 하기명령어를 순차적으로 입력하여 정상적으로 설치되었는지 확인
       rabbitmq-service.bat stop
       rabbitmq-service.bat install
       rabbitmq-service.bat start
<img src="https://user-images.githubusercontent.com/65210145/123250956-9ed1fc00-d525-11eb-8893-5ef978661f9b.gif" width="95%" height="65%" >

    8. 'http://localhost:15672/' 접속하여 guest/guest 로 입력하여 로그인
    9. 기존 셋팅정보를 가져오기위해 매인화면 하단에 'Import definitions' 클릭하여 'cloud/ELK/template' 경로에 
       'rabbit_DESKTOP-G79566G_2021-6-18.json'파일(파일이름은 상시 변경될수 있음)을 선택하여 'Upload broker definitions' 버튼 클릭
   10. Exchanges, Queues, Admin 탭에서 기존 설정 정보가 맞는지 확인