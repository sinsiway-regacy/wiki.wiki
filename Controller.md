### sample code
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

### consumes
"application/json;charset=UTF-8" 한가지를 기본으로 한다.

