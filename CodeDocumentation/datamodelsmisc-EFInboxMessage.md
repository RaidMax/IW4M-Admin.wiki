# EFInboxMessage `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph Data.Models.Misc
  Data.Models.Misc.EFInboxMessage[[EFInboxMessage]]
  end
  subgraph Stats.Models
  Stats.Models.AuditFields[[AuditFields]]
  end
Stats.Models.AuditFields --> Data.Models.Misc.EFInboxMessage
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| [`EFClient`](./datamodelsclient-EFClient) | [`DestinationClient`](#destinationclient) | `get, set` |
| `int` | [`DestinationClientId`](#destinationclientid) | `get, set` |
| `int` | [`InboxMessageId`](#inboxmessageid) | `get, set` |
| `bool` | [`IsDelivered`](#isdelivered) | `get, set` |
| `string` | [`Message`](#message) | `get, set` |
| [`EFServer`](./datamodelsserver-EFServer) | [`Server`](#server) | `get, set` |
| `Nullable`&lt;`long`&gt; | [`ServerId`](#serverid) | `get, set` |
| [`EFClient`](./datamodelsclient-EFClient) | [`SourceClient`](#sourceclient) | `get, set` |
| `int` | [`SourceClientId`](#sourceclientid) | `get, set` |

## Details
### Inheritance
 - [
`AuditFields`
](./statsmodels-AuditFields)

### Constructors
#### EFInboxMessage
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/API/Master/ApiServer.cs#L17)
```csharp
public EFInboxMessage()
```

### Properties
#### InboxMessageId
```csharp
public int InboxMessageId { get; set; }
```

#### SourceClientId
```csharp
public int SourceClientId { get; set; }
```

#### SourceClient
```csharp
public EFClient SourceClient { get; set; }
```

#### DestinationClientId
```csharp
public int DestinationClientId { get; set; }
```

#### DestinationClient
```csharp
public EFClient DestinationClient { get; set; }
```

#### ServerId
```csharp
public Nullable<long> ServerId { get; set; }
```

#### Server
```csharp
public EFServer Server { get; set; }
```

#### Message
```csharp
public string Message { get; set; }
```

#### IsDelivered
```csharp
public bool IsDelivered { get; set; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
