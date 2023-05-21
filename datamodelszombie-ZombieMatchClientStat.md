# ZombieMatchClientStat `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph Data.Models.Zombie
  Data.Models.Zombie.ZombieMatchClientStat[[ZombieMatchClientStat]]
  Data.Models.Zombie.ZombieClientStat[[ZombieClientStat]]
  class Data.Models.Zombie.ZombieClientStat abstractStyle;
  end
Data.Models.Zombie.ZombieClientStat --> Data.Models.Zombie.ZombieMatchClientStat
```

## Details
### Inheritance
 - [
`ZombieClientStat`
](./datamodelszombie-ZombieClientStat)

### Constructors
#### ZombieMatchClientStat
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/EventParsers/DynamicEventParserConfiguration.cs#L27)
```csharp
public ZombieMatchClientStat()
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
