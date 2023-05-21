# CommandArgument `Public class`

## Description
Holds information about command args

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Commands
  SharedLibraryCore.Commands.CommandArgument[[CommandArgument]]
  end
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `string` | [`Name`](#name)<br>Name of the argument | `get, set` |
| `bool` | [`Required`](#required)<br>Indicates if the argument is required | `get, set` |

## Details
### Summary
Holds information about command args

### Constructors
#### CommandArgument
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/Migrations/MySql/20180902035612_AddFractionAndIsKill.Designer.cs#L16)
```csharp
public CommandArgument()
```

### Properties
#### Name
```csharp
public string Name { get; set; }
```
##### Summary
Name of the argument

#### Required
```csharp
public bool Required { get; set; }
```
##### Summary
Indicates if the argument is required

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
