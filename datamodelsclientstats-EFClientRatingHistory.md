# EFClientRatingHistory `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph Data.Models.Client.Stats
  Data.Models.Client.Stats.EFClientRatingHistory[[EFClientRatingHistory]]
  end
  subgraph Data.Models
  Data.Models.SharedEntity[[SharedEntity]]
  end
Data.Models.SharedEntity --> Data.Models.Client.Stats.EFClientRatingHistory
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| [`EFClient`](./datamodelsclient-EFClient) | [`Client`](#client) | `get, set` |
| `int` | [`ClientId`](#clientid) | `get, set` |
| `int` | [`RatingHistoryId`](#ratinghistoryid) | `get, set` |
| `ICollection`&lt;[`EFRating`](./datamodelsclientstats-EFRating)&gt; | [`Ratings`](#ratings) | `get, set` |

## Details
### Inheritance
 - [
`SharedEntity`
](./datamodels-SharedEntity)

### Constructors
#### EFClientRatingHistory
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Events/Management/ClientPenaltyEvent.cs#L8)
```csharp
public EFClientRatingHistory()
```

### Properties
#### RatingHistoryId
```csharp
public int RatingHistoryId { get; set; }
```

#### ClientId
```csharp
public int ClientId { get; set; }
```

#### Client
```csharp
public virtual EFClient Client { get; set; }
```

#### Ratings
```csharp
public virtual ICollection<EFRating> Ratings { get; set; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
