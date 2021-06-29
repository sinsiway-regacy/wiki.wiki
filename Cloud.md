## Flow Diagram
![flow](https://github.com/sinsiway/wiki/blob/main/web_framework/Images/flow.png)


## Cloud MSA Framework
### Config Server - Spring Cloud Config
![config-server](https://github.com/sinsiway/wiki/blob/main/web_framework/Images/config-server.png)
```
환경변수를 외부화(Git) 시켜 각 마이크로 서비스가 구동될때 해당 서버에서 설정 내용을 내려받아 초기화.  
개발/테스트 환경 그리고 운영 환경에서까지 모든 환경 구성을 간편하게 관리 가능.  
설정을 위한 별도의 서버를 구성하기 때문에 실행 중인 애플리케이션이 서버에서 설정 정보를 받아와 갱신.  
빌드와 배포가 필요 없는 구조
```

### Message Broker - RabbitMQ
![cloud-bus](https://github.com/sinsiway/wiki/blob/main/web_framework/Images/rabbitmq.png){: width="100" height="100"}
```
앞서 설정한 config server는 모든 클라이언트에 /actuator/refresh 와 같은 엔드 포인트를 호출하는 단점이 있음.  
MSA 환경에서 연결된 모든 모듈 서비스들에 대한 정보를 한번에 갱신할 수 도있도록 하는 메시지 브로커.  
또한, 로깅 부분에서도 메시지 큐를 이용하여 ELK와 커뮤니케이션을 담당.(로깅 프레임워크 에서 보안 설명)
```

### Service Discovery - Eureka
![eureka-server](https://github.com/sinsiway/wiki/blob/main/web_framework/Images/eureka.png)
```
MSA 구조에서 서비스들은 동적으로 확장/축소를 반복하기 때문에 인스턴스의 상태를 동적으로 관리하는 서버가 필요.  
Eureka 서버는 받은 정보를 가지고 일정 간격으로 상태를 체크, 해당 인스턴스를 관리.  
서비스를 수평 확장할 때 물리적 정보(IP, port)에 대해 신경 쓸 필요가 없어짐.
```

### Client side Load Balancer – Ribbon
![ribbon](https://github.com/sinsiway/wiki/blob/main/web_framework/Images/ribbon.png)
```
여기서 클라이언트의 의미는 PC나 모바일 단말기가 아닌 MSA에서 다른 서비스를 호출하는 클라이언트 서비스를 뜻함.  
클라이언트 서비스는 부하 분산 알고리즘에 따라 서버 목록 중 하나를 선택하여 호출.  
이때 서버 목록은 정적 리스트를 사용하면 되지만 앞에서 설명한 Eureka와 연동할 경우에는 동적 리스트도 가능.  

※ **로드 밸런싱 알고리즘**
- 순서대로 선택하는 Simple round robin  
- 서버의 응답 시간에 따라 선택하는 Weighted response time  
- 3회 연속 호출 실패 시 30초 동안 목록에서 제외시키는 Availability filtering 등
```

### API Gateway - Spring Cloud Gateway
![gateway](https://github.com/sinsiway/wiki/blob/main/web_framework/Images/gateway.png)
```
유입되는 모든 요청/응답이 통하기 때문에 인증/보안을 적용 용이함.
URI에 따라 서비스 엔드포인트를 다르게 가져가는 동적 라우팅이 가능. 
ex) 도메인 변경없이 레거시 시스템을 신규 시스템으로 점진적으로 교체해 나가는 작업이 수월함.
모든 트래픽이 통하기 때문에 모니터링 시스템 구성이 단순해짐.
동적 라우팅이 가능하므로 신규 스팩을 서비스 일부에만 적용하거나 트래픽을 점진적으로 늘려나가는 테스트를 수행이 수월함.
```

### Integrated Session - Spring Session Data Redis
![redis](https://github.com/sinsiway/wiki/blob/main/web_framework/Images/redis.png)
```
MSA 환경에서 모듈 서비스들의 세션을 통합 관리 해주는 인 메모리 Data store.  
Spring Session 과 연동 되어 동일 환경의 모듈 서비스들의 세션을 동일 세션으로 인식하게함.  
클러스터링 기능 포함.
```

### Centralized logging - ELK(Elastic Search, Logstash, Kibana)
![elk](https://github.com/sinsiway/wiki/blob/main/web_framework/Images/elk.png)
```
**E (Elastic Search)**
분산형 RESTful 검색 및 분석 엔진.  
정형, 비정형, 위치정보, 메트릭 등 원하는 방법으로 다양한 유형의 검색을 수행하고 결합 가능.
표준 RESTful API와 JSON을 사용.

**L (Logstash)**
오픈소스 서버측 데이터 처리 파이프라인.
다양한 소스에서 동시에 데이터를 수집하고 변환하여 자주 사용하는 Stash 보관소로 송신.

**K (Kibana)**
데이터를 시각적으로 탐색하고 실시간으로 분석.
```

### Reference
https://www.s-core.co.kr/insight/view/spring-cloud-netflix%EB%A1%9C-%EC%95%8C%EC%95%84%EB%B3%B4%EB%8A%94-microservices-architecture-msa%EC%99%80-%EB%84%B7%ED%94%8C%EB%A6%AD%EC%8A%A4/ [인사이트]
https://spring.io/cloud [Spring Cloud]
https://twofootdog.tistory.com/64 [두발로걷는개의 발자국] 
https://madplay.github.io/post/spring-cloud-bus-example [오늘도 MadPlay!]  
https://heowc.tistory.com/49 [허원철의 개발 블로그]  

## Petra Studio Module Service
### plugin-server(front-end, common) - UI 플러그인 관리
```
internal
	petra-grid
	petra-modal
	...
external
	jquery
	....
```

### studio-ui(front-end, web resource) - 화면 관련 리소스 
```
css
fonts
images
js
views
```

### studio-editor(back-end) - SQL 편집기 관련
```
jdbc driver
	read
	upload
	delete

connection
	connect
	disconnect
	ping
	test
	
object(navigation)
	get
		Schema
		Table
		View
		Synonym
		Sequence
		Procedure
		Package
		Function
		Trigger
		Dblink
		Job
		Java
		Table column
		View column
		Synonym column
		Index
		Partition
		data
		
		Collection
		User
		Db
		
	auto script
		Select
		Insert
		Update
		Delete
		create
		
	edit data
	template
execute
	sql
	sql plan
	
transaction
	start
	stop
	commit
	rollback
	used
	
auto complete
	schema
	table
	column
```

### studio-dbms(back-end) - DBMS 접속 관리
```
create
read
update
delete
사용자/조직/dbms별 접근 관리
```

### studio-user(back-end) - 사용자/조직
```
user
	create
	read
	update
		password
		asign admin 
		active
		notify update
	
	delete
	
org
	create
	read
	update
	Delete
	
import(excel)
export(excel)
```

### studio-proxy(back-end) - Proxy API
```
create
read
update
delete
call api
```

### studio-job(back-end) - 작업 스케줄
```
create
read
update
delete
start
end
```

### studio-monitor(back-end) - 모니터링
```
was 
	cpu
	memory
	disk
	network
	//session
	//logdb
```

### studio-cipher(back-end) - 암/복호화, 키발급 관련
```
getKey
encrypt
decrypt
```

### studio-etc(back-end) - 기타 미 분류 항목
logging
	sql
	admin
	policy
	//schedule
	
session
	timeout
	
shared-sql
	create
	read
	update
        delete
```

### studio-report(back-end) - 보고서, 공통 프로젝트로 전환 예정
```
preview
download
```
