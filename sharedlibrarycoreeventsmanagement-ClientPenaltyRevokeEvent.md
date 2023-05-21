# ClientPenaltyRevokeEvent `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Events.Management
  SharedLibraryCore.Events.Management.ClientPenaltyRevokeEvent[[ClientPenaltyRevokeEvent]]
  SharedLibraryCore.Events.Management.ClientPenaltyEvent[[ClientPenaltyEvent]]
  end
SharedLibraryCore.Events.Management.ClientPenaltyEvent --> SharedLibraryCore.Events.Management.ClientPenaltyRevokeEvent
```

## Details
### Inheritance
 - [
`ClientPenaltyEvent`
](./sharedlibrarycoreeventsmanagement-ClientPenaltyEvent)

### Constructors
#### ClientPenaltyRevokeEvent
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/Models/Client/Stats/EFClientStatistics.cs#L23)
```csharp
public ClientPenaltyRevokeEvent()
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
