# EFPenaltyIdentifier `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph Data.Models
  Data.Models.EFPenaltyIdentifier[[EFPenaltyIdentifier]]
  end
  subgraph Stats.Models
  Stats.Models.AuditFields[[AuditFields]]
  end
Stats.Models.AuditFields --> Data.Models.EFPenaltyIdentifier
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `Nullable`&lt;`int`&gt; | [`IPv4Address`](#ipv4address) | `get, set` |
| `long` | [`NetworkId`](#networkid) | `get, set` |
| [`EFPenalty`](./EFPenalty.md) | [`Penalty`](#penalty) | `get, set` |
| `int` | [`PenaltyId`](#penaltyid) | `get, set` |
| `int` | [`PenaltyIdentifierId`](#penaltyidentifierid) | `get, set` |

## Details
### Inheritance
 - [
`AuditFields`
](../../stats/models/AuditFields.md)

### Constructors
#### EFPenaltyIdentifier
```csharp
public EFPenaltyIdentifier()
```

### Properties
#### PenaltyIdentifierId
```csharp
public int PenaltyIdentifierId { get; set; }
```

#### IPv4Address
```csharp
public Nullable<int> IPv4Address { get; set; }
```

#### NetworkId
```csharp
public long NetworkId { get; set; }
```

#### PenaltyId
```csharp
public int PenaltyId { get; set; }
```

#### Penalty
```csharp
public EFPenalty Penalty { get; set; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
