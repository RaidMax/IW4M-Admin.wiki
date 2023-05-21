# ILogger `Public interface`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Interfaces
  SharedLibraryCore.Interfaces.ILogger[[ILogger]]
  class SharedLibraryCore.Interfaces.ILogger interfaceStyle;
  end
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
### Methods
#### WriteVerbose
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/IO/NetworkLogState.cs#L16707566)
```csharp
public void WriteVerbose(string msg)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | msg |   |

#### WriteInfo
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/Models/Zombie/ZombieAggregateClientStat.cs#L23)
```csharp
public void WriteInfo(string msg)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | msg |   |

#### WriteDebug
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/IO/NetworkLogState.cs#L129)
```csharp
public void WriteDebug(string msg)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | msg |   |

#### WriteWarning
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/IO/NetworkLogState.cs#L129)
```csharp
public void WriteWarning(string msg)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | msg |   |

#### WriteError
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/IO/NetworkLogState.cs#L130)
```csharp
public void WriteError(string msg)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | msg |   |

#### WriteAssert
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/IO/NetworkLogState.cs#L131)
```csharp
public void WriteAssert(bool condition, string msg)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `bool` | condition |   |
| `string` | msg |   |

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
