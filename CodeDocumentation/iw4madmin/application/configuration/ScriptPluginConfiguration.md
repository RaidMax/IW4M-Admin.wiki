# ScriptPluginConfiguration `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph IW4MAdmin.Application.Configuration
  IW4MAdmin.Application.Configuration.ScriptPluginConfiguration[[ScriptPluginConfiguration]]
  end
  subgraph SharedLibraryCore.Interfaces
  SharedLibraryCore.Interfaces.IBaseConfiguration[[IBaseConfiguration]]
  class SharedLibraryCore.Interfaces.IBaseConfiguration interfaceStyle;
  end
  subgraph System.Collections.Generic
System.Collections.Generic.Dictionary_2[[Dictionary]]
  end
SharedLibraryCore.Interfaces.IBaseConfiguration --> IW4MAdmin.Application.Configuration.ScriptPluginConfiguration
System.Collections.Generic.Dictionary_2 --> IW4MAdmin.Application.Configuration.ScriptPluginConfiguration
```

## Members
### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| [`IBaseConfiguration`](../../../sharedlibrarycore/interfaces/IBaseConfiguration.md) | [`Generate`](#generate)() |
| `string` | [`Name`](#name)() |

## Details
### Inheritance
 - [
`IBaseConfiguration`
](../../../sharedlibrarycore/interfaces/IBaseConfiguration.md)
 - `Dictionary`&lt;`string`, `Dictionary`&lt;`string`, `object`&gt;&gt;

### Constructors
#### ScriptPluginConfiguration
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/Models/Zombie/ZombieRoundClientStat.cs#L11)
```csharp
public ScriptPluginConfiguration()
```

### Methods
#### Name
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Configuration/ScriptPluginConfiguration.cs#L8)
```csharp
public virtual string Name()
```

#### Generate
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Configuration/ScriptPluginConfiguration.cs#L11)
```csharp
public virtual IBaseConfiguration Generate()
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
