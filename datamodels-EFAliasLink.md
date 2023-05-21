# EFAliasLink `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph Data.Models
  Data.Models.EFAliasLink[[EFAliasLink]]
  Data.Models.SharedEntity[[SharedEntity]]
  end
Data.Models.SharedEntity --> Data.Models.EFAliasLink
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `int` | [`AliasLinkId`](#aliaslinkid) | `get, set` |
| `ICollection`&lt;[`EFAlias`](./datamodels-EFAlias)&gt; | [`Children`](#children) | `get, set` |
| `ICollection`&lt;[`EFPenalty`](./datamodels-EFPenalty)&gt; | [`ReceivedPenalties`](#receivedpenalties) | `get, set` |

## Details
### Inheritance
 - [
`SharedEntity`
](./datamodels-SharedEntity)

### Constructors
#### EFAliasLink
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/Models/EFAliasLink.cs#L13)
```csharp
public EFAliasLink()
```

### Properties
#### AliasLinkId
```csharp
public int AliasLinkId { get; set; }
```

#### Children
```csharp
public virtual ICollection<EFAlias> Children { get; set; }
```

#### ReceivedPenalties
```csharp
public virtual ICollection<EFPenalty> ReceivedPenalties { get; set; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
