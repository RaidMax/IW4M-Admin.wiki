# ConfigurationMigration `Internal class`

## Description
helps facilitate the migration of configs from one version and or location
            to another

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph IW4MAdmin.Application.Migration
  IW4MAdmin.Application.Migration.ConfigurationMigration[[ConfigurationMigration]]
  end
```

## Members
### Methods
#### Public Static methods
| Returns | Name |
| --- | --- |
| `void` | [`CheckDirectories`](#checkdirectories)()<br>ensures required directories are created |
| `void` | [`ModifyLogPath020919`](#modifylogpath020919)([`ServerConfiguration`](../../../sharedlibrarycore/configuration/ServerConfiguration.md) config) |
| `void` | [`MoveConfigFolder10518`](#moveconfigfolder10518)(`ILogger` log)<br>moves existing configs from the root folder into a configs folder |
| `void` | [`RemoveObsoletePlugins20210322`](#removeobsoleteplugins20210322)() |

## Details
### Summary
helps facilitate the migration of configs from one version and or location
            to another

### Constructors
#### ConfigurationMigration
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/Models/EFPenalty.cs#L45)
```csharp
public ConfigurationMigration()
```

### Methods
#### CheckDirectories
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Migration/ConfigurationMigration.cs#L19)
```csharp
public static void CheckDirectories()
```
##### Summary
ensures required directories are created

#### MoveConfigFolder10518
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Migration/ConfigurationMigration.cs#L45)
```csharp
public static void MoveConfigFolder10518(ILogger log)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `ILogger` | log |   |

##### Summary
moves existing configs from the root folder into a configs folder

#### ModifyLogPath020919
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Migration/ConfigurationMigration.cs#L81)
```csharp
public static void ModifyLogPath020919(ServerConfiguration config)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`ServerConfiguration`](../../../sharedlibrarycore/configuration/ServerConfiguration.md) | config |   |

#### RemoveObsoletePlugins20210322
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Migration/ConfigurationMigration.cs#L90)
```csharp
public static void RemoveObsoletePlugins20210322()
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
