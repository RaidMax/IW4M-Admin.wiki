# AsyncResult `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph IW4MAdmin.Application.Misc
  IW4MAdmin.Application.Misc.AsyncResult[[AsyncResult]]
  end
  subgraph System
System.IAsyncResult[[IAsyncResult]]
  end
System.IAsyncResult --> IW4MAdmin.Application.Misc.AsyncResult
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `object` | [`AsyncState`](#asyncstate) | `get, set` |
| `WaitHandle` | [`AsyncWaitHandle`](#asyncwaithandle) | `get, set` |
| `bool` | [`CompletedSynchronously`](#completedsynchronously) | `get, set` |
| `bool` | [`IsCompleted`](#iscompleted) | `get, set` |

## Details
### Inheritance
 - `IAsyncResult`

### Constructors
#### AsyncResult
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/PartialEntities/EFClient.cs#L100)
```csharp
public AsyncResult()
```

### Properties
#### AsyncState
```csharp
public object AsyncState { get; set; }
```

#### AsyncWaitHandle
```csharp
public WaitHandle AsyncWaitHandle { get; set; }
```

#### CompletedSynchronously
```csharp
public bool CompletedSynchronously { get; set; }
```

#### IsCompleted
```csharp
public bool IsCompleted { get; set; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
