# EFWeapon `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph Data.Models.Client.Stats.Reference
  Data.Models.Client.Stats.Reference.EFWeapon[[EFWeapon]]
  end
  subgraph Data.Abstractions
  Data.Abstractions.IUniqueId[[IUniqueId]]
  class Data.Abstractions.IUniqueId interfaceStyle;
  end
  subgraph Stats.Models
  Stats.Models.AuditFields[[AuditFields]]
  end
Data.Abstractions.IUniqueId --> Data.Models.Client.Stats.Reference.EFWeapon
Stats.Models.AuditFields --> Data.Models.Client.Stats.Reference.EFWeapon
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `Game` | [`Game`](#game) | `get, set` |
| `long` | [`Id`](#id) | `get` |
| `string` | [`Name`](#name) | `get, set` |
| `string` | [`Value`](#value) | `get` |
| `int` | [`WeaponId`](#weaponid) | `get, set` |

## Details
### Inheritance
 - [
`IUniqueId`
](../../../../abstractions/IUniqueId.md)
 - [
`AuditFields`
](../../../../../stats/models/AuditFields.md)

### Constructors
#### EFWeapon
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Dtos/ClientHistoryInfo.cs#L14)
```csharp
public EFWeapon()
```

### Properties
#### WeaponId
```csharp
public int WeaponId { get; set; }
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
