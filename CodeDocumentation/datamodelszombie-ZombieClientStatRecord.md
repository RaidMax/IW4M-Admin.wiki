# ZombieClientStatRecord `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph Data.Models.Zombie
  Data.Models.Zombie.ZombieClientStatRecord[[ZombieClientStatRecord]]
  end
  subgraph Data.Models
  Data.Models.DatedRecord[[DatedRecord]]
  end
Data.Models.DatedRecord --> Data.Models.Zombie.ZombieClientStatRecord
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| [`EFClient`](./datamodelsclient-EFClient) | [`Client`](#client) | `get, set` |
| `Nullable`&lt;`int`&gt; | [`ClientId`](#clientid) | `get, set` |
| `string` | [`Name`](#name) | `get, set` |
| [`ZombieRoundClientStat`](./datamodelszombie-ZombieRoundClientStat) | [`Round`](#round) | `get, set` |
| `Nullable`&lt;`long`&gt; | [`RoundId`](#roundid) | `get, set` |
| `string` | [`Type`](#type) | `get, set` |
| `string` | [`Value`](#value) | `get, set` |
| `int` | [`ZombieClientStatRecordId`](#zombieclientstatrecordid) | `get, set` |

## Details
### Inheritance
 - [
`DatedRecord`
](./datamodels-DatedRecord)

### Constructors
#### ZombieClientStatRecord
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/EventParsers/DynamicEventParserConfiguration.cs#L18)
```csharp
public ZombieClientStatRecord()
```

### Properties
#### ZombieClientStatRecordId
```csharp
public int ZombieClientStatRecordId { get; set; }
```

#### Name
```csharp
public string Name { get; set; }
```

#### Type
```csharp
public string Type { get; set; }
```

#### Value
```csharp
public string Value { get; set; }
```

#### ClientId
```csharp
public Nullable<int> ClientId { get; set; }
```

#### Client
```csharp
public virtual EFClient Client { get; set; }
```

#### RoundId
```csharp
public Nullable<long> RoundId { get; set; }
```

#### Round
```csharp
public virtual ZombieRoundClientStat Round { get; set; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
