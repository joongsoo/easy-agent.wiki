## Summary
Sometimes, interceptors can throw exceptions due to developer mistakes.

However, this exception should not be propagated to the target method. So `easy-agent` catch this and pass it to `ExceptionPublisher`.

`ExceptionPublisher` is propagate passed exceptions to `ExceptionHandler` defined by `easy-agent` user.

You can define behavior processing exception. (ex. logging, etc...)

<br />

## Register ExceptionHandler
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

#### (2) Register to agent
Register when initialize `EasyAgentBootstrap` in your agent.

```java
public class PremainClass {
    
    public static void premain(String args, Instrumentation instrumentation) {
        
        new EasyAgentBootstrap(args, instrumentation)
                .addPlugin(new YourPlugin())
                .addExceptionHandler(new YourExceptionHandler())
                .start();
    }
}
```

You can using anonymous class or lambda expression.

```java
public class PremainClass {

    public static void premain(String args, Instrumentation instrumentation) {

        new EasyAgentBootstrap(args, instrumentation)
                .addPlugin(new YourPlugin())
                .addExceptionHandler(new ExceptionHandler<YourInterceptor>() {

                    @Override
                    public void handle(Object targetObject, Method targetMethod, 
                                       YourInterceptor interceptor, Throwable t, Object[] methodArgs) {

                    }
                })
                .start();
    }
}
```

<br/>
<br/>
<br/>