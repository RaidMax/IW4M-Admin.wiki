# SqliteDatabaseContext `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph Data.MigrationContext
  Data.MigrationContext.SqliteDatabaseContext[[SqliteDatabaseContext]]
  end
  subgraph Data.Context
  Data.Context.DatabaseContext[[DatabaseContext]]
  class Data.Context.DatabaseContext abstractStyle;
  end
Data.Context.DatabaseContext --> Data.MigrationContext.SqliteDatabaseContext
```

## Members
### Methods
#### Protected  methods
| Returns | Name |
| --- | --- |
| `void` | [`OnConfiguring`](#onconfiguring)(`DbContextOptionsBuilder` optionsBuilder) |

## Details
### Inheritance
 - [
`DatabaseContext`
](../context/DatabaseContext.md)

### Constructors
#### SqliteDatabaseContext [1/2]
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/MigrationContext/SqliteDatabaseContext.cs#L10)
```csharp
public SqliteDatabaseContext()
```

#### SqliteDatabaseContext [2/2]
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Services/ClientService.cs#L709)
```csharp
public SqliteDatabaseContext(DbContextOptions options)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `DbContextOptions` | options |   |

### Methods
#### OnConfiguring
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/MigrationContext/SqliteDatabaseContext.cs#L24)
```csharp
protected override void OnConfiguring(DbContextOptionsBuilder optionsBuilder)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `DbContextOptionsBuilder` | optionsBuilder |   |

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
