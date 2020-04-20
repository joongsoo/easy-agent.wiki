## Table of content
- [About](#About)
- [Architecture](#architecture)
- [Version policy](#Version-policy)

<br/>

## About
`easy-agent` is a framework for make easy to develop java agent.

[java bytecode instrumentation](https://docs.oracle.com/javase/8/docs/technotes/guides/instrumentation/index.html) is hard and complexibility. and has more difficulty of debugging.

But it has the great advantage of being able to inject logic from outside of application.

As the infrastructure evolves, the need for java-agent will grow. 
Because it is possible to create a clean architecture by separating the infrastructure interest code into an agent layer.

If the infrastructure-dependent code is separated into an agent layer, the application developer does not need to care about the environment in which the application will operate.

<br/>

## Architecture
`easy-agent` has two module.

![image](https://user-images.githubusercontent.com/15869525/77816912-24d87a80-710a-11ea-9afc-2d3e9fa8d934.png)

### easy-agent-api
Modules that do not change often. it is for extends easy-agent.

This module representation to agent's purpose.
- Which class and method to convert. (`TransformStrategy`, `TransformDefinition`)
- Which proxy code to inject. (`AroundInterceptor`)

You can inject proxy code to class bytecode through implements this module. 

<br/>

### easy-agent-core
Encapsulate complex bytecode transform logic. It makes it possible for developers to develop bytecode transform without knowing it.

<br/>

## Version policy
The version policy follows semantic versioning.

![image](https://user-images.githubusercontent.com/15869525/79594848-c7d45100-8118-11ea-9c62-d31a1735c57c.png)

#### Major version
The overall API is changing. Not at all backward compatible.

#### Minor version
Simply put, `easy-agent-api` is changed or new ones are added.

If this version is different, there may be some incompatibilities.

#### Patch version
The hidden part of `easy-agent-api` is changed, or` easy-agent-core` is changed.

Fully backward compatible. That is, if they have the same minor version, they are fully compatible.
