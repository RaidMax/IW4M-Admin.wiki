# PostgresqlDatabaseContextModelSnapshot `Internal class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph Data.Migrations.Postgresql
  Data.Migrations.Postgresql.PostgresqlDatabaseContextModelSnapshot[[PostgresqlDatabaseContextModelSnapshot]]
  end
  subgraph Microsoft.EntityFrameworkCore.Infrastructure
Microsoft.EntityFrameworkCore.Infrastructure.ModelSnapshot[[ModelSnapshot]]
  end
Microsoft.EntityFrameworkCore.Infrastructure.ModelSnapshot --> Data.Migrations.Postgresql.PostgresqlDatabaseContextModelSnapshot
```

## Members
### Methods
#### Protected  methods
| Returns | Name |
| --- | --- |
| `void` | [`BuildModel`](#buildmodel)(`ModelBuilder` modelBuilder) |

## Details
### Inheritance
 - `ModelSnapshot`

### Constructors
#### PostgresqlDatabaseContextModelSnapshot
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Configuration/ServerConfiguration.cs#L35)
```csharp
public PostgresqlDatabaseContextModelSnapshot()
```

### Methods
#### BuildModel
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Configuration/ServerConfiguration.cs#L32)
```csharp
protected override void BuildModel(ModelBuilder modelBuilder)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `ModelBuilder` | modelBuilder |   |

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
