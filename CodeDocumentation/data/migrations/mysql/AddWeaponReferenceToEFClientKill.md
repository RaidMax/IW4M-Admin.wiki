# AddWeaponReferenceToEFClientKill `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph Data.Migrations.MySql
  Data.Migrations.MySql.AddWeaponReferenceToEFClientKill[[AddWeaponReferenceToEFClientKill]]
  end
  subgraph Microsoft.EntityFrameworkCore.Migrations
Microsoft.EntityFrameworkCore.Migrations.Migration[[Migration]]
  end
Microsoft.EntityFrameworkCore.Migrations.Migration --> Data.Migrations.MySql.AddWeaponReferenceToEFClientKill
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
#### AddWeaponReferenceToEFClientKill
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Utilities.cs#L16707566)
```csharp
public AddWeaponReferenceToEFClientKill()
```

### Methods
#### Up
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Utilities.cs#L16707566)
```csharp
protected override void Up(MigrationBuilder migrationBuilder)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `MigrationBuilder` | migrationBuilder |   |

#### Down
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/Migrations/MySql/20210628153649_AddWeaponReferenceToEFClientKill.cs#L16)
```csharp
protected override void Down(MigrationBuilder migrationBuilder)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `MigrationBuilder` | migrationBuilder |   |

#### BuildTargetModel
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/Migrations/MySql/20210628153649_AddWeaponReferenceToEFClientKill.Designer.cs#L16)
```csharp
protected override void BuildTargetModel(ModelBuilder modelBuilder)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `ModelBuilder` | modelBuilder |   |

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
