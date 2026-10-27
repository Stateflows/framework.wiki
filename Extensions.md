# Extensions

Extensions add optional integrations and capabilities to Stateflows. They do not provide the required behavior-hosting runtime. Every application host must configure a runtime separately; see [Runtimes](https://github.com/Stateflows/framework/wiki/runtime). Install the package for an extension feature you use, then register or map it as described on its page.

## List of available extensions

| Feature | Guide | Source |
|---|---|---|
| Execute scripted actions, state hooks, and transition guards/effects | [ClearScript](https://github.com/Stateflows/framework/wiki/extension-clearscript) | [Project](https://github.com/Stateflows/framework/tree/main/Extensions/Stateflows.Extensions.ClearScript) |
| Validate events with FluentValidation | [FluentValidation](https://github.com/Stateflows/framework/wiki/extension-fluentvalidation) | [Project](https://github.com/Stateflows/framework/tree/main/Extensions/Stateflows.Extensions.FluentValidation) |
| Define behaviors and structural events in JSON | [JSON definitions](https://github.com/Stateflows/framework/wiki/extension-json-definitions) | [Project](https://github.com/Stateflows/framework/tree/main/Extensions/Stateflows.Extensions.Json) |
| Expose behavior and Entity APIs over ASP.NET Core Minimal APIs | [Minimal APIs](https://github.com/Stateflows/framework/wiki/extension-minimal-apis) | [Project](https://github.com/Stateflows/framework/tree/main/Extensions/Stateflows.Extensions.MinimalAPIs) |
| Use `OneOf` union types as multiple event triggers | [OneOf](https://github.com/Stateflows/framework/wiki/extension-oneof) | [Project](https://github.com/Stateflows/framework/tree/main/Extensions/Stateflows.Extensions.OneOf) |
| Emit traces and metrics through OpenTelemetry | [OpenTelemetry](https://github.com/Stateflows/framework/wiki/extension-opentelemetry) | [Project](https://github.com/Stateflows/framework/tree/main/Extensions/Stateflows.Extensions.OpenTelemetry) |
| Generate PlantUML diagrams from behavior definitions | [PlantUML](https://github.com/Stateflows/framework/wiki/extension-plantuml) | [Project](https://github.com/Stateflows/framework/tree/main/Extensions/Stateflows.Extensions.PlantUml) |
| Schedule events for delivery to behaviors | [Scheduling extension](https://github.com/Stateflows/framework/wiki/extension-scheduling) | [Project](https://github.com/Stateflows/framework/tree/main/Extensions/Stateflows.Extensions.Scheduling) |