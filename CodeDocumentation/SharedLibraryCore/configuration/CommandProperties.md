# CommandProperties `Public class`

## Description
Config driven command properties

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Configuration
  SharedLibraryCore.Configuration.CommandProperties[[CommandProperties]]
  end
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `string` | [`Alias`](#alias)<br>Alias of this command | `get, set` |
| `bool` | [`AllowImpersonation`](#allowimpersonation)<br>Indicates if the command can be run by another user (impersonation) | `get, set` |
| `Permission` | [`MinimumPermission`](#minimumpermission)<br>Specifies the minimum permission level needed to execute the | `get, set` |
| `string` | [`Name`](#name)<br>Specifies the command name | `get, set` |
| `Game``[]` | [`SupportedGames`](#supportedgames)<br>Specifies the games supporting the functionality of the command | `get, set` |

## Details
### Summary
Config driven command properties

### Constructors
#### CommandProperties
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Configuration/CommandProperties.cs#L39)
```csharp
public CommandProperties()
```

### Properties
#### Name
```csharp
public string Name { get; set; }
```
##### Summary
Specifies the command name

#### Alias
```csharp
public string Alias { get; set; }
```
##### Summary
Alias of this command

#### MinimumPermission
```csharp
public Permission MinimumPermission { get; set; }
```
##### Summary
Specifies the minimum permission level needed to execute the

#### AllowImpersonation
```csharp
public bool AllowImpersonation { get; set; }
```
##### Summary
Indicates if the command can be run by another user (impersonation)

#### SupportedGames
```csharp
public Game SupportedGames { get; set; }
```
##### Summary
Specifies the games supporting the functionality of the command

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
