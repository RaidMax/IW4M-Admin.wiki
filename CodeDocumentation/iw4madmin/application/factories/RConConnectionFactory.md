# RConConnectionFactory `Internal class`

## Description
implementation of IRConConnectionFactory

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph IW4MAdmin.Application.Factories
  IW4MAdmin.Application.Factories.RConConnectionFactory[[RConConnectionFactory]]
  end
  subgraph SharedLibraryCore.Interfaces
  SharedLibraryCore.Interfaces.IRConConnectionFactory[[IRConConnectionFactory]]
  class SharedLibraryCore.Interfaces.IRConConnectionFactory interfaceStyle;
  end
SharedLibraryCore.Interfaces.IRConConnectionFactory --> IW4MAdmin.Application.Factories.RConConnectionFactory
```

## Members
### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| [`IRConConnection`](../../../sharedlibrarycore/interfaces/IRConConnection.md) | [`CreateConnection`](#createconnection)(`IPEndPoint` ipEndpoint, `string` password, `string` rconEngine)<br>creates an rcon connection instance |

## Details
### Summary
implementation of IRConConnectionFactory

### Inheritance
 - [
`IRConConnectionFactory`
](../../../sharedlibrarycore/interfaces/IRConConnectionFactory.md)

### Constructors
#### RConConnectionFactory
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Factories/RConConnectionFactory.cs#L26)
```csharp
public RConConnectionFactory(IServiceProvider serviceProvider)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `IServiceProvider` | serviceProvider |   |

##### Summary
Base constructor

### Methods
#### CreateConnection
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Factories/RConConnectionFactory.cs#L33)
```csharp
public virtual IRConConnection CreateConnection(IPEndPoint ipEndpoint, string password, string rconEngine)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `IPEndPoint` | ipEndpoint | ip address and port of the server |
| `string` | password | password of the server |
| `string` | rconEngine | engine to create the rcon connection to |

##### Summary
creates an rcon connection instance

##### Returns
instance of rcon connection

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
