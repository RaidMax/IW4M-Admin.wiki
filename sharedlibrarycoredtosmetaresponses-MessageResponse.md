# MessageResponse `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Dtos.Meta.Responses
  SharedLibraryCore.Dtos.Meta.Responses.MessageResponse[[MessageResponse]]
  SharedLibraryCore.Dtos.Meta.Responses.BaseMetaResponse[[BaseMetaResponse]]
  end
SharedLibraryCore.Dtos.Meta.Responses.BaseMetaResponse --> SharedLibraryCore.Dtos.Meta.Responses.MessageResponse
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `string` | [`ClientName`](#clientname)<br>name of the client | `get, set` |
| `Game` | [`GameName`](#gamename)<br>specifies the game the chat occured on | `get, set` |
| `string` | [`HiddenMessage`](#hiddenmessage) | `get` |
| `bool` | [`IsHidden`](#ishidden) | `get, set` |
| `bool` | [`IsQuickMessage`](#isquickmessage)<br>indicates if the chat message is a quick message phrase | `get, set` |
| `string` | [`Message`](#message) | `get, set` |
| `bool` | [`SentIngame`](#sentingame)<br>indicates if the message was sent ingame | `get, set` |
| `long` | [`ServerId`](#serverid) | `get, set` |
| `string` | [`ServerName`](#servername)<br>hostname of the server | `get, set` |

## Details
### Inheritance
 - [
`BaseMetaResponse`
](./sharedlibrarycoredtosmetaresponses-BaseMetaResponse)

### Constructors
#### MessageResponse
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/Migrations/Postgresql/20180531212903_AddAutomatedOffenseAndRatingHistory.Designer.cs#L18)
```csharp
public MessageResponse()
```

### Properties
#### ServerId
```csharp
public long ServerId { get; set; }
```

#### Message
```csharp
public string Message { get; set; }
```

#### IsHidden
```csharp
public bool IsHidden { get; set; }
```

#### ClientName
```csharp
public string ClientName { get; set; }
```
##### Summary
name of the client

#### ServerName
```csharp
public string ServerName { get; set; }
```
##### Summary
hostname of the server

#### GameName
```csharp
public Game GameName { get; set; }
```
##### Summary
specifies the game the chat occured on

#### IsQuickMessage
```csharp
public bool IsQuickMessage { get; set; }
```
##### Summary
indicates if the chat message is a quick message phrase

#### SentIngame
```csharp
public bool SentIngame { get; set; }
```
##### Summary
indicates if the message was sent ingame

#### HiddenMessage
```csharp
public string HiddenMessage { get; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
