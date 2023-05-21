# InteractionRegistration `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph IW4MAdmin.Application.Misc
  IW4MAdmin.Application.Misc.InteractionRegistration[[InteractionRegistration]]
  end
  subgraph SharedLibraryCore.Interfaces
  SharedLibraryCore.Interfaces.IInteractionRegistration[[IInteractionRegistration]]
  class SharedLibraryCore.Interfaces.IInteractionRegistration interfaceStyle;
  end
SharedLibraryCore.Interfaces.IInteractionRegistration --> IW4MAdmin.Application.Misc.InteractionRegistration
```

## Members
### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `Task`&lt;`IEnumerable`&lt;[`IInteractionData`](../../../sharedlibrarycore/interfaces/IInteractionData.md)&gt;&gt; | [`GetInteractions`](#getinteractions)(`string` interactionPrefix, `Nullable`&lt;`int`&gt; clientId, `Nullable`&lt;`Game`&gt; game, `CancellationToken` token) |
| `Task`&lt;`string`&gt; | [`ProcessInteraction`](#processinteraction)(`string` interactionId, `int` originId, `Nullable`&lt;`int`&gt; targetId, `Nullable`&lt;`Game`&gt; game, `IDictionary`&lt;`string`, `string`&gt; meta, `CancellationToken` token) |
| `void` | [`RegisterInteraction`](#registerinteraction)(`string` interactionName, `Func`&lt;`Nullable`&lt;`int`&gt;, `Nullable`&lt;`Game`&gt;, `CancellationToken`, `Task`&lt;[`IInteractionData`](../../../sharedlibrarycore/interfaces/IInteractionData.md)&gt;&gt; interactionRegistration) |
| `void` | [`RegisterScriptInteraction`](#registerscriptinteraction)(`string` interactionName, `string` source, `Delegate` interactionRegistration) |
| `void` | [`UnregisterInteraction`](#unregisterinteraction)(`string` interactionName) |

## Details
### Inheritance
 - [
`IInteractionRegistration`
](../../../sharedlibrarycore/interfaces/IInteractionRegistration.md)

### Constructors
#### InteractionRegistration
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Misc/InteractionRegistration.cs#L22)
```csharp
public InteractionRegistration(ILogger<InteractionRegistration> logger, IServiceProvider serviceProvider)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `ILogger`&lt;[`InteractionRegistration`](iw4madmin/application/misc/InteractionRegistration.md)&gt; | logger |   |
| `IServiceProvider` | serviceProvider |   |

### Methods
#### RegisterScriptInteraction
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Misc/InteractionRegistration.cs#L16707566)
```csharp
public virtual void RegisterScriptInteraction(string interactionName, string source, Delegate interactionRegistration)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | interactionName |   |
| `string` | source |   |
| `Delegate` | interactionRegistration |   |

#### RegisterInteraction
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Misc/InteractionRegistration.cs#L62)
```csharp
public virtual void RegisterInteraction(string interactionName, Func<Nullable<int>, Nullable<Game>, CancellationToken, Task<IInteractionData>> interactionRegistration)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | interactionName |   |
| `Func`&lt;`Nullable`&lt;`int`&gt;, `Nullable`&lt;`Game`&gt;, `CancellationToken`, `Task`&lt;[`IInteractionData`](../../../sharedlibrarycore/interfaces/IInteractionData.md)&gt;&gt; | interactionRegistration |   |

#### UnregisterInteraction
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Misc/InteractionRegistration.cs#L76)
```csharp
public virtual void UnregisterInteraction(string interactionName)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | interactionName |   |

#### GetInteractions
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/PartialEntities/EFClient.cs#L452)
```csharp
public virtual async Task<IEnumerable<IInteractionData>> GetInteractions(string interactionPrefix, Nullable<int> clientId, Nullable<Game> game, CancellationToken token)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | interactionPrefix |   |
| `Nullable`&lt;`int`&gt; | clientId |   |
| `Nullable`&lt;`Game`&gt; | game |   |
| `CancellationToken` | token |   |

#### ProcessInteraction
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/PartialEntities/EFClient.cs#L487)
```csharp
public virtual async Task<string> ProcessInteraction(string interactionId, int originId, Nullable<int> targetId, Nullable<Game> game, IDictionary<string, string> meta, CancellationToken token)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | interactionId |   |
| `int` | originId |   |
| `Nullable`&lt;`int`&gt; | targetId |   |
| `Nullable`&lt;`Game`&gt; | game |   |
| `IDictionary`&lt;`string`, `string`&gt; | meta |   |
| `CancellationToken` | token |   |

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
