# AddEFAliasNameMaxLength24 `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph Data.Migrations.Postgresql
  Data.Migrations.Postgresql.AddEFAliasNameMaxLength24[[AddEFAliasNameMaxLength24]]
  end
  subgraph Microsoft.EntityFrameworkCore.Migrations
Microsoft.EntityFrameworkCore.Migrations.Migration[[Migration]]
  end
Microsoft.EntityFrameworkCore.Migrations.Migration --> Data.Migrations.Postgresql.AddEFAliasNameMaxLength24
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
#### AddEFAliasNameMaxLength24
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Dtos/Meta/Requests/BaseClientMetaRequest.cs#L5)
```csharp
public AddEFAliasNameMaxLength24()
```

### Methods
#### Up
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Dtos/Meta/Responses/UpdatedAliasResponse.cs#L19)
```csharp
protected override void Up(MigrationBuilder migrationBuilder)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `MigrationBuilder` | migrationBuilder |   |

#### Down
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Dtos/Meta/Responses/UpdatedAliasResponse.cs#L6)
```csharp
protected override void Down(MigrationBuilder migrationBuilder)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `MigrationBuilder` | migrationBuilder |   |

#### BuildTargetModel
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Dtos/Meta/Requests/BaseClientMetaRequest.cs#L5)
```csharp
protected override void BuildTargetModel(ModelBuilder modelBuilder)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `ModelBuilder` | modelBuilder |   |

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
