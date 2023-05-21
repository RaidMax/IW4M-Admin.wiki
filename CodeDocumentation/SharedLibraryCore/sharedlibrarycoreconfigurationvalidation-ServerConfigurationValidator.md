# ServerConfigurationValidator `Public class`

## Description
Validation class for server configuration

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Configuration.Validation
  SharedLibraryCore.Configuration.Validation.ServerConfigurationValidator[[ServerConfigurationValidator]]
  end
  subgraph FluentValidation
FluentValidation.AbstractValidator_1[[AbstractValidator]]
  end
FluentValidation.AbstractValidator_1 --> SharedLibraryCore.Configuration.Validation.ServerConfigurationValidator
```

## Details
### Summary
Validation class for server configuration

### Inheritance
 - `AbstractValidator`&lt;[`ServerConfiguration`](./sharedlibrarycoreconfiguration-ServerConfiguration)&gt;

### Constructors
#### ServerConfigurationValidator
```csharp
public ServerConfigurationValidator()
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
