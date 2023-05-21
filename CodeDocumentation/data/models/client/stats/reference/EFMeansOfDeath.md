# EFMeansOfDeath `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph Data.Models.Client.Stats.Reference
  Data.Models.Client.Stats.Reference.EFMeansOfDeath[[EFMeansOfDeath]]
  end
  subgraph Data.Abstractions
  Data.Abstractions.IUniqueId[[IUniqueId]]
  class Data.Abstractions.IUniqueId interfaceStyle;
  end
  subgraph Stats.Models
  Stats.Models.AuditFields[[AuditFields]]
  end
Data.Abstractions.IUniqueId --> Data.Models.Client.Stats.Reference.EFMeansOfDeath
Stats.Models.AuditFields --> Data.Models.Client.Stats.Reference.EFMeansOfDeath
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `Game` | [`Game`](#game) | `get, set` |
| `long` | [`Id`](#id) | `get` |
| `int` | [`MeansOfDeathId`](#meansofdeathid) | `get, set` |
| `string` | [`Name`](#name) | `get, set` |
| `string` | [`Value`](#value) | `get` |

## Details
### Inheritance
 - [
`IUniqueId`
](../../../../abstractions/IUniqueId.md)
 - [
`AuditFields`
](../../../../../stats/models/AuditFields.md)

### Constructors
#### EFMeansOfDeath
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Dtos/ChatInfo.cs#L15)
```csharp
public EFMeansOfDeath()
```

### Properties
#### MeansOfDeathId
```csharp
public int MeansOfDeathId { get; set; }
```

#### Name
```csharp
public string Name { get; set; }
```

#### Game
```csharp
public Game Game { get; set; }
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
