# BaseConfigurationHandler&lt;T&gt; `Public class`

## Description
default implementation of IConfigurationHandler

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
  subgraph IW4MAdmin.Application.Misc
  IW4MAdmin.Application.Misc.BaseConfigurationHandler_1[[BaseConfigurationHandler< T >]]
  IW4MAdmin.Application.Misc.BaseConfigurationHandler_1T((T));
  IW4MAdmin.Application.Misc.BaseConfigurationHandler_1 -- where --o IW4MAdmin.Application.Misc.BaseConfigurationHandler_1T
SharedLibraryCore.Interfaces.IBaseConfiguration --> IW4MAdmin.Application.Misc.BaseConfigurationHandler_1T

  end
SharedLibraryCore.Interfaces.IConfigurationHandler_1 --> IW4MAdmin.Application.Misc.BaseConfigurationHandler_1
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `string` | [`FileName`](#filename) | `get` |

### Methods
#### Protected  methods
| Returns | Name |
| --- | --- |
| `void` | [`Finalize`](#finalize)() |

#### Public  methods
| Returns | Name |
| --- | --- |
| `Task` | [`BuildAsync`](#buildasync)() |
| `T` | [`Configuration`](#configuration)() |
| `Task` | [`Save`](#save)() |
| `void` | [`Set`](#set)(`T` config) |

## Details
### Summary
default implementation of IConfigurationHandler

### Generic types
| Type | Description | Constraints |
| --- | --- | --- |
| `T` | base configuration type | [`IBaseConfiguration`](../../../sharedlibrarycore/interfaces/IBaseConfiguration.md) |

### Inheritance
 - [`IConfigurationHandler`](../../../sharedlibrarycore/interfaces/IConfigurationHandlerT.md)&lt;`T`&gt;

### Constructors
#### BaseConfigurationHandler [1/2]
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Misc/BaseConfigurationHandler.cs#L25)
```csharp
public BaseConfigurationHandler(string fileName)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | fileName |   |

#### BaseConfigurationHandler [2/2]
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Misc/BaseConfigurationHandler.cs#L37)
```csharp
public BaseConfigurationHandler()
```

### Methods
#### Finalize
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Misc/BaseConfigurationHandler.cs#L42)
```csharp
protected override void Finalize()
```

#### BuildAsync
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/PartialEntities/EFClient.cs#L109)
```csharp
public virtual async Task BuildAsync()
```

#### Save
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/PartialEntities/EFClient.cs#L111)
```csharp
public virtual async Task Save()
```

#### Configuration
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Misc/BaseConfigurationHandler.cs#L101)
```csharp
public virtual T Configuration()
```

#### Set
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Misc/BaseConfigurationHandler.cs#L106)
```csharp
public virtual void Set(T config)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `T` | config |   |

### Properties
#### FileName
```csharp
public virtual string FileName { get; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
