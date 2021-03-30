### 통합 예외 처리(@ControllerAdvice)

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