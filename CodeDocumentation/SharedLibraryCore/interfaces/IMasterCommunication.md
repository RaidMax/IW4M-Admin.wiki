# IMasterCommunication `Public interface`

## Description
defines the capabilities of the communication to the master server

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Interfaces
  SharedLibraryCore.Interfaces.IMasterCommunication[[IMasterCommunication]]
  class SharedLibraryCore.Interfaces.IMasterCommunication interfaceStyle;
  end
```

## Members
### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `Task` | [`CheckVersion`](#checkversion)()<br>checks the current version of IW4MAdmin against the master version |
| `Task` | [`RunUploadStatus`](#runuploadstatus)(`CancellationToken` token)<br>Sends heart beats to the master |

## Details
### Summary
defines the capabilities of the communication to the master server

### Methods
#### CheckVersion
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/EventParsers/DynamicEventParserConfiguration.cs#L16)
```csharp
public Task CheckVersion()
```
##### Summary
checks the current version of IW4MAdmin against the master version

##### Returns


#### RunUploadStatus
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/EventParsers/DynamicEventParserConfiguration.cs#L17)
```csharp
public Task RunUploadStatus(CancellationToken token)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `CancellationToken` | token | Cancellation token |

##### Summary
Sends heart beats to the master

##### Returns


*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
