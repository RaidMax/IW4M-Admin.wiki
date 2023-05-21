# IStatusResponse `Public interface`

## Description
describes the collection of data returned from a status query

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Interfaces
  SharedLibraryCore.Interfaces.IStatusResponse[[IStatusResponse]]
  class SharedLibraryCore.Interfaces.IStatusResponse interfaceStyle;
  end
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| [`EFClient`](./sharedlibrarycoredatabasemodels-EFClient)`[]` | [`Clients`](#clients)<br>active clients | `get` |
| `string` | [`GameType`](#gametype)<br>gametype/mode | `get` |
| `string` | [`Hostname`](#hostname)<br>server name | `get` |
| `string` | [`Map`](#map)<br>name of the map | `get` |
| `Nullable`&lt;`int`&gt; | [`MaxClients`](#maxclients)<br>max number of players | `get` |

## Details
### Summary
describes the collection of data returned from a status query

### Properties
#### Map
```csharp
public string Map { get; }
```
##### Summary
name of the map

#### GameType
```csharp
public string GameType { get; }
```
##### Summary
gametype/mode

#### Hostname
```csharp
public string Hostname { get; }
```
##### Summary
server name

#### MaxClients
```csharp
public Nullable<int> MaxClients { get; }
```
##### Summary
max number of players

#### Clients
```csharp
public EFClient Clients { get; }
```
##### Summary
active clients

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
