# ClientPenaltyEvent `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Events.Management
  SharedLibraryCore.Events.Management.ClientPenaltyEvent[[ClientPenaltyEvent]]
  SharedLibraryCore.Events.Management.ManagementEvent[[ManagementEvent]]
  end
SharedLibraryCore.Events.Management.ManagementEvent --> SharedLibraryCore.Events.Management.ClientPenaltyEvent
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `EFClient` | [`Client`](#client) | `get, init` |
| `EFPenalty` | [`Penalty`](#penalty) | `get, init` |

## Details
### Inheritance
 - [
`ManagementEvent`
](./sharedlibrarycoreeventsmanagement-ManagementEvent)

### Constructors
#### ClientPenaltyEvent
```csharp
public ClientPenaltyEvent()
```

### Properties
#### Client
```csharp
public EFClient Client { get; init; }
```

#### Penalty
```csharp
public EFPenalty Penalty { get; init; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
