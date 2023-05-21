# AdministeredPenaltyResponse `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Dtos.Meta.Responses
  SharedLibraryCore.Dtos.Meta.Responses.AdministeredPenaltyResponse[[AdministeredPenaltyResponse]]
  SharedLibraryCore.Dtos.Meta.Responses.ReceivedPenaltyResponse[[ReceivedPenaltyResponse]]
  end
SharedLibraryCore.Dtos.Meta.Responses.ReceivedPenaltyResponse --> SharedLibraryCore.Dtos.Meta.Responses.AdministeredPenaltyResponse
```

## Details
### Inheritance
 - [
`ReceivedPenaltyResponse`
](./sharedlibrarycoredtosmetaresponses-ReceivedPenaltyResponse)

### Constructors
#### AdministeredPenaltyResponse
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/Migrations/Sqlite/20220329163928_AddConnectionInterruptedToEFServerSnapshot.cs#L10)
```csharp
public AdministeredPenaltyResponse()
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
