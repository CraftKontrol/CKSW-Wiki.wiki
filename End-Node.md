# End
## Version 1.000
### Author: Arnaud Cassone © Artcraft Visuals

>[CKSW](https://github.com/CraftKontrol/CKSW-Wiki/wiki/) > [Flow Control](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview#1-flow-control-8-nodes) > [End](https://github.com/CraftKontrol/CKSW-Wiki/wiki/End-Node)

Exit point for workflow execution. Marks successful completion of workflow.

The End node terminates workflow execution gracefully. When execution flow reaches an End node, the workflow stops and returns control to the system. This indicates that all intended actions have been completed successfully. A workflow can have multiple End nodes to handle different exit points or conditional termination paths.

**Key characteristics:**
- Marks successful workflow completion
- Can have multiple End nodes in one workflow
- No configurable parameters
- Single execute input port
- No output ports (execution stops here)

**When to use:**
Place End nodes at the conclusion of action sequences. Every execution path in your workflow should eventually lead to an End node. This is especially important in workflows with conditional branching - each branch should have its own End node to ensure proper termination regardless of which path is taken.

**Best practices:**
- Place after cleanup actions (closing apps, saving data)
- Use multiple End nodes for different exit conditions
- Ensure every possible execution path leads to an End
- Place End nodes at the bottom-right area of canvas for visual clarity

**Execution behavior:**
When an End node receives execution flow, it signals the workflow engine that execution is complete. Any History Save nodes before the End will have recorded actions, and the workflow status changes to "Completed Successfully". Logs will show the execution time and path taken.

## Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|


## Input Ports

| Port | Type | Description |
|------|------|-------------|
| Execute In | Execute | Receives execution flow |


## Output Ports

| Port | Type | Description |
|------|------|-------------|


## Usage Examples

### Example 1: Simple Workflow End

End node terminates workflow after actions complete.

**Workflow:**
```
Start → [actions] → Wait(1s) → End
```

### Example 2: Multiple Paths to End

Join multiple execution paths before End.

**Workflow:**
```
Fork → [path1] → Join → End
      → [path2] →
```



## Best Practices

- Place End node at bottom-right of canvas
- Every workflow should have at least one End
- Can have multiple End nodes for different exit points
- Use after cleanup actions

## Common Patterns

**Conditional Endings:**
```
Condition → TRUE: [actions] → End
         → FALSE: [other actions] → End
```

**Loop with End:**
```
Loop(10) → [actions] → End Loop → End
```


## See Also

- [Node Editor](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Editor)
- [Node Categories Overview](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview)
