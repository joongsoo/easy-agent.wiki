### Replacing method arguments
TODO

### Replacing method return value
TODO

### Sharing states in interceptor
`AroundInterceptor`'s methods injected in target method body. so interceptor's methods run in same thread.

Taking advantage of this, `ThreadLocal` can be used to share state.

This example is measure to execution time.

```java
public class TimeMeasureInterceptor implements AroundInterceptor {
    private static final ThreadLocal<Long> START_TIME = new ThreadLocal<>();
    
    private TimeMeasureLogSender timeMeasureLogSender;

    public TimeMeasureInterceptor(TimeMeasureLogSender timeMeasureLogSender) {
        this.timeMeasureLogSender = timeMeasureLogSender;
    }

    @Override
    public Object[] before(Object target, Method targetMethod, Object[] args) {
        START_TIME.set(System.currentTimeMillis());
        return args;
    }

    @Override
    public Object after(Object target, Method targetMethod, Object returnedValue, Object[] args) {
        
        logMeasure(target, targetMethod);
        return returnedValue;
    }

    @Override
    public void thrown(Object target, Method targetMethod, Throwable t, Object[] args) {
        logMeasure(target, targetMethod);
    }

    private void logMeasure(Object target, Method targetMethod) {
        
        try {
            long executionTime = System.currentTimeMillis() - START_TIME.get();
            
            timeMeasureLogSender.send(target.getClass().getSimpleName(), 
                    targetMethod.getName(),
                    targetMethod.getParameterTypes(),
                    executionTime);
        } finally {
            START_TIME.remove();
        }
    }
}
```

## TODO
- Replacing method arguments & return value
- Exception handling