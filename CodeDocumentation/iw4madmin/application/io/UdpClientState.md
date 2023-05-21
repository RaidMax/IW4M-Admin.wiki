# UdpClientState `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph IW4MAdmin.Application.IO
  IW4MAdmin.Application.IO.UdpClientState[[UdpClientState]]
  end
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `Queue`&lt;`byte``[]`&gt; | [`AvailableLogData`](#availablelogdata) | `get` |
| `UdpClient` | [`Client`](#client) | `get, set` |
| `SemaphoreSlim` | [`OnAction`](#onaction) | `get` |

### Methods
#### Protected  methods
| Returns | Name |
| --- | --- |
| `void` | [`Finalize`](#finalize)() |

## Details
### Constructors
#### UdpClientState
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/IO/NetworkLogState.cs#L130)
```csharp
public UdpClientState()
```

### Methods
#### Finalize
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/IO/NetworkLogState.cs#L134)
```csharp
protected override void Finalize()
```

### Properties
#### Client
```csharp
public UdpClient Client { get; set; }
```

#### AvailableLogData
```csharp
public Queue<byte> AvailableLogData { get; }
```

#### OnAction
```csharp
public SemaphoreSlim OnAction { get; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
