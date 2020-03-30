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