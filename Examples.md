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

    @Override
    public Object[] before(Object target, Object[] args) {
        START_TIME.set(System.currentTimeMillis());
        return args;
    }

    @Override
    public Object after(Object target, Object returnedValue, Object[] args) {
        logMeasure();
        return null;
    }

    @Override
    public void thrown(Object target, Throwable t, Object[] args) {
        logMeasure();
    }

    private void logMeasure() {
        try {
            long executionTime = System.currentTimeMillis() - START_TIME.get();
            TimeMeasureLogger.log(executionTime);
        } finally {
            START_TIME.remove();
        }
    }
}
```

## TODO
- Replacing method arguments & return value
- Exception handling