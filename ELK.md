### window 개발환경 셋팅

    1. '설치파일' 폴더 안에 rabbitmq 설치파일 실행 및 압축파일(elasticsearch, logstash, kibana) 압축해제
<img src="https://user-images.githubusercontent.com/65210145/123023409-4958fa80-d412-11eb-86ae-1c8536c86bb7.gif" width="95%" height="65%" >

    2. 'http://localhost:15672/' 접속하여 guest/guest 로 입력하여 로그인
    3. 로그인 후 최초 매인화면 하단에 'Import definitions' 클릭하여 '설치파일' 폴더에 
       'rabbit_DESKTOP-G79566G_2021-6-18.json' 파일을 선택하여 'Upload broker definitions' 버튼 클릭
<img src="https://user-images.githubusercontent.com/65210145/123023569-90df8680-d412-11eb-9de2-2b29c5b3882a.gif" width="95%" height="65%" >

    4. logstash 압축파일을 해제한 위치로 이동하여 'config' 폴더안에 기존 'logstash.yml', 'pipelines.yml' 파일을 백업한뒤 
       '설정파일/logstash' 폴더안에 파일들(logstash.conf, logstash.yml, pipelines.yml)을 'config' 폴더로 전체 이동
<img src="https://user-images.githubusercontent.com/65210145/123023644-b3719f80-d412-11eb-924d-d53915ee44af.gif" width="95%" height="65%" >

    4. 'pipelines.yml' 파일을 열어 'path.config' 부분에 'logstash.conf' 파일의 실제 경로로 수정
<img src="https://user-images.githubusercontent.com/65210145/123023692-cbe1ba00-d412-11eb-81a5-3487cf8de5f1.gif" width="95%" height="65%" >

    6. elasticsearch 압축파일을 해제한 위치로 이동하여 'config' 폴더안에 'elasticsearch.yml' 파일을 열어 하단부분에 하기설정 추가
       http.cors.enabled: true
       http.cors.allow-origin: /https?:\/\/localhost(:[0-9]+)?/
    7. 각 배치파일(logstash/bin/logstash.bat, elasticsearch/bin/elasticsearch.bat, kibana/bin/kibana.bat)을 실행
    8. 'http://localhost:9200/', 'http://localhost:5601/' 접속 및 기능테스트를 통해 정상적으로 실행되었는지 확인


