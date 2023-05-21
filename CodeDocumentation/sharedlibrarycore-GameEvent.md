# GameEvent `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore
  SharedLibraryCore.GameEvent[[GameEvent]]
  end
  subgraph SharedLibraryCore.Events
  SharedLibraryCore.Events.CoreEvent[[CoreEvent]]
  class SharedLibraryCore.Events.CoreEvent abstractStyle;
  end
SharedLibraryCore.Events.CoreEvent --> SharedLibraryCore.GameEvent
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `object` | [`Extra`](#extra) | `get, set` |
| `EventFailReason` | [`FailReason`](#failreason) | `get, set` |
| `bool` | [`Failed`](#failed) | `get` |
| `Nullable`&lt;`long`&gt; | [`GameTime`](#gametime)<br>Specifies the game time offset as printed in the log | `get, set` |
| [`EFClient`](./sharedlibrarycoredatabasemodels-EFClient) | [`ImpersonationOrigin`](#impersonationorigin) | `get, set` |
| `long` | [`IncrementalId`](#incrementalid) | `get` |
| `bool` | [`IsBlocking`](#isblocking)<br>Indicates if the event should block until it is complete | `get, set` |
| `bool` | [`IsRemote`](#isremote) | `get, set` |
| `List`&lt;`string`&gt; | [`Output`](#output) | `get, set` |
| `EventRequiredEntity` | [`RequiredEntity`](#requiredentity) | `get, set` |
| `string` | [`Subtype`](#subtype)<br>suptype of the event for more detailed classification | `get, set` |
| `DateTime` | [`Time`](#time) | `get, set` |
| `string` | [`TypeName`](#typename) | `get` |

### Methods
#### Protected  methods
| Returns | Name |
| --- | --- |
| `void` | [`Finalize`](#finalize)() |

#### Public  methods
| Returns | Name |
| --- | --- |
| `void` | [`Complete`](#complete)() |
| `Task`&lt;[`GameEvent`](sharedlibrarycore-GameEvent)&gt; | [`WaitAsync`](#waitasync-12)(`...`) |

## Details
### Inheritance
 - [
`CoreEvent`
](./sharedlibrarycoreevents-CoreEvent)

### Nested types
#### Enums
 - `EventFailReason`
 - `EventRequiredEntity`
 - `EventSource`
 - `EventType`

### Constructors
#### GameEvent
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/IW4MServer.cs#L1017)
```csharp
public GameEvent()
```

### Methods
#### Finalize
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/IW4MServer.cs#L1032)
```csharp
protected override void Finalize()
```

#### Complete
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/IW4MServer.cs#L1754)
```csharp
public void Complete()
```

#### WaitAsync [1/2]
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/IW4MServer.cs#L1755)
```csharp
public async Task<GameEvent> WaitAsync()
```

#### WaitAsync [2/2]
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/ApplicationManager.cs#L48)
```csharp
public async Task<GameEvent> WaitAsync(TimeSpan timeSpan, CancellationToken token)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `TimeSpan` | timeSpan |   |
| `CancellationToken` | token |   |

##### Summary
asynchronously wait for GameEvent to be processed

##### Returns
waitable task

### Properties
#### TypeName
```csharp
public string TypeName { get; }
```

#### Subtype
```csharp
public string Subtype { get; set; }
```
##### Summary
suptype of the event for more detailed classification

#### RequiredEntity
```csharp
public EventRequiredEntity RequiredEntity { get; set; }
```

#### GameTime
```csharp
public Nullable<long> GameTime { get; set; }
```
##### Summary
Specifies the game time offset as printed in the log

#### ImpersonationOrigin
```csharp
public EFClient ImpersonationOrigin { get; set; }
```

#### IsRemote
```csharp
public bool IsRemote { get; set; }
```

#### Extra
```csharp
public object Extra { get; set; }
```

#### Time
```csharp
public DateTime Time { get; set; }
```

#### IncrementalId
```csharp
public long IncrementalId { get; }
```

#### FailReason
```csharp
public EventFailReason FailReason { get; set; }
```

#### Failed
```csharp
public bool Failed { get; }
```

#### Output
```csharp
public List<string> Output { get; set; }
```

#### IsBlocking
```csharp
public bool IsBlocking { get; set; }
```
##### Summary
Indicates if the event should block until it is complete

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
