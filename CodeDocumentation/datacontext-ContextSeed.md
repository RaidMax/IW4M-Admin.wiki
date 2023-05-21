# ContextSeed `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph Data.Context
  Data.Context.ContextSeed[[ContextSeed]]
  end
```

## Members
### Methods
#### Public Static methods
| Returns | Name |
| --- | --- |
| `Task` | [`Seed`](#seed)([`IDatabaseContextFactory`](./dataabstractions-IDatabaseContextFactory) contextFactory, `CancellationToken` token) |

## Details
### Methods
#### Seed
```csharp
public static async Task Seed(IDatabaseContextFactory contextFactory, CancellationToken token)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`IDatabaseContextFactory`](./dataabstractions-IDatabaseContextFactory) | contextFactory |   |
| `CancellationToken` | token |   |

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
