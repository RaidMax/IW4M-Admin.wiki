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
| `Task` | [`OnEventAsync`](#oneventasync)([`GameEvent`](../GameEvent.md) gameEvent, [`Server`](../Server.md) server) |
| `Task` | [`OnLoadAsync`](#onloadasync)([`IManager`](./IManager.md) manager) |
| `Task` | [`OnTickAsync`](#ontickasync)([`Server`](../Server.md) S) |
| `Task` | [`OnUnloadAsync`](#onunloadasync)() |

## Details
### Methods
#### OnLoadAsync
```csharp
public Task OnLoadAsync(IManager manager)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`IManager`](./IManager.md) | manager |   |

#### OnUnloadAsync
```csharp
public Task OnUnloadAsync()
```

#### OnEventAsync
```csharp
public Task OnEventAsync(GameEvent gameEvent, Server server)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`GameEvent`](../GameEvent.md) | gameEvent |   |
| [`Server`](../Server.md) | server |   |

#### OnTickAsync
```csharp
public Task OnTickAsync(Server S)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`Server`](../Server.md) | S |   |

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
