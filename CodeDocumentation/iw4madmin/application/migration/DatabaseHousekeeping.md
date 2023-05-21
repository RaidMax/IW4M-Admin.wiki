# DatabaseHousekeeping `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph IW4MAdmin.Application.Migration
  IW4MAdmin.Application.Migration.DatabaseHousekeeping[[DatabaseHousekeeping]]
  end
```

## Members
### Methods
#### Public Static methods
| Returns | Name |
| --- | --- |
| `Task` | [`RemoveOldRatings`](#removeoldratings)([`IDatabaseContextFactory`](../../../data/abstractions/IDatabaseContextFactory.md) contextFactory, `CancellationToken` token) |

## Details
### Methods
#### RemoveOldRatings
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/Models/EFPenalty.cs#L46)
```csharp
public static async Task RemoveOldRatings(IDatabaseContextFactory contextFactory, CancellationToken token)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`IDatabaseContextFactory`](../../../data/abstractions/IDatabaseContextFactory.md) | contextFactory |   |
| `CancellationToken` | token |   |

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
