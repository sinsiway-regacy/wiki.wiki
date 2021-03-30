### Sample Code

```java
@Service
public class DataStudioService {
	
	@Autowired
	MonitorService monitorService;
	
	public MonitorDto getRealtimeMonitor(String diskName, String networkName) throws SigarException {
		String pid = ManagementFactory.getRuntimeMXBean().getName().split("@")[0];
		Sigar sigar = new Sigar();
		
		MonitorDto result = new MonitorDto();
		result.setCpu(monitorService.getCpuData(sigar, pid));
		result.setMemory(monitorService.getMemoryData(sigar, pid));
		result.setDisk(monitorService.getDiskData(sigar, diskName));
		result.setNetwork(monitorService.getNetworkData(sigar, networkName));
		result.setSession(monitorService.getSessionData());
		result.setLogdb(monitorService.getLogDbData(sigar));
		return result;
	}
}
```
```java
@Service
public class MonitorService{
	private static final Logger logger = LoggerFactory.getLogger(MonitorService.class);
	
	@Autowired
	DataStudioDao dsDao;
	
	public MonitorDto.cpu getCpuData(Sigar sigar, String pid) throws SigarException {
		MonitorDto.cpu data = new MonitorDto.cpu();
		CpuPerc cpu = sigar.getCpuPerc();
		...
		...
                ...
		return data;
	}
}
```

### 작성시 유의 사항
1. Controller와 동일한 prefix를 가진 서비스는 독립된 모듈 서비스를 여러개 묶어 실행 하게 해주는 역할만 수행한다.
2. Service 메소드가 받는 파라미터는 Controller와 종속되지 않도록 한다.  
   ※ Servlet 관련 파라미터는 Service에 넘겨주지 않는다.
3. Exception은 메소드에 throws 하거나, try catch, if등에서 throw 한다.  
   ※ Object로 넘겨서 컨트롤러까지 끌고가서 처리하는게 아닌, 해당 부분에서 바로 throw하여 [통합 예외 처리](Exception#통합-예외-처리) 되도록한다.