# Logger `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph IW4MAdmin.Application
  IW4MAdmin.Application.Logger[[Logger]]
  end
  subgraph SharedLibraryCore.Interfaces
  SharedLibraryCore.Interfaces.ILogger[[ILogger]]
  class SharedLibraryCore.Interfaces.ILogger interfaceStyle;
  end
SharedLibraryCore.Interfaces.ILogger --> IW4MAdmin.Application.Logger
```

## Members
### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `void` | [`WriteAssert`](#writeassert)(`bool` condition, `string` msg) |
| `void` | [`WriteDebug`](#writedebug)(`string` msg) |
| `void` | [`WriteError`](#writeerror)(`string` msg) |
| `void` | [`WriteInfo`](#writeinfo)(`string` msg) |
| `void` | [`WriteVerbose`](#writeverbose)(`string` msg) |
| `void` | [`WriteWarning`](#writewarning)(`string` msg) |

## Details
### Inheritance
 - [
`ILogger`
](../../sharedlibrarycore/interfaces/ILogger.md)

### Constructors
#### Logger
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Misc/Logger.cs#L12)
```csharp
public Logger(ILogger<Logger> logger)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `ILogger`&lt;[`Logger`](iw4madmin/application/Logger.md)&gt; | logger |   |

### Methods
#### WriteVerbose
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Misc/Logger.cs#L18)
```csharp
public virtual void WriteVerbose(string msg)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | msg |   |

#### WriteDebug
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Misc/Logger.cs#L23)
```csharp
public virtual void WriteDebug(string msg)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | msg |   |

#### WriteError
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Misc/Logger.cs#L28)
```csharp
public virtual void WriteError(string msg)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | msg |   |

#### WriteInfo
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Misc/Logger.cs#L33)
```csharp
public virtual void WriteInfo(string msg)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | msg |   |

#### WriteWarning
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Misc/Logger.cs#L38)
```csharp
public virtual void WriteWarning(string msg)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | msg |   |

#### WriteAssert
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Misc/Logger.cs#L43)
```csharp
public virtual void WriteAssert(bool condition, string msg)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `bool` | condition |   |
| `string` | msg |   |

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
