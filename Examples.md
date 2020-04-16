# Examples
## Table of content
- [Interceptor](#Interceptor)
    - [Replacing method arguments](#Replacing-method-arguments)
    - [Replacing method return value](#Replacing-method-return-value)
    - [Handle exception thrown by interceptor](#Handle-exception-thrown-by-interceptor)
    - [Sharing states in interceptor](#Sharing-states-in-interceptor)

<br/>

## Interceptor
### Replacing method arguments
Every method in `AroundInterceptor`, That's takes the arguments of the target method, the `args` argument. `args` argument is guaranteed not null. so not need null check.

`before` method returns args by default. However, if you change this and then return, you can change the arguments of the target method.

Looking this example, this interceptor changed target method's first argument value to `fitz`

```java
public class YourInterceptor implements AroundInterceptor {

    @Override
    public Object[] before(Object target, Method targetMethod, Object[] args) {
        if (args.length > 0 && args[0] instanceof String) {
            args[0] = "fitz";
        }

        return args;
    }
}
```

<br/>

### Replacing method return value
`after` method in `AroundInterceptor`, it have `returnedValue` argument. it is representing target method's return value.

Like the `before` method, you can change return value of the target method through change this value.

```java
public class DecorateHelloInterceptor implements AroundInterceptor {

    @Override
    public Object after(Object targetObject, Method targetMethod, Object returnedValue, Object[] args) {

        if (returnedValue instanceof String) {
            return returnedValue + " Hello!";
        }

        return returnedValue;
    }
}
```

<br/>

### Handle exception thrown by interceptor
Sometimes, interceptors can throw exceptions due to developer mistakes.

However, this exception should not be propagated to the target method.

<br/>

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