# IConfigurationHandler&lt; T&gt; `Public interface`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Interfaces
  SharedLibraryCore.Interfaces.IBaseConfiguration[[IBaseConfiguration]]
  class SharedLibraryCore.Interfaces.IBaseConfiguration interfaceStyle;
  SharedLibraryCore.Interfaces.IConfigurationHandler_1[[IConfigurationHandler< T >]]
  class SharedLibraryCore.Interfaces.IConfigurationHandler_1 interfaceStyle;
  SharedLibraryCore.Interfaces.IConfigurationHandler_1T((T));
  SharedLibraryCore.Interfaces.IConfigurationHandler_1 -- where --o SharedLibraryCore.Interfaces.IConfigurationHandler_1T
SharedLibraryCore.Interfaces.IBaseConfiguration --> SharedLibraryCore.Interfaces.IConfigurationHandler_1T

  end
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `string` | [`FileName`](#filename) | `get` |

### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `Task` | [`BuildAsync`](#buildasync)() |
| `T` | [`Configuration`](#configuration)() |
| `Task` | [`Save`](#save)() |
| `void` | [`Set`](#set)(`T` config) |

## Details
### Methods
#### Save
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Misc/MiddlewareActionHandler.cs#L60)
```csharp
public Task Save()
```

#### BuildAsync
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Misc/ParserMatchResult.cs#L14)
```csharp
public Task BuildAsync()
```

#### Configuration
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Misc/ParserMatchResult.cs#L14)
```csharp
public T Configuration()
```

#### Set
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Misc/ParserMatchResult.cs#L19)
```csharp
public void Set(T config)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `T` | config |   |

### Properties
#### FileName
```csharp
public string FileName { get; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
