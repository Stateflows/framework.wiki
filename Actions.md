# Overview

Action is a [Behavior](https://github.com/Stateflows/framework/wiki/behaviors) type that simply executes the block of code, accepting input [Tokens](https://github.com/Stateflows/framework/wiki/Tokens) and producing output [Tokens](https://github.com/Stateflows/framework/wiki/Tokens).

Action consists of:

1. Unique name that identifies the Action Class,
2. Logic - code that is to be executed.

### Observability

Developers can register a class that implements [`IActionInterceptor`](https://github.com/Stateflows/framework/blob/main/Core/Stateflows/Actions/Interfaces/IActionInterceptor.cs) to observe or influence the execution of the Action.

### Versioning

Action definitions can be versioned, ensuring that new versions do not affect already running instances.

# Definition

Action does not represent any UML model, it is simply a code block. Stateflows Action can be defined directly in `Program.cs`:

```csharp
using Stateflows;
using Stateflows.Actions;

var builder = WebApplication.CreateBuilder(args);

builder.Services
    .AddStateflows(b => b
        .AddAction("DatabaseCleanup", async c =>
        {
            /* database cleanup logic */
        })
    );
```
Above example Action directly in `Program.cs` file - it is the simplest way to define it. Yet, for most scenarions it is recommended to define Actions as separate classes:

```csharp
using Stateflows.Actions;

namespace Example
{
    public class DatabaseCleanup : IAction
    {
        public async Task ExecuteAsync()
        {
            /* database cleanup logic */
        }
    }
}
```

...and then register it in `Program.cs`:

```csharp
using Stateflows;
using Example;

var builder = WebApplication.CreateBuilder(args);

builder.Services
    .AddStateflows(b => b
        .AddAction<DatabaseCleanup>()
    );
```

Type-based definition presented above requires a class that implements the [`IAction`](https://github.com/Stateflows/framework/blob/main/Core/Stateflows/Actions/Interfaces/Model/IAction.cs) interface.

# Interacting with Actions

Action Behavior can be interacted with by sending [Events](https://github.com/Stateflows/framework/wiki/events) to it. To do this, the Behavior handle must be located using [`IActionLocator`](https://github.com/Stateflows/framework/blob/main/Core/Stateflows.Common/Actions/Interfaces/IActionLocator.cs):

```csharp
using Stateflows;
using Stateflows.Actions;

namespace Example
{
    public class DocumentService(IActionLocator locator) // IActionLocator is available via Dependency Injection
    {
        public Task ApproveAsync(int documentId)
        {
            if (locator.TryLocateAction(new ActionId("DatabaseCleanup", Random.Shared.Next()), out var databaseCleanup))
            {
                await databaseCleanup.SendAsync(new Initialize());
            }
        }
    }
}
```
