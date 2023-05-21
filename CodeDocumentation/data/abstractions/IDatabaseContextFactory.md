# IDatabaseContextFactory `Public interface`

## Description
describes the capabilities of the database context factory

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph Data.Abstractions
  Data.Abstractions.IDatabaseContextFactory[[IDatabaseContextFactory]]
  class Data.Abstractions.IDatabaseContextFactory interfaceStyle;
  end
```

## Members
### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| [`DatabaseContext`](../context/DatabaseContext.md) | [`CreateContext`](#createcontext)(`Nullable`&lt;`bool`&gt; enableTracking) |

## Details
### Summary
describes the capabilities of the database context factory

### Methods
#### CreateContext
```csharp
public DatabaseContext CreateContext(Nullable<bool> enableTracking)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `Nullable`&lt;`bool`&gt; | enableTracking |   |

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
