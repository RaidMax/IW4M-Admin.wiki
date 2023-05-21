# IRConConnection `Public interface`

## Description
defines the capabilities of an RCon connection

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Interfaces
  SharedLibraryCore.Interfaces.IRConConnection[[IRConConnection]]
  class SharedLibraryCore.Interfaces.IRConConnection interfaceStyle;
  end
```

## Members
### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `Task`&lt;`string``[]`&gt; | [`SendQueryAsync`](#sendqueryasync)(`QueryType` type, `string` parameters, `CancellationToken` token) |
| `void` | [`SetConfiguration`](#setconfiguration)([`IRConParser`](./sharedlibrarycoreinterfaces-IRConParser) config)<br>sets the rcon parser |

## Details
### Summary
defines the capabilities of an RCon connection

### Methods
#### SendQueryAsync
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Commands/SayCommand.cs#L34)
```csharp
public Task<string> SendQueryAsync(QueryType type, string parameters, CancellationToken token)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `QueryType` | type |   |
| `string` | parameters |   |
| `CancellationToken` | token |   |

#### SetConfiguration
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Commands/WhoAmICommand.cs#L14)
```csharp
public void SetConfiguration(IRConParser config)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`IRConParser`](./sharedlibrarycoreinterfaces-IRConParser) | config | parser |

##### Summary
sets the rcon parser

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
