# Start
## Version 1.000
### Author: Arnaud Cassone © Artcraft Visuals

>[CKSW](https://github.com/CraftKontrol/CKSW-Wiki/wiki/) > [Flow Control](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview#1-flow-control-8-nodes) > [Start](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Start-Node)

Entry point for workflow execution. Every workflow must have exactly one Start node.

The Start node marks the beginning of your automation workflow. When you execute a workflow in the Node Editor, the system locates the Start node and begins execution from there. This node has no input ports because it initiates the execution flow - nothing comes before it.

**Key characteristics:**
- Must be present in every workflow
- Only one Start node allowed per workflow
- No configurable parameters
- No input ports (it's the entry point)
- Single execute output port that connects to your first action

**When to use:**
The Start node is mandatory and should be placed at the top-left of your workflow canvas. It's always the first node in your execution chain, representing where your automation begins when you click the Run button or execute the workflow programmatically.

**Execution behavior:**
When a workflow is executed, the system immediately activates the Start node's output port, sending the execution signal to whatever node is connected to it. This triggers a cascade of execution through your workflow following the connection paths you've defined.

## Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|


## Input Ports

| Port | Type | Description |
|------|------|-------------|


## Output Ports

| Port | Type | Description |
|------|------|-------------|
| Execute Out | Execute | Begins workflow execution |


## Usage Examples

### Example 1: Basic Workflow

Start node begins the workflow, followed by actions.

**Workflow:**
```
Start → Open App → Wait(2s) → Like → End
```



## Best Practices

- Place Start node at the top-left of canvas
- Only ONE Start node per workflow
- Connect to first action in sequence
- Cannot have input execute ports

## Troubleshooting

**Workflow Won't Run:**
- Verify Start node exists
- Check Start is connected to next node
- Ensure no orphaned nodes

**Multiple Start Nodes:**
- Error: "Workflow has multiple Start nodes"
- Solution: Delete extra Start nodes


## See Also

- [Node Editor](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Editor)
- [Node Categories Overview](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview)
