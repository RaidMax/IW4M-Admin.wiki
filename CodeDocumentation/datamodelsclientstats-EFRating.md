# EFRating `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph Data.Models.Client.Stats
  Data.Models.Client.Stats.EFRating[[EFRating]]
  end
  subgraph Data.Models
  Data.Models.SharedEntity[[SharedEntity]]
  end
Data.Models.SharedEntity --> Data.Models.Client.Stats.EFRating
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `int` | [`ActivityAmount`](#activityamount) | `get, set` |
| `bool` | [`Newest`](#newest) | `get, set` |
| `double` | [`Performance`](#performance) | `get, set` |
| `int` | [`Ranking`](#ranking) | `get, set` |
| [`EFClientRatingHistory`](./datamodelsclientstats-EFClientRatingHistory) | [`RatingHistory`](#ratinghistory) | `get, set` |
| `int` | [`RatingHistoryId`](#ratinghistoryid) | `get, set` |
| `int` | [`RatingId`](#ratingid) | `get, set` |
| [`EFServer`](./datamodelsserver-EFServer) | [`Server`](#server) | `get, set` |
| `Nullable`&lt;`long`&gt; | [`ServerId`](#serverid) | `get, set` |
| `DateTime` | [`When`](#when) | `get, set` |

## Details
### Inheritance
 - [
`SharedEntity`
](./datamodels-SharedEntity)

### Constructors
#### EFRating
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Dtos/AuditInfo.cs#L27)
```csharp
public EFRating()
```

### Properties
#### RatingId
```csharp
public int RatingId { get; set; }
```

#### RatingHistoryId
```csharp
public int RatingHistoryId { get; set; }
```

#### RatingHistory
```csharp
public virtual EFClientRatingHistory RatingHistory { get; set; }
```

#### ServerId
```csharp
public Nullable<long> ServerId { get; set; }
```

#### Server
```csharp
public virtual EFServer Server { get; set; }
```

#### Performance
```csharp
public double Performance { get; set; }
```

#### Ranking
```csharp
public int Ranking { get; set; }
```

#### Newest
```csharp
public bool Newest { get; set; }
```

#### ActivityAmount
```csharp
public int ActivityAmount { get; set; }
```

#### When
```csharp
public DateTime When { get; set; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
