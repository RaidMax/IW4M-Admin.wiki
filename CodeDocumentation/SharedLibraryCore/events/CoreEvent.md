# CoreEvent `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Events
  SharedLibraryCore.Events.CoreEvent[[CoreEvent]]
  class SharedLibraryCore.Events.CoreEvent abstractStyle;
  end
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `Nullable`&lt;`Guid`&gt; | [`CorrelationId`](#correlationid) | `get, init` |
| `DateTimeOffset` | [`CreatedAt`](#createdat) | `get` |
| `Guid` | [`Id`](#id) | `get` |
| `Nullable`&lt;`DateTimeOffset`&gt; | [`ProcessedAt`](#processedat) | `get, set` |
| `object` | [`Source`](#source) | `get, init` |

## Details
### Constructors
#### CoreEvent
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Events/CoreEvent.cs#L7)
```csharp
protected CoreEvent()
```

### Properties
#### Id
```csharp
public Guid Id { get; }
```

#### CorrelationId
```csharp
public Nullable<Guid> CorrelationId { get; init; }
```

#### Source
```csharp
public object Source { get; init; }
```

#### CreatedAt
```csharp
public DateTimeOffset CreatedAt { get; }
```

#### ProcessedAt
```csharp
public Nullable<DateTimeOffset> ProcessedAt { get; set; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
