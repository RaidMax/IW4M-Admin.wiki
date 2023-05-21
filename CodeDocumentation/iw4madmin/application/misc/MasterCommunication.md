# MasterCommunication `Internal class`

## Description
implementation of IMasterCommunication
            talks to the master server

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph IW4MAdmin.Application.Misc
  IW4MAdmin.Application.Misc.MasterCommunication[[MasterCommunication]]
  end
  subgraph SharedLibraryCore.Interfaces
  SharedLibraryCore.Interfaces.IMasterCommunication[[IMasterCommunication]]
  class SharedLibraryCore.Interfaces.IMasterCommunication interfaceStyle;
  end
SharedLibraryCore.Interfaces.IMasterCommunication --> IW4MAdmin.Application.Misc.MasterCommunication
```

## Members
### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `Task` | [`CheckVersion`](#checkversion)()<br>checks for latest version of the application<br>            notifies user if an update is available |
| `Task` | [`RunUploadStatus`](#runuploadstatus)(`CancellationToken` token) |

## Details
### Summary
implementation of IMasterCommunication
            talks to the master server

### Inheritance
 - [
`IMasterCommunication`
](../../../sharedlibrarycore/interfaces/IMasterCommunication.md)

### Constructors
#### MasterCommunication
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Misc/MasterCommunication.cs#L27)
```csharp
public MasterCommunication(ILogger<MasterCommunication> logger, ApplicationConfiguration appConfig, ITranslationLookup translationLookup, IMasterApi apiInstance, IManager manager)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `ILogger`&lt;[`MasterCommunication`](iw4madmin/application/misc/MasterCommunication.md)&gt; | logger |   |
| [`ApplicationConfiguration`](../../../sharedlibrarycore/configuration/ApplicationConfiguration.md) | appConfig |   |
| [`ITranslationLookup`](../../../sharedlibrarycore/interfaces/ITranslationLookup.md) | translationLookup |   |
| [`IMasterApi`](../api/master/IMasterApi.md) | apiInstance |   |
| [`IManager`](../../../sharedlibrarycore/interfaces/IManager.md) | manager |   |

### Methods
#### CheckVersion
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Localization/Layout.cs#L35)
```csharp
public virtual async Task CheckVersion()
```
##### Summary
checks for latest version of the application
            notifies user if an update is available

##### Returns


#### RunUploadStatus
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Localization/Layout.cs#L35)
```csharp
public virtual async Task RunUploadStatus(CancellationToken token)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `CancellationToken` | token |   |

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
