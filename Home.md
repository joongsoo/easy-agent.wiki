# Architecture
`easy-agent` separated two module.

## easy-agent-api
Modules that do not change often. it is for extends easy-agent.

This module representation to agent's purpose.
- Which class and method to convert. (`TransformStrategy`, `TransformDefinition`)
- Which proxy code to inject. (`AroundInterceptor`)

You can inject proxy code to class bytecode through implements this module. 

## easy-agent-core
Encapsulate complex bytecode transform logic. It makes it possible to perform bytecode transform without knowing the bytecode transform.