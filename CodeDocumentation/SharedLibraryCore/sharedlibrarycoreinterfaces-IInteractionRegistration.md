# IInteractionRegistration `Public interface`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Interfaces
  SharedLibraryCore.Interfaces.IInteractionRegistration[[IInteractionRegistration]]
  class SharedLibraryCore.Interfaces.IInteractionRegistration interfaceStyle;
  end
```

## Members
### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `Task`&lt;`IEnumerable`&lt;[`IInteractionData`](./sharedlibrarycoreinterfaces-IInteractionData)&gt;&gt; | [`GetInteractions`](#getinteractions)(`string` interactionPrefix, `Nullable`&lt;`int`&gt; clientId, `Nullable`&lt;`Game`&gt; game, `CancellationToken` token) |
| `Task`&lt;`string`&gt; | [`ProcessInteraction`](#processinteraction)(`string` interactionId, `int` originId, `Nullable`&lt;`int`&gt; targetId, `Nullable`&lt;`Game`&gt; game, `IDictionary`&lt;`string`, `string`&gt; meta, `CancellationToken` token) |
| `void` | [`RegisterInteraction`](#registerinteraction)(`string` interactionName, `Func`&lt;`Nullable`&lt;`int`&gt;, `Nullable`&lt;`Game`&gt;, `CancellationToken`, `Task`&lt;[`IInteractionData`](./sharedlibrarycoreinterfaces-IInteractionData)&gt;&gt; interactionRegistration) |
| `void` | [`RegisterScriptInteraction`](#registerscriptinteraction)(`string` interactionName, `string` source, `Delegate` interactionRegistration) |
| `void` | [`UnregisterInteraction`](#unregisterinteraction)(`string` interactionName) |

## Details
### Methods
#### RegisterScriptInteraction
```csharp
public void RegisterScriptInteraction(string interactionName, string source, Delegate interactionRegistration)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | interactionName |   |
| `string` | source |   |
| `Delegate` | interactionRegistration |   |

#### RegisterInteraction
```csharp
public void RegisterInteraction(string interactionName, Func<Nullable<int>, Nullable<Game>, CancellationToken, Task<IInteractionData>> interactionRegistration)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | interactionName |   |
| `Func`&lt;`Nullable`&lt;`int`&gt;, `Nullable`&lt;`Game`&gt;, `CancellationToken`, `Task`&lt;[`IInteractionData`](./sharedlibrarycoreinterfaces-IInteractionData)&gt;&gt; | interactionRegistration |   |

#### UnregisterInteraction
```csharp
public void UnregisterInteraction(string interactionName)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | interactionName |   |

#### GetInteractions
```csharp
public Task<IEnumerable<IInteractionData>> GetInteractions(string interactionPrefix, Nullable<int> clientId, Nullable<Game> game, CancellationToken token)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | interactionPrefix |   |
| `Nullable`&lt;`int`&gt; | clientId |   |
| `Nullable`&lt;`Game`&gt; | game |   |
| `CancellationToken` | token |   |

#### ProcessInteraction
```csharp
public Task<string> ProcessInteraction(string interactionId, int originId, Nullable<int> targetId, Nullable<Game> game, IDictionary<string, string> meta, CancellationToken token)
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
