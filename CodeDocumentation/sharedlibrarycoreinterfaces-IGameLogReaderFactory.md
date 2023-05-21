# IGameLogReaderFactory `Public interface`

## Description
factory interface to create game log readers based on the log file uri

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Interfaces
  SharedLibraryCore.Interfaces.IGameLogReaderFactory[[IGameLogReaderFactory]]
  class SharedLibraryCore.Interfaces.IGameLogReaderFactory interfaceStyle;
  end
```

## Members
### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| [`IGameLogReader`](./sharedlibrarycoreinterfaces-IGameLogReader) | [`CreateGameLogReader`](#creategamelogreader)(`Uri``[]` logUris, [`IEventParser`](./sharedlibrarycoreinterfaces-IEventParser) eventParser)<br>generates a new game log reader based on the provided Uri |

## Details
### Summary
factory interface to create game log readers based on the log file uri

### Methods
#### CreateGameLogReader
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Meta/MetaRegistration.cs#L54)
```csharp
public IGameLogReader CreateGameLogReader(Uri[] logUris, IEventParser eventParser)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `Uri``[]` | logUris | collection of log uri used to generate the log reader |
| [`IEventParser`](./sharedlibrarycoreinterfaces-IEventParser) | eventParser | event parser for the log reader |

##### Summary
generates a new game log reader based on the provided Uri

##### Returns


*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
