### Sample Code

```java
@Getter
@Setter
public class MonitorDto {
	cpu cpu;
	memory memory;
	disk disk;
	network network;
	session session;
	logdb logdb;
	
	//GET /data-studio/monitor
	@Getter
	@Setter
        public static class requestRealtime {
		@NotNull
                String diskName;
		@NotNull
                String networkName;
	}

	@Getter
	@Setter
        public static class logdb {
		String used;
		String directory;
		int initialSize;
		int numActive;
		int maxActive;
		int numIdle;
		int maxIdle;
		int minIdle;
		long maxWaitMillis;
		
		//GET /data-studio/monitor/logdb/table 
		@Getter
		@Setter
	        public static class response{
			String table;
			String size;
			double percent;
		}
	}

        ...
        ...
        ...
```

### 작성시 유의 사항

1. lombok lib를 사용하여 getter, setter등을 어노테이션으로 작성하여 메소드를 생략한다.
2. dto클래스는 무분별하게 생성하지 않고 inner class를 활용하여 하나의 객체로 형상화하여 관리한다.  
   ※ inner class는 static으로 생성하여야 한다. [참고](https://siyoon210.tistory.com/141)
3. 되도록이면 어노테이션(@)을 활용하여 항목들에 대해 유효성 검증을 한다.  
   ex) @NotNull [참고](https://bamdule.tistory.com/35) 
