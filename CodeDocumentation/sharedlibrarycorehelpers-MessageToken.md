# MessageToken `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Helpers
  SharedLibraryCore.Helpers.MessageToken[[MessageToken]]
  end
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `string` | [`Name`](#name) | `get` |

### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `Task`&lt;`string`&gt; | [`ProcessAsync`](#processasync)([`Server`](./sharedlibrarycore-Server) server) |

## Details
### Constructors
#### MessageToken
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Helpers/MessageToken.cs#L11)
```csharp
public MessageToken(string Name, Func<Server, Task<string>> Value)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | Name |   |
| `Func`&lt;[`Server`](./sharedlibrarycore-Server), `Task`&lt;`string`&gt;&gt; | Value |   |

### Methods
#### ProcessAsync
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/ApplicationManager.cs#L665)
```csharp
public async Task<string> ProcessAsync(Server server)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`Server`](./sharedlibrarycore-Server) | server |   |

### Properties
#### Name
```csharp
public string Name { get; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
