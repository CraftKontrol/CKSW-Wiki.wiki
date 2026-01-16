# Join
## Version 1.000
### Author: Arnaud Cassone © Artcraft Visuals

>[CKSW](https://github.com/CraftKontrol/CKSW-Wiki/wiki/) > [Flow Control](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview#1-flow-control-8-nodes) > [Join](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Join-Node)

Merges multiple execution paths into one.

The Join node synchronizes multiple parallel execution paths back into a single flow. It waits for all incoming paths to complete before continuing execution. This is the natural partner to the Fork node - Fork splits execution into parallel paths, Join brings them back together. This ensures that all parallel operations have completed before proceeding with subsequent actions.

**Key characteristics:**
- Accepts 2-3 input paths
- Blocks execution until ALL inputs have completed
- Single output port continues after synchronization
- No configurable parameters
- Essential for workflow synchronization after parallel operations

**How it works:**
1. Join node tracks incoming execution signals
2. Waits until ALL input ports have received execution flow
3. Once all paths complete, activates output port once
4. Execution continues as single path

**When to use:**
- After Fork nodes to merge parallel paths
- Synchronizing conditional branches before common actions
- Ensuring multiple data collection operations complete before analysis
- Waiting for independent action sequences to finish

**Important notes:**
- Execution BLOCKS at Join until all paths arrive
- If any path fails or hangs, Join will wait indefinitely
- Number of inputs should match number of Fork outputs
- Can join paths from different sources, not just Fork nodes

**Common patterns:**
```
Condition → TRUE: Action A → Join
         → FALSE: Action B → Join → Shared cleanup → End
```

This ensures both conditional paths complete before proceeding to shared cleanup logic.

```
Fork → Path1: Like → Join
     → Path2: Follow → Join
     → Path3: Comment → Join → Wait(2s) → Next actions
```

This waits for all three parallel actions (like, follow, comment) to complete before continuing.

## Parameters

*No parameters*

## Input Ports

| Port | Type | Description |
|------|------|-------------|
| Path 1 | Execute | First path |
| Path 2 | Execute | Second path |
| Path 3 | Execute | Third path (optional) |


## Output Ports

| Port | Type | Description |
|------|------|-------------|
| Execute Out | Execute | Continues after all paths complete |


## Usage Examples

### Example 1: Merge Conditional Paths

Join TRUE and FALSE paths from Condition.

**Workflow:**
```
Condition → TRUE: [action1]
→ FALSE: [action2] → Join → End
```



Waits for all input paths to complete before continuing.

## See Also

- [Node Editor](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Editor)
- [Node Categories Overview](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview)
