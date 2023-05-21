# BaseRConParser `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph IW4MAdmin.Application.RConParsers
  IW4MAdmin.Application.RConParsers.BaseRConParser[[BaseRConParser]]
  end
  subgraph SharedLibraryCore.Interfaces
  SharedLibraryCore.Interfaces.IRConParser[[IRConParser]]
  class SharedLibraryCore.Interfaces.IRConParser interfaceStyle;
  end
SharedLibraryCore.Interfaces.IRConParser --> IW4MAdmin.Application.RConParsers.BaseRConParser
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `bool` | [`CanGenerateLogPath`](#cangeneratelogpath) | `get, set` |
| [`IRConParserConfiguration`](../../../sharedlibrarycore/interfaces/IRConParserConfiguration.md) | [`Configuration`](#configuration) | `get, set` |
| `Game` | [`GameName`](#gamename) | `get, set` |
| `bool` | [`IsOneLog`](#isonelog) | `get, set` |
| `string` | [`Name`](#name) | `get, set` |
| `string` | [`RConEngine`](#rconengine) | `get, set` |
| `string` | [`Version`](#version) | `get, set` |

### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `void` | [`BeginGetDvar`](#begingetdvar)([`IRConConnection`](../../../sharedlibrarycore/interfaces/IRConConnection.md) connection, `string` dvarName, `AsyncCallback` callback, `CancellationToken` token) |
| `void` | [`BeginSetDvar`](#beginsetdvar)([`IRConConnection`](../../../sharedlibrarycore/interfaces/IRConConnection.md) connection, `string` dvarName, `object` dvarValue, `AsyncCallback` callback, `CancellationToken` token) |
| `Task`&lt;`string``[]`&gt; | [`ExecuteCommandAsync`](#executecommandasync)([`IRConConnection`](../../../sharedlibrarycore/interfaces/IRConConnection.md) connection, `string` command, `CancellationToken` token) |
| `T` | [`GetDefaultDvarValue`](#getdefaultdvarvalue)(`string` dvarName) |
| `Task`&lt;[`Dvar`](../../../sharedlibrarycore/DvarT.md)&lt;`T`&gt;&gt; | [`GetDvarAsync`](#getdvarasync)([`IRConConnection`](../../../sharedlibrarycore/interfaces/IRConConnection.md) connection, `string` dvarName, `T` fallbackValue, `CancellationToken` token) |
| `string` | [`GetOverrideDvarName`](#getoverridedvarname)(`string` dvarName) |
| `Task`&lt;[`IStatusResponse`](../../../sharedlibrarycore/interfaces/IStatusResponse.md)&gt; | [`GetStatusAsync`](#getstatusasync)([`IRConConnection`](../../../sharedlibrarycore/interfaces/IRConConnection.md) connection, `CancellationToken` token) |
| `Nullable`&lt;`TimeSpan`&gt; | [`OverrideTimeoutForCommand`](#overridetimeoutforcommand)(`string` command) |
| `Task`&lt;`bool`&gt; | [`SetDvarAsync`](#setdvarasync)([`IRConConnection`](../../../sharedlibrarycore/interfaces/IRConConnection.md) connection, `string` dvarName, `object` dvarValue, `CancellationToken` token) |

#### Internal Static methods
| Returns | Name |
| --- | --- |
| `string` | [`<GetDvarAsync>g__RemoveTrailingColorCode|32_0`](#getdvarasyncgremovetrailingcolorcode320)(`string` input) |

## Details
### Inheritance
 - [
`IRConParser`
](../../../sharedlibrarycore/interfaces/IRConParser.md)

### Constructors
#### BaseRConParser
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/RConParsers/BaseRConParser.cs#L76)
```csharp
public BaseRConParser(ILogger<BaseRConParser> logger, IParserRegexFactory parserRegexFactory)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `ILogger`&lt;[`BaseRConParser`](iw4madmin/application/rconparsers/BaseRConParser.md)&gt; | logger |   |
| [`IParserRegexFactory`](../../../sharedlibrarycore/interfaces/IParserRegexFactory.md) | parserRegexFactory |   |

### Methods
#### ExecuteCommandAsync
```csharp
public virtual async Task<string> ExecuteCommandAsync(IRConConnection connection, string command, CancellationToken token)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`IRConConnection`](../../../sharedlibrarycore/interfaces/IRConConnection.md) | connection |   |
| `string` | command |   |
| `CancellationToken` | token |   |

#### GetDvarAsync
```csharp
public virtual async Task<Dvar<T>> GetDvarAsync<T>(IRConConnection connection, string dvarName, T fallbackValue, CancellationToken token)
where T : 
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`IRConConnection`](../../../sharedlibrarycore/interfaces/IRConConnection.md) | connection |   |
| `string` | dvarName |   |
| `T` | fallbackValue |   |
| `CancellationToken` | token |   |

#### BeginGetDvar
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/RConParsers/BaseRConParser.cs#L16707566)
```csharp
public void BeginGetDvar(IRConConnection connection, string dvarName, AsyncCallback callback, CancellationToken token)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`IRConConnection`](../../../sharedlibrarycore/interfaces/IRConConnection.md) | connection |   |
| `string` | dvarName |   |
| `AsyncCallback` | callback |   |
| `CancellationToken` | token |   |

#### GetStatusAsync
```csharp
public virtual async Task<IStatusResponse> GetStatusAsync(IRConConnection connection, CancellationToken token)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`IRConConnection`](../../../sharedlibrarycore/interfaces/IRConConnection.md) | connection |   |
| `CancellationToken` | token |   |

#### SetDvarAsync
```csharp
public virtual async Task<bool> SetDvarAsync(IRConConnection connection, string dvarName, object dvarValue, CancellationToken token)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`IRConConnection`](../../../sharedlibrarycore/interfaces/IRConConnection.md) | connection |   |
| `string` | dvarName |   |
| `object` | dvarValue |   |
| `CancellationToken` | token |   |

#### BeginSetDvar
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/RConParsers/BaseRConParser.cs#L16707566)
```csharp
public void BeginSetDvar(IRConConnection connection, string dvarName, object dvarValue, AsyncCallback callback, CancellationToken token)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`IRConConnection`](../../../sharedlibrarycore/interfaces/IRConConnection.md) | connection |   |
| `string` | dvarName |   |
| `object` | dvarValue |   |
| `AsyncCallback` | callback |   |
| `CancellationToken` | token |   |

#### GetOverrideDvarName
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/RConParsers/BaseRConParser.cs#L358)
```csharp
public virtual string GetOverrideDvarName(string dvarName)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | dvarName |   |

#### GetDefaultDvarValue
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/RConParsers/BaseRConParser.cs#L367)
```csharp
public virtual T GetDefaultDvarValue<T>(string dvarName)
where T : 
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | dvarName |   |

#### OverrideTimeoutForCommand
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/RConParsers/BaseRConParser.cs#L372)
```csharp
public virtual Nullable<TimeSpan> OverrideTimeoutForCommand(string command)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | command |   |

#### <GetDvarAsync>g__RemoveTrailingColorCode|32_0
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/RConParsers/BaseRConParser.cs#L130)
```csharp
internal static string <GetDvarAsync>g__RemoveTrailingColorCode|32_0<T>(string input)
where T : 
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | input |   |

### Properties
#### Configuration
```csharp
public virtual IRConParserConfiguration Configuration { get; set; }
```

#### Version
```csharp
public virtual string Version { get; set; }
```

#### GameName
```csharp
public Game GameName { get; set; }
```

#### CanGenerateLogPath
```csharp
public bool CanGenerateLogPath { get; set; }
```

#### Name
```csharp
public string Name { get; set; }
```

#### RConEngine
```csharp
public string RConEngine { get; set; }
```

#### IsOneLog
```csharp
public bool IsOneLog { get; set; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
