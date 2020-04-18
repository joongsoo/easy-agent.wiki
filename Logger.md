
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

```java
```

Log writing is handled by different threads for application performance. logging thread is single thread, so do not block this.