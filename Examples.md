## Table of content
- [Interceptor](#Interceptor)
    - [Replacing method arguments](#Replacing-method-arguments)
    - [Replacing method return value](#Replacing-method-return-value)
    - [Handle exception thrown by target method](#Handle-exception-thrown-by-target-method)
    - [Sharing states in interceptor](#Sharing-states-in-interceptor)
- [ExceptionHandler](#exceptionHandler)
    - [Register ExceptionHandler](#Register-ExceptionHandler)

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

### Handle exception thrown by target method
The interceptor can detect exceptions thrown by the target method.

So you can define the behavior when throwing an exception in the target method.

```java
public class CollectErrorInterceptor implements AroundInterceptor {
    
    private ErrorCollector errorCollector;

    public CollectExceptionInterceptor(ErrorCollector errorCollector) {
        this.errorCollector = errorCollector;
    }

    @Override
    public void thrown(Object targetObject, Method targetMethod, Throwable t, Object[] args) {
        errorCollector.send(targetMethod.getName(), t, args);
    }
}
```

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

<br/>

## ExceptionHandler
Sometimes, interceptors can throw exceptions due to developer mistakes.

However, this exception should not be propagated to the target method. So `easy-agent` catch this and pass it to `ExceptionPublisher`.

`ExceptionPublisher` is propagate passed exceptions to `ExceptionHandler` defined by `easy-agent` user.

You can define behavior processing exception. (ex. logging, etc...)
<br />

### Register ExceptionHandler
#### (1) Define your ExceptionHandler
You can define exception handler through implements `ExceptionHandler` interface.

`ExceptionHandler` interface has one generic type `<? extends AroundInterceptor>`. This generic type represents the interceptor where the exception occurred. Exceptions thrown by interceptors specified as generic type are passed to this exception handler.

**`ExceptionHandler` class must have default public constructor.**

```java
public class YourExceptionHandler implements ExceptionHandler<YourInterceptor> {
    
    @Override
    public void handle(Object targetObject, Method targetMethod, YourInterceptor interceptor, Throwable t, Object[] methodArgs) {
        INTERCEPTOR_LOGGER.error(interceptor.getClass().getName(), t);
    }
}
```

<br/>

> ❗️ **Your created interceptor and passed interceptor is not same object.**
>
> Your passed interceptor is reloaded internally by another classloader.
> because interceptor should be loaded from the same classloader as target class.
>
> And when it is passed to the handler, it is reloaded once again, and soft copied.
>
> This is why a default constructor should be provided.

<br/>
<br/>
<br/>