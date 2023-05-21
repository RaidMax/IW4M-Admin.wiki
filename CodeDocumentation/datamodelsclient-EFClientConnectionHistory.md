# EFClientConnectionHistory `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph Data.Models.Client
  Data.Models.Client.EFClientConnectionHistory[[EFClientConnectionHistory]]
  end
  subgraph Stats.Models
  Stats.Models.AuditFields[[AuditFields]]
  end
Stats.Models.AuditFields --> Data.Models.Client.EFClientConnectionHistory
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| [`EFClient`](./datamodelsclient-EFClient) | [`Client`](#client) | `get, set` |
| `long` | [`ClientConnectionId`](#clientconnectionid) | `get, set` |
| `int` | [`ClientId`](#clientid) | `get, set` |
| `ConnectionType` | [`ConnectionType`](#connectiontype) | `get, set` |
| [`EFServer`](./datamodelsserver-EFServer) | [`Server`](#server) | `get, set` |
| `long` | [`ServerId`](#serverid) | `get, set` |

## Details
### Inheritance
 - [
`AuditFields`
](./statsmodels-AuditFields)

### Constructors
#### EFClientConnectionHistory
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/IW4MServer.cs#L16707566)
```csharp
public EFClientConnectionHistory()
```

### Properties
#### ClientConnectionId
```csharp
public long ClientConnectionId { get; set; }
```

#### ClientId
```csharp
public int ClientId { get; set; }
```

#### Client
```csharp
public EFClient Client { get; set; }
```

#### ServerId
```csharp
public long ServerId { get; set; }
```

#### Server
```csharp
public EFServer Server { get; set; }
```

#### ConnectionType
```csharp
public ConnectionType ConnectionType { get; set; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
