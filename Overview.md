# Stateflows overview

Stateflows is a .NET framework for implementing addressable, event-driven [Behaviors](https://github.com/Stateflows/framework/wiki/behaviors). A behavior instance processes incoming events according to its definition and retains state between interactions.

The framework provides four core behavior types:

| Behavior | Model | Typical use |
|---|---|---|
| [Action](https://github.com/Stateflows/framework/wiki/actions) | A discrete operation | Work that does not need a structured lifecycle or graph |
| [State Machine](https://github.com/Stateflows/framework/wiki/state-machines) | UML state-machine concepts | Interactive processes and lifecycle-driven behavior |
| [Activity](https://github.com/Stateflows/framework/wiki/activities) | UML activity concepts | Token-processing and data-flow graphs |
| [Entity](https://github.com/Stateflows/framework/wiki/entities) | Persistent fields, mutations, and projections | Domain data with controlled updates and queryable views |

State Machines and Activities use UML-based models; Actions and Entities provide complementary behavior models. All behavior types use the configured runtime for execution, addressing, event delivery, and scheduling; every host must configure a runtime. See [Runtimes](https://github.com/Stateflows/framework/wiki/runtime) for the transitional Legacy runtime and the recommended Orleans runtime.

Start with [Installation](https://github.com/Stateflows/framework/wiki/installation), then use [Behaviors](https://github.com/Stateflows/framework/wiki/behaviors) for identity, lifecycle, interaction, and model selection. Cross-cutting topics such as [messaging](https://github.com/Stateflows/framework/wiki/messaging-patterns), [validation](https://github.com/Stateflows/framework/wiki/validation), [scheduling](https://github.com/Stateflows/framework/wiki/scheduling), and [observability](https://github.com/Stateflows/framework/wiki/observability) are documented separately. Optional integrations are listed under [Extensions](https://github.com/Stateflows/framework/wiki/extensions); a runtime is mandatory and hosting is covered under [Runtimes](https://github.com/Stateflows/framework/wiki/runtime).