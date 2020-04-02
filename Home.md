## Architecture
`easy-agent` has two module.

![image](https://user-images.githubusercontent.com/15869525/77816912-24d87a80-710a-11ea-9afc-2d3e9fa8d934.png)

### easy-agent-api
Modules that do not change often. it is for extends easy-agent.

This module representation to agent's purpose.
- Which class and method to convert. (`TransformStrategy`, `TransformDefinition`)
- Which proxy code to inject. (`AroundInterceptor`)

You can inject proxy code to class bytecode through implements this module. 

### easy-agent-core
Encapsulate complex bytecode transform logic. It makes it possible for developers to develop bytecode transform without knowing it.


## Version policy
TODO.

## Usage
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