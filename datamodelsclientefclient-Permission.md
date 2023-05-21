# Permission `Public enum`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph Data.Models.Client.EFClient
  Data.Models.Client.EFClient.Permission[[Permission]]
  end
```

## Details
### Fields
#### Banned
##### Summary
client has been banned

#### User
##### Summary
default client state upon first connect

#### Flagged
##### Summary
client has been flagged

#### Trusted
##### Summary
client is trusted

#### Moderator
##### Summary
client is a moderator

#### Administrator
##### Summary
client is an administrator

#### SeniorAdmin
##### Summary
client is a senior administrator

#### Owner
##### Summary
client is a owner

#### Creator
##### Summary
not used

#### Console
##### Summary
reserved for default account

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
