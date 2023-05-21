# DatabaseContextFactory `Public class`

## Description
implementation of the IDatabaseContextFactory interface

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph IW4MAdmin.Application.Factories
  IW4MAdmin.Application.Factories.DatabaseContextFactory[[DatabaseContextFactory]]
  end
  subgraph Data.Abstractions
  Data.Abstractions.IDatabaseContextFactory[[IDatabaseContextFactory]]
  class Data.Abstractions.IDatabaseContextFactory interfaceStyle;
  end
Data.Abstractions.IDatabaseContextFactory --> IW4MAdmin.Application.Factories.DatabaseContextFactory
```

## Members
### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| [`DatabaseContext`](../../../data/context/DatabaseContext.md) | [`CreateContext`](#createcontext)(`Nullable`&lt;`bool`&gt; enableTracking) |

## Details
### Summary
implementation of the IDatabaseContextFactory interface

### Inheritance
 - [
`IDatabaseContextFactory`
](../../../data/abstractions/IDatabaseContextFactory.md)

### Constructors
#### DatabaseContextFactory
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Factories/DatabaseContextFactory.cs#L18)
```csharp
public DatabaseContextFactory(ApplicationConfiguration appConfig, DbContextOptions contextOptions)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`ApplicationConfiguration`](../../../sharedlibrarycore/configuration/ApplicationConfiguration.md) | appConfig |   |
| `DbContextOptions` | contextOptions |   |

### Methods
#### CreateContext
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Factories/DatabaseContextFactory.cs#L30)
```csharp
public virtual DatabaseContext CreateContext(Nullable<bool> enableTracking)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `Nullable`&lt;`bool`&gt; | enableTracking |   |

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
