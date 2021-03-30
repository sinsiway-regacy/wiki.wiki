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
***

### 작성시 주의 사항
1. controller는 로직을 구현하지 않고 서비스만 호출하거나, servlet 관련 사항들만 처리한다.  
   <span Style="color:#ededed;"> ex) HttpServletRequest, request의 헤더값 가져오기</span>
2. consumes과 produces에는 HTTP 페이지에 정의된 Content-type, Accept 표준값을 사용한다.  
   ※ MediaType을 사용하지 않는 이유는 Spring 5.2 이상부터 deprecated
3. return은 기본적으로 ResponseEntity<?>를 사용한다.
4. request 파라미터나 바디는 Model(dto Inner Class)을 만들어 받고 어노테이션(@)으로 valid 한다.  
   ※ 파라미터를 Map으로 받을 경우 개발 생산성은 높아 지지만 추후 유지보수 관리에 어렵고 본인 이외의 개발자가 다루기 어렵다.
5. service 호출시 model(dto, vo) 전체를 넘기지 않고 종속저이지 않도록 분해하여 기본 오브젝트 형태로 넘겨준다. (서비스의 모듈화)