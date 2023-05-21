# GameLogReaderFactory `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph IW4MAdmin.Application.Factories
  IW4MAdmin.Application.Factories.GameLogReaderFactory[[GameLogReaderFactory]]
  end
  subgraph SharedLibraryCore.Interfaces
  SharedLibraryCore.Interfaces.IGameLogReaderFactory[[IGameLogReaderFactory]]
  class SharedLibraryCore.Interfaces.IGameLogReaderFactory interfaceStyle;
  end
SharedLibraryCore.Interfaces.IGameLogReaderFactory --> IW4MAdmin.Application.Factories.GameLogReaderFactory
```

## Members
### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| [`IGameLogReader`](./sharedlibrarycoreinterfaces-IGameLogReader) | [`CreateGameLogReader`](#creategamelogreader)(`Uri``[]` logUris, [`IEventParser`](./sharedlibrarycoreinterfaces-IEventParser) eventParser) |

## Details
### Inheritance
 - [
`IGameLogReaderFactory`
](./sharedlibrarycoreinterfaces-IGameLogReaderFactory)

### Constructors
#### GameLogReaderFactory
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Factories/GameLogReaderFactory.cs#L13)
```csharp
public GameLogReaderFactory(IServiceProvider serviceProvider)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `IServiceProvider` | serviceProvider |   |

### Methods
#### CreateGameLogReader
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Factories/GameLogReaderFactory.cs#L19)
```csharp
public virtual IGameLogReader CreateGameLogReader(Uri[] logUris, IEventParser eventParser)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `Uri``[]` | logUris |   |
| [`IEventParser`](./sharedlibrarycoreinterfaces-IEventParser) | eventParser |   |

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
