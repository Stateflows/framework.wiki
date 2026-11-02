# Mermaid Diagram Inventory

This checklist lists all **39 Mermaid diagrams** currently embedded in the wiki. Diagram numbers are one-based within each page, counting only `mermaid` code fences in source order. Edit the diagram on its linked page, then check its entry here after manual review. Keep this inventory synchronized when adding, removing, or reordering diagrams.

All diagrams remain Mermaid. State diagrams and sequence diagrams use Mermaid's UML-oriented notation. Activity diagrams use flowcharts as an explicitly limited approximation: rounded boxes represent actions, diamonds represent decisions/merges, and filled rectangles approximate fork/join bars. Mermaid does not natively express UML Activity pins, parameter nodes, expansion regions, or all token semantics. A successful syntax parse does not establish UML correctness.

## Activities

Each entry below is diagram 1 on its page and uses `flowchart`, except the explicitly identified sequence diagram.

- [ ] [Activities](https://github.com/Stateflows/framework/wiki/activities) - Order fulfilment overview. Review Initial/Final symbols and control-flow meaning; these are approximations rather than native UML Activity nodes.
- [ ] [Data Store Node](https://github.com/Stateflows/framework/wiki/activity-data-store-node) - Measurements store. Review the `<<datastore>>` object box and read/write flows; no database-cylinder notation.
- [ ] [Decision Node](https://github.com/Stateflows/framework/wiki/activity-decision-node) - Guarded alternatives. Review guard labels, exclusivity, and decision semantics.
- [ ] [Fork Node](https://github.com/Stateflows/framework/wiki/activity-fork-node) - Parallel outgoing paths. Review the filled-rectangle bar approximation and token duplication.
- [ ] [Implicit Fork and Join](https://github.com/Stateflows/framework/wiki/activity-implicit-fork-and-join) - Branching and synchronization without explicit control nodes. Review whether edges communicate implicit synchronization clearly.
- [ ] [Input Node](https://github.com/Stateflows/framework/wiki/activity-input-node) - Order entering a structured node. The Input box names a framework boundary API, not standard UML pin/parameter notation.
- [ ] [Iterative Activity Node](https://github.com/Stateflows/framework/wiki/activity-iterative-activity-node) - Sequential chunk processing. The nested body is illustrative; Mermaid does not express an iterative UML expansion region.
- [ ] [Join Node](https://github.com/Stateflows/framework/wiki/activity-join-node) - Synchronizing incoming paths. Review the filled-rectangle bar approximation and required arrivals.
- [ ] [Merge Node](https://github.com/Stateflows/framework/wiki/activity-merge-node) - Alternative incoming paths. Review that the diamond is a merge, not a synchronization barrier.
- [ ] [Output Node](https://github.com/Stateflows/framework/wiki/activity-output-node) - Result leaving a structured node. The Output box names a framework boundary API, not a UML final node.
- [ ] [Parallel Activity Node](https://github.com/Stateflows/framework/wiki/activity-parallel-activity-node) - Concurrent chunk processing. The nested body is illustrative; Mermaid does not express a parallel UML expansion region.
- [ ] [Send Event Action Node](https://github.com/Stateflows/framework/wiki/activity-send-event-action-node) - **`sequenceDiagram`** showing directed event delivery. This is a UML interaction view, not the Activity's node notation.
- [ ] [Structured Activity Node](https://github.com/Stateflows/framework/wiki/activity-structured-activity-node) - Nested input, action, and output. Review boundary routing; the subgraph and boundary boxes approximate UML structure.
- [ ] [Tokens](https://github.com/Stateflows/framework/wiki/activity-tokens) - Integer-token routing through a decision. Review token-type and guard labels; these are not UML object nodes or pins.

## Entities

- [ ] [Mutations](https://github.com/Stateflows/framework/wiki/entity-mutations), diagram 1, `sequenceDiagram` - Mutation processing interaction. Review mutation, recomputation, projection refresh, and response ordering.

## State Machines

These diagrams use `stateDiagram-v2`, except the explicitly identified sequence and junction diagrams. Review guard/effect labels and lifecycle semantics as well as rendering.

- [ ] [State Machines](https://github.com/Stateflows/framework/wiki/state-machines), diagram 1 - Document lifecycle overview, `New` to `Confirmed`.
- [ ] [Choice](https://github.com/Stateflows/framework/wiki/state-machine-choice), diagram 1 - Choice pseudostate and guarded outgoing transitions.
- [ ] [Composite State](https://github.com/Stateflows/framework/wiki/state-machine-composite-state), diagram 1 - Nested state structure.
- [ ] [Composite State](https://github.com/Stateflows/framework/wiki/state-machine-composite-state), diagram 2 - Initial transition into a nested substate.
- [ ] [Default Transition](https://github.com/Stateflows/framework/wiki/state-machine-default-transition), diagram 1 - Triggerless transition.
- [ ] [Default Transition](https://github.com/Stateflows/framework/wiki/state-machine-default-transition), diagram 2 - Guard/effect notation on a triggerless transition.
- [ ] [In-State Event Deferrals](https://github.com/Stateflows/framework/wiki/state-machine-deferring-events), diagram 1, **`sequenceDiagram`** - Deferred event retention and later delivery. UML interaction view rather than state notation.
- [ ] [Evaluation of Transitions](https://github.com/Stateflows/framework/wiki/state-machine-evaluation-of-transitions), diagram 1 - Simple-state transition evaluation.
- [ ] [Evaluation of Transitions](https://github.com/Stateflows/framework/wiki/state-machine-evaluation-of-transitions), diagram 2 - Guarded alternatives with an `else` fallback.
- [ ] [Evaluation of Transitions](https://github.com/Stateflows/framework/wiki/state-machine-evaluation-of-transitions), diagram 3 - Nested active-state precedence. Review guard/effect and lifecycle ordering against the accompanying text.
- [ ] [Final State](https://github.com/Stateflows/framework/wiki/state-machine-final-state), diagram 1 - Final-state notation and transition into completion.
- [ ] [Fork](https://github.com/Stateflows/framework/wiki/state-machine-fork), diagram 1 - Fork into different orthogonal regions.
- [ ] [History](https://github.com/Stateflows/framework/wiki/state-machine-history), diagram 1 - Deep-history restoration. The labeled `H*` rectangle is a documented approximation; Mermaid has no native history pseudostate here.
- [ ] [Internal Transition](https://github.com/Stateflows/framework/wiki/state-machine-internal-transition), diagram 1 - Internal behavior in a single state. Review that it does not imply exiting and re-entering that state.
- [ ] [Join](https://github.com/Stateflows/framework/wiki/state-machine-join), diagram 1 - Synchronization from separate orthogonal regions into `Completed`.
- [ ] [Junction](https://github.com/Stateflows/framework/wiki/state-machine-junction), diagram 1, **`flowchart`** - Compound transition with filled-circle junctions and rounded state boxes. Explicit approximation because Mermaid state diagrams lack native junction notation.
- [ ] [Orthogonal State](https://github.com/Stateflows/framework/wiki/state-machine-orthogonal-state), diagram 1 - Concurrent regions.
- [ ] [Orthogonal State](https://github.com/Stateflows/framework/wiki/state-machine-orthogonal-state), diagram 2 - Initial transitions in each concurrent region.
- [ ] [State](https://github.com/Stateflows/framework/wiki/state-machine-state), diagram 1 - Simple-state notation.
- [ ] [State](https://github.com/Stateflows/framework/wiki/state-machine-state), diagram 2 - State lifecycle actions.
- [ ] [States](https://github.com/Stateflows/framework/wiki/state-machine-states), diagram 1 - Source and target states connected by a transition.
- [ ] [Transition](https://github.com/Stateflows/framework/wiki/state-machine-transition), diagram 1 - Event-triggered transition.
- [ ] [Transition](https://github.com/Stateflows/framework/wiki/state-machine-transition), diagram 2 - Trigger, guard, and effect labels.
- [ ] [Transitions](https://github.com/Stateflows/framework/wiki/state-machine-transitions), diagram 1 - General trigger, guard, and effect notation.
