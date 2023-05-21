# ApplicationConfigurationValidator `Public class`

## Description
Validation class for main application configuration

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Configuration.Validation
  SharedLibraryCore.Configuration.Validation.ApplicationConfigurationValidator[[ApplicationConfigurationValidator]]
  end
  subgraph FluentValidation
FluentValidation.AbstractValidator_1[[AbstractValidator]]
  end
FluentValidation.AbstractValidator_1 --> SharedLibraryCore.Configuration.Validation.ApplicationConfigurationValidator
```

## Details
### Summary
Validation class for main application configuration

### Inheritance
 - `AbstractValidator`&lt;[`ApplicationConfiguration`](./sharedlibrarycoreconfiguration-ApplicationConfiguration)&gt;

### Constructors
#### ApplicationConfigurationValidator
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Configuration/Validation/ApplicationConfigurationValidator.cs#L13)
```csharp
public ApplicationConfigurationValidator()
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
