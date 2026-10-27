# Runtimes

Stateflows is built on the [actor model](https://en.wikipedia.org/wiki/Actor_model). Every host must configure exactly one runtime to host behaviors and provide execution, event delivery, and scheduling; registering Stateflows services and behavior definitions alone does not start them.

## Available runtimes

| Runtime | Availability | Guide | Source |
|---|---|---|---|
| Legacy | Included in the core package today; in-process and scheduled for removal. Enable explicitly with `AddLegacyRuntime()`. | [Installation](https://github.com/Stateflows/framework/wiki/installation#runtime-requirement) | [Registration source](https://github.com/Stateflows/framework/blob/main/Core/Stateflows/DependencyInjection.cs) |
| [Microsoft Orleans](https://dotnet.github.io/orleans/) | Supported distributed runtime; recommended for new deployments and intended to be the remaining runtime after Legacy is removed. Install `Stateflows.Runtimes.Orleans` and configure it with `AddStateflowsRuntime()`. | [Orleans Runtime guide](https://github.com/Stateflows/framework/wiki/orleans-runtime) | [Project source](https://github.com/Stateflows/framework/tree/main/Hosting/Stateflows.Hosting.Orleans) |

Configure one runtime for each host; do not register both Legacy and Orleans in the same host. The Legacy runtime remains available during the transition, but it is not a reason to omit runtime configuration. New applications should use Orleans to avoid depending on the runtime scheduled for removal.
