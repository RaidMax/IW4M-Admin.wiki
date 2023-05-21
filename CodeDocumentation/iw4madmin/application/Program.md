# Program `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph IW4MAdmin.Application
  IW4MAdmin.Application.Program[[Program]]
  end
```

## Members
### Properties
#### Public Static properties
| Type | Name | Methods |
| --- | --- | --- |
| [`BuildNumber`](../../sharedlibrarycore/helpers/BuildNumber.md) | [`Version`](#version) | `get` |

### Methods
#### Public Static methods
| Returns | Name |
| --- | --- |
| `Task` | [`Main`](#main)(`string``[]` args)<br>entrypoint of the application |

## Details
### Constructors
#### Program
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Server.cs#L159)
```csharp
public Program()
```

### Methods
#### Main
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Server.cs#L148)
```csharp
public static async Task Main(string[] args)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string``[]` | args |   |

##### Summary
entrypoint of the application

##### Returns


### Properties
#### Version
```csharp
public static BuildNumber Version { get; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
