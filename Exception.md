### 통합 예외 처리

```java
@ControllerAdvice
public class ExceptionControllerAdvice {
	
    private static final Logger logger = LoggerFactory.getLogger(ExceptionControllerAdvice.class);
	
    @ExceptionHandler(NullPointerException.class)
    public ResponseEntity<?> nullPointerException(NullPointerException e) {
    	return ResponseEntity.status(HttpStatus.BAD_REQUEST).body(ErrorCodes.NULL_POINTER_EXCEPTION.toJson());
    }
    
    @ExceptionHandler(DynamicException.class)
    public ResponseEntity<?> dynamicMsgException(DynamicException e) {
    	return ResponseEntity.status(HttpStatus.BAD_REQUEST).body(e.toJson());
    }
}
```

### 사용자 정의 Exception
```java
public class DynamicException extends RuntimeException{
	static final long serialVersionUID = 1L;
	private int code = 0;
	private String message = "";
	
	public DynamicException(ErrorCodes error) {
		super(error.getMessage());
	   
		this.code = error.getCode();
		this.message = error.getMessage();
	}
	
	public DynamicException(String message, int code) {
		super(message);
	   
		this.code = code;
		this.message = message;
	}
	
	public JSONObject toJson() {
		JSONObject error = new JSONObject();
    	error.put("code", this.code);
    	error.put("message", this.message);
    	
    	JSONObject result = new JSONObject();
    	result.put("error", error);
    	return result;
	}
}
```

> 특정 Exception을 상속받은 사용자 정의 class를 만들어 @ControllerAdvice에서 해당 Exception을 통합 처리 할 수 있다.