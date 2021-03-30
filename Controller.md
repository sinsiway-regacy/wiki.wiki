### Sample Code
```java
@Controller
@RequestMapping("/data-studio")
public class DataStudioController {
	@Autowired
	private DataStudioService dsService;
	
	@GetMapping(value = "/monitor", consumes = "application/json;charset=UTF-8", produces = {"application/json;charset=UTF-8", "application/xml;charset=UTF-8"})
	public ResponseEntity<?> getProcCpu(HttpServletRequest request, MonitorDto.requestRealtime requestParam) throws SigarException {
		MonitorDto result = dsService.getRealtimeMonitor(requestParam.getDiskName(), requestParam.getNetworkName());
		return ResponseEntity.status(HttpStatus.OK).body(Converter.convert(request.getHeader("Accept"), result));
	}
}
```

### 작성시 주의 사항
> controller는 서비스 단계의 로직을 구현하지 않고 servlet 관련 사항들만 처리한다.
ex) HttpServletRequest, request의 헤더값 가져오기

> consumes과 produces에는 HTTP 페이지에 정의된 Content-type, Accept 표준값을 사용한다.

> return은 기본적으로 ResponseEntity<?>를 사용한다.

### Mapping Url
> RESTful API 표준을 준수Sample Code
```java
@Controller
@RequestMapping("/data-studio")
public class DataStudioController {
	@Autowired
	private DataStudioService dsService;
	
	@GetMapping(value = "/monitor", consumes = "application/json;charset=UTF-8", produces = {"application/json;charset=UTF-8", "application/xml;charset=UTF-8"})
	public ResponseEntity<?> getProcCpu(HttpServletRequest request, MonitorDto.requestRealtime requestParam) throws SigarException {
		MonitorDto result = dsService.getRealtimeMonitor(requestParam.getDiskName(), requestParam.getNetworkName());
		return ResponseEntity.status(HttpStatus.OK).body(Converter.convert(request.getHeader("Accept"), result));
	}
}
```

### 작성시 주의 사항
> controller는 서비스 단계의 로직을 구현하지 않고 servlet 관련 사항들만 처리한다.
ex) HttpServletRequest, request의 헤더값 가져오기

> consumes과 produces에는 HTTP 페이지에 정의된 Content-type, Accept 표준값을 사용한다.

> return은 기본적으로 ResponseEntity<?>를 사용한다.

### Mapping Url
