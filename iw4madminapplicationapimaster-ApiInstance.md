# ApiInstance `Public class`

## Description
Defines the structure of the IW4MAdmin instance for the master API

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph IW4MAdmin.Application.API.Master
  IW4MAdmin.Application.API.Master.ApiInstance[[ApiInstance]]
  end
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `string` | [`Id`](#id)<br>Unique ID of the instance | `get, set` |
| `List`&lt;[`ApiServer`](./iw4madminapplicationapimaster-ApiServer)&gt; | [`Servers`](#servers)<br>List of servers the instance is monitoring | `get, set` |
| `int` | [`Uptime`](#uptime)<br>Indicates how long the instance has been running | `get, set` |
| [`BuildNumber`](./sharedlibrarycorehelpers-BuildNumber) | [`Version`](#version)<br>Specifies the version of the instance | `get, set` |
| `string` | [`WebfrontUrl`](#webfronturl)<br>Url IW4MAdmin is listening on | `get, set` |

## Details
### Summary
Defines the structure of the IW4MAdmin instance for the master API

### Constructors
#### ApiInstance
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/Models/Misc/EFInboxMessage.cs#L26)
```csharp
public ApiInstance()
```

### Properties
#### Id
```csharp
public string Id { get; set; }
```
##### Summary
Unique ID of the instance

#### Uptime
```csharp
public int Uptime { get; set; }
```
##### Summary
Indicates how long the instance has been running

#### Version
```csharp
public BuildNumber Version { get; set; }
```
##### Summary
Specifies the version of the instance

#### Servers
```csharp
public List<ApiServer> Servers { get; set; }
```
##### Summary
List of servers the instance is monitoring

#### WebfrontUrl
```csharp
public string WebfrontUrl { get; set; }
```
##### Summary
Url IW4MAdmin is listening on

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
