# IPlugin `Public interface`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Interfaces
  SharedLibraryCore.Interfaces.IPlugin[[IPlugin]]
  class SharedLibraryCore.Interfaces.IPlugin interfaceStyle;
  end
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `string` | [`Author`](#author) | `get` |
| `bool` | [`IsParser`](#isparser) | `get` |
| `string` | [`Name`](#name) | `get` |
| `float` | [`Version`](#version) | `get` |

### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `Task` | [`OnEventAsync`](#oneventasync)([`GameEvent`](./sharedlibrarycore-GameEvent) gameEvent, [`Server`](./sharedlibrarycore-Server) server) |
| `Task` | [`OnLoadAsync`](#onloadasync)([`IManager`](./sharedlibrarycoreinterfaces-IManager) manager) |
| `Task` | [`OnTickAsync`](#ontickasync)([`Server`](./sharedlibrarycore-Server) S) |
| `Task` | [`OnUnloadAsync`](#onunloadasync)() |

## Details
### Methods
#### OnLoadAsync
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Commands/ReadMessageCommand.cs#L22)
```csharp
public Task OnLoadAsync(IManager manager)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`IManager`](./sharedlibrarycoreinterfaces-IManager) | manager |   |

#### OnUnloadAsync
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/Models/Server/EFServerSnapshot.cs#L21)
```csharp
public Task OnUnloadAsync()
```

#### OnEventAsync
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Commands/ReportClientCommand.cs#L15)
```csharp
public Task OnEventAsync(GameEvent gameEvent, Server server)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`GameEvent`](./sharedlibrarycore-GameEvent) | gameEvent |   |
| [`Server`](./sharedlibrarycore-Server) | server |   |

#### OnTickAsync
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/Models/Server/EFServerSnapshot.cs#L24)
```csharp
public Task OnTickAsync(Server S)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`Server`](./sharedlibrarycore-Server) | S |   |

### Properties
#### Name
```csharp
public string Name { get; }
```

#### Version
```csharp
public float Version { get; }
```

#### Author
```csharp
public string Author { get; }
```

#### IsParser
```csharp
public bool IsParser { get; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
