# ClientCommandEvent `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Events.Game
  SharedLibraryCore.Events.Game.ClientCommandEvent[[ClientCommandEvent]]
  SharedLibraryCore.Events.Game.ClientMessageEvent[[ClientMessageEvent]]
  end
SharedLibraryCore.Events.Game.ClientMessageEvent --> SharedLibraryCore.Events.Game.ClientCommandEvent
```

## Details
### Inheritance
 - [
`ClientMessageEvent`
](./sharedlibrarycoreeventsgame-ClientMessageEvent)

### Constructors
#### ClientCommandEvent
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Plugin/PluginImporter.cs#L98)
```csharp
public ClientCommandEvent()
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
