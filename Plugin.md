## Table of content
- [Summary](#summary)
- [Make reusable plugin](#make-reusable-plugin)
    - [1. Create your plugin project](#1-create-your-plugin-project)
    - [2. Apply your plugin](#2-apply-your-plugin)

<br/>

## Summary
You can extends this module through `Plugin`.

`Plugin` allows you to define the behavior for proxy injection.

Everything about the extension is defined in `easy-agent-api`.

<br/>

## Make reusable plugin.
### 1. Create your plugin project
#### (1) Add `easy-agent-api` to your `pom.xml`

```xml
<dependency>
    <groupId>software.fitz</groupId>
    <artifactId>easy-agent-core</artifactId>
    <version>0.2.0-RELEASE</version>
</dependency>
```

#### (2) Implements `AroundInterceptor`
```java
public class YourInterceptor implements AroundInterceptor {

    @Override
    public Object[] before(Object target, Object[] args) {
        // your proxy code
        return args; // possible replace to target method arguments
    }

    @Override
    public void after(Object target, Object[] args) {
        // your proxy code
    }
}
```

#### (3) Implements & Register your Plugin.
1. Decide which method of which class to inject the proxy
2. Register the interceptor to be injected into the target. (Multiple can be registered.)

```java
public class YourPlugin implements Plugin {

    @Override
    public void setup(TransformerRegistry transformerRegistry) {

        transformerRegistry.register(
                TransformDefinition.builder()
                        .transformStrategy(TransformStrategy.className("package.Class"))
                        .targetMethodName("targetMethodName")
                        .addInterceptor(YourInterceptor.class)
                        .build()
        );
    }
}
```

#### (4) The end.
Make jar, and using it.

<br/>

### 2. Apply your plugin
#### (1) Add your Plugin jar to `pom.xml`
Register your plugin jar developed in the code above.

`easy-agent` ensures backward compatibility.
If the major version is the same, there is no possibility of a bug.

#### (2) Register your `Plugin` class in premain.

```java
public class Bootstrap {

    public static void premain(String agentArgs, Instrumentation instrumentation) {

        new EasyAgentBootstrap(agentArgs, instrumentation)
                .addPlugin(new YourPlugin())
                .start();
    }
}
```

<br/>
<br/>
