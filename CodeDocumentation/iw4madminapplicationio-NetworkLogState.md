# NetworkLogState `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph IW4MAdmin.Application.IO
  IW4MAdmin.Application.IO.NetworkLogState[[NetworkLogState]]
  end
  subgraph System.Collections.Generic
System.Collections.Generic.Dictionary_2[[Dictionary]]
  end
System.Collections.Generic.Dictionary_2 --> IW4MAdmin.Application.IO.NetworkLogState
```

## Members
### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `bool` | [`EndPointExists`](#endpointexists)(`IPEndPoint` serverEndpoint) |
| `List`&lt;`byte``[]`&gt; | [`GetServerLogData`](#getserverlogdata)(`IPEndPoint` serverEndpoint) |
| `void` | [`QueueServerLogData`](#queueserverlogdata)(`IPEndPoint` serverEndpoint, `byte``[]` data) |
| [`UdpClientState`](./iw4madminapplicationio-UdpClientState) | [`RegisterEndpoint`](#registerendpoint)(`IPEndPoint` serverEndpoint, `IPEndPoint` localEndpoint) |

## Details
### Inheritance
 - `Dictionary`&lt;`IPEndPoint`, [`UdpClientState`](./iw4madminapplicationio-UdpClientState)&gt;

### Constructors
#### NetworkLogState
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/Models/Zombie/ZombieAggregateClientStat.cs#L23)
```csharp
public NetworkLogState()
```

### Methods
#### RegisterEndpoint
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/IO/NetworkLogState.cs#L12)
```csharp
public UdpClientState RegisterEndpoint(IPEndPoint serverEndpoint, IPEndPoint localEndpoint)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `IPEndPoint` | serverEndpoint |   |
| `IPEndPoint` | localEndpoint |   |

#### GetServerLogData
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/IO/NetworkLogState.cs#L37)
```csharp
public List<byte> GetServerLogData(IPEndPoint serverEndpoint)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `IPEndPoint` | serverEndpoint |   |

#### QueueServerLogData
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/IO/NetworkLogState.cs#L16707566)
```csharp
public void QueueServerLogData(IPEndPoint serverEndpoint, byte[] data)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `IPEndPoint` | serverEndpoint |   |
| `byte``[]` | data |   |

#### EndPointExists
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/IO/NetworkLogState.cs#L104)
```csharp
public bool EndPointExists(IPEndPoint serverEndpoint)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `IPEndPoint` | serverEndpoint |   |

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
