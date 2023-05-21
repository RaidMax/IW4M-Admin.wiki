# AddIndexToEFRankingHistoryCreatedDatetime `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph Data.Migrations.Postgresql
  Data.Migrations.Postgresql.AddIndexToEFRankingHistoryCreatedDatetime[[AddIndexToEFRankingHistoryCreatedDatetime]]
  end
  subgraph Microsoft.EntityFrameworkCore.Migrations
Microsoft.EntityFrameworkCore.Migrations.Migration[[Migration]]
  end
Microsoft.EntityFrameworkCore.Migrations.Migration --> Data.Migrations.Postgresql.AddIndexToEFRankingHistoryCreatedDatetime
```

## Members
### Methods
#### Protected  methods
| Returns | Name |
| --- | --- |
| `void` | [`BuildTargetModel`](#buildtargetmodel)(`ModelBuilder` modelBuilder) |
| `void` | [`Down`](#down)(`MigrationBuilder` migrationBuilder) |
| `void` | [`Up`](#up)(`MigrationBuilder` migrationBuilder) |

## Details
### Inheritance
 - `Migration`

### Constructors
#### AddIndexToEFRankingHistoryCreatedDatetime
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Configuration/QuickMessageConfiguration.cs#L8)
```csharp
public AddIndexToEFRankingHistoryCreatedDatetime()
```

### Methods
#### Up
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Configuration/MapConfiguration.cs#L6)
```csharp
protected override void Up(MigrationBuilder migrationBuilder)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `MigrationBuilder` | migrationBuilder |   |

#### Down
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Configuration/MapConfiguration.cs#L6)
```csharp
protected override void Down(MigrationBuilder migrationBuilder)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `MigrationBuilder` | migrationBuilder |   |

#### BuildTargetModel
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/Migrations/Postgresql/20220609135210_AddIndexToEFRankingHistoryCreatedDatetime.Designer.cs#L19)
```csharp
protected override void BuildTargetModel(ModelBuilder modelBuilder)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `ModelBuilder` | modelBuilder |   |

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
