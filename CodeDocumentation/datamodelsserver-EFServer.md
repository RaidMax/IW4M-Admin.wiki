# EFServer `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph Data.Models.Server
  Data.Models.Server.EFServer[[EFServer]]
  end
  subgraph Data.Abstractions
  Data.Abstractions.IUniqueId[[IUniqueId]]
  class Data.Abstractions.IUniqueId interfaceStyle;
  end
  subgraph Data.Models
  Data.Models.SharedEntity[[SharedEntity]]
  end
Data.Abstractions.IUniqueId --> Data.Models.Server.EFServer
Data.Models.SharedEntity --> Data.Models.Server.EFServer
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `string` | [`EndPoint`](#endpoint) | `get, set` |
| `Nullable`&lt;`Game`&gt; | [`GameName`](#gamename) | `get, set` |
| `string` | [`HostName`](#hostname) | `get, set` |
| `long` | [`Id`](#id) | `get` |
| `bool` | [`IsPasswordProtected`](#ispasswordprotected) | `get, set` |
| `string` | [`PerformanceBucket`](#performancebucket) | `get, set` |
| `int` | [`Port`](#port) | `get, set` |
| `long` | [`ServerId`](#serverid) | `get, set` |
| `string` | [`Value`](#value) | `get` |

## Details
### Inheritance
 - [
`IUniqueId`
](./dataabstractions-IUniqueId)
 - [
`SharedEntity`
](./datamodels-SharedEntity)

### Constructors
#### EFServer
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Commands/OfflineMessageCommand.cs#L16707566)
```csharp
public EFServer()
```

### Properties
#### ServerId
```csharp
public long ServerId { get; set; }
```

#### Port
```csharp
public int Port { get; set; }
```

#### EndPoint
```csharp
public string EndPoint { get; set; }
```

#### GameName
```csharp
public Nullable<Game> GameName { get; set; }
```

#### HostName
```csharp
public string HostName { get; set; }
```

#### IsPasswordProtected
```csharp
public bool IsPasswordProtected { get; set; }
```

#### PerformanceBucket
```csharp
public string PerformanceBucket { get; set; }
```

#### Id
```csharp
public virtual long Id { get; }
```

#### Value
```csharp
public virtual string Value { get; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
