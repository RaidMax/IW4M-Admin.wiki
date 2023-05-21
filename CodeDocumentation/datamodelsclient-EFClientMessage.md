# EFClientMessage `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph Data.Models.Client
  Data.Models.Client.EFClientMessage[[EFClientMessage]]
  end
  subgraph Data.Models
  Data.Models.SharedEntity[[SharedEntity]]
  end
Data.Models.SharedEntity --> Data.Models.Client.EFClientMessage
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| [`EFClient`](./datamodelsclient-EFClient) | [`Client`](#client) | `get, set` |
| `int` | [`ClientId`](#clientid) | `get, set` |
| `string` | [`Message`](#message) | `get, set` |
| `long` | [`MessageId`](#messageid) | `get, set` |
| `bool` | [`SentIngame`](#sentingame) | `get, set` |
| [`EFServer`](./datamodelsserver-EFServer) | [`Server`](#server) | `get, set` |
| `long` | [`ServerId`](#serverid) | `get, set` |
| `DateTime` | [`TimeSent`](#timesent) | `get, set` |

## Details
### Inheritance
 - [
`SharedEntity`
](./datamodels-SharedEntity)

### Constructors
#### EFClientMessage
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Helpers/InteractionData.cs#L16)
```csharp
public EFClientMessage()
```

### Properties
#### MessageId
```csharp
public long MessageId { get; set; }
```

#### ServerId
```csharp
public long ServerId { get; set; }
```

#### Server
```csharp
public virtual EFServer Server { get; set; }
```

#### ClientId
```csharp
public int ClientId { get; set; }
```

#### Client
```csharp
public virtual EFClient Client { get; set; }
```

#### Message
```csharp
public string Message { get; set; }
```

#### TimeSent
```csharp
public DateTime TimeSent { get; set; }
```

#### SentIngame
```csharp
public bool SentIngame { get; set; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
