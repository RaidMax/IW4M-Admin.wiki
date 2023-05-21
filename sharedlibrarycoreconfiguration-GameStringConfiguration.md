# GameStringConfiguration `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Configuration
  SharedLibraryCore.Configuration.GameStringConfiguration[[GameStringConfiguration]]
  end
  subgraph System.Collections.Generic
System.Collections.Generic.Dictionary_2[[Dictionary]]
  end
System.Collections.Generic.Dictionary_2 --> SharedLibraryCore.Configuration.GameStringConfiguration
```

## Members
### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `string` | [`GetStringForGame`](#getstringforgame)(`string` key, `Nullable`&lt;`Game`&gt; game) |

## Details
### Inheritance
 - `Dictionary`&lt;`Game`, `Dictionary`&lt;`string`, `string`&gt;&gt;

### Constructors
#### GameStringConfiguration
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/Migrations/Postgresql/20220404192553_AddIndexToSearchableIPToEFAlias.cs#L10)
```csharp
public GameStringConfiguration()
```

### Methods
#### GetStringForGame
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Configuration/GameStringConfiguration.cs#L10)
```csharp
public string GetStringForGame(string key, Nullable<Game> game)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | key |   |
| `Nullable`&lt;`Game`&gt; | game |   |

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
