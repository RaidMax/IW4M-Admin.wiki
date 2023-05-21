# MySqlDatabaseContextModelSnapshot `Internal class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph Data.Migrations.MySql
  Data.Migrations.MySql.MySqlDatabaseContextModelSnapshot[[MySqlDatabaseContextModelSnapshot]]
  end
  subgraph Microsoft.EntityFrameworkCore.Infrastructure
Microsoft.EntityFrameworkCore.Infrastructure.ModelSnapshot[[ModelSnapshot]]
  end
Microsoft.EntityFrameworkCore.Infrastructure.ModelSnapshot --> Data.Migrations.MySql.MySqlDatabaseContextModelSnapshot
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
#### MySqlDatabaseContextModelSnapshot
```csharp
public MySqlDatabaseContextModelSnapshot()
```

### Methods
#### BuildModel
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/Migrations/MySql/MySqlDatabaseContextModelSnapshot.cs#L16)
```csharp
protected override void BuildModel(ModelBuilder modelBuilder)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `ModelBuilder` | modelBuilder |   |

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
