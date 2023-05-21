# IPluginV2 `Public interface`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Interfaces
  SharedLibraryCore.Interfaces.IPluginV2[[IPluginV2]]
  class SharedLibraryCore.Interfaces.IPluginV2 interfaceStyle;
  SharedLibraryCore.Interfaces.IModularAssembly[[IModularAssembly]]
  class SharedLibraryCore.Interfaces.IModularAssembly interfaceStyle;
  end
SharedLibraryCore.Interfaces.IModularAssembly --> SharedLibraryCore.Interfaces.IPluginV2
```

## Members
### Methods
#### Public Static methods
| Returns | Name |
| --- | --- |
| `void` | [`RegisterDependencies`](#registerdependencies)(`IServiceCollection` serviceProvider) |

## Details
### Inheritance
 - [
`IModularAssembly`
](./sharedlibrarycoreinterfaces-IModularAssembly)

### Methods
#### RegisterDependencies
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Interfaces/IPluginV2.cs#L9)
```csharp
public static void RegisterDependencies(IServiceCollection serviceProvider)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `IServiceCollection` | serviceProvider |   |

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
