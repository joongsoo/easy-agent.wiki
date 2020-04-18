
## About
`software.fitz.easyagent.api.logger` package has class related to logging.

You can using `AgentLogger` class through call to `AgentLoggerFactory.getLogger()`.

`AgentLogger` provides multiple levels of logging like other log librarys.

```java
public interface AgentLogger {

    void debug(String msg);
    void info(String msg);
    void warn(String msg);
    void warn(String msg, Throwable t);
    void error(String msg);
    void error(String msg, Throwable t);
}
```

## Register custom appender
`AgentLogger` defaults use to standard output. but you can use other logging process through make custom appender.

If you want define custom appender, register your custom appender to `LogAppenderRegistry`.

If not initialized `AgentLoggerRegisty` before `AgentLoggerFactory.getLogger()` is called for the first time, the default class `Simple` is used.

```java
public class PremainClass {

    public static void premain(String args, Instrumentation instrumentation) {
        LogAppenderRegistry.init(Arrays.asList(
                new SimpleStreamAppender(), // Default provided class (console logger)
                new KafkaLogAppender("localhost", "9092"...),
                new FileLogAppender("/path/to/log"),
                new EtcYourDefinedAppender()
        ));

        new EasyAgentBootstrap(args, instrumentation)
                .addPlugin(new YourPlugin())
                .start();
    }
}
```
<br/>

> ❗️**Log writing is handled by different threads for application performance.**
> 
> And logging thread is single thread, so do not block this.
> 
> If using blocking IO, recommended to define and use a separate thread inside the appender.

<br/>
<br/>
<br/>
<br/>