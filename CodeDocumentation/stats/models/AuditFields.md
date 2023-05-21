# AuditFields `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph Stats.Models
  Stats.Models.AuditFields[[AuditFields]]
  end
  subgraph Data.Abstractions
  Data.Abstractions.IAuditFields[[IAuditFields]]
  end
Data.Abstractions.IAuditFields --> Stats.Models.AuditFields
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `DateTime` | [`CreatedDateTime`](#createddatetime) | `get, set` |
| `Nullable`&lt;`DateTime`&gt; | [`UpdatedDateTime`](#updateddatetime) | `get, set` |

## Details
### Inheritance
 - [
`IAuditFields`
](../../data/abstractions/IAuditFields.md)

### Constructors
#### AuditFields
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Misc/MasterCommunication.cs#L30)
```csharp
public AuditFields()
```

### Properties
#### CreatedDateTime
```csharp
public DateTime CreatedDateTime { get; set; }
```

#### UpdatedDateTime
```csharp
public Nullable<DateTime> UpdatedDateTime { get; set; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
