# SubOutput Execute
## Version 1.000
### Author: Arnaud Cassone © Artcraft Visuals

>[CKSW](https://github.com/CraftKontrol/CKSW-Wiki/wiki/) > [Subgraph](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview#9-subgraph-5-nodes) > [SubOutput Execute](https://github.com/CraftKontrol/CKSW-Wiki/wiki/SubOutput-Execute-Node)

Exit point for execute flow in subgraph. Returns control to SubGraph node caller.

## Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `label` | String | `Execute Out` | Output label |


## Input Ports

| Port | Type | Description |
|------|------|-------------|
| Execute In | Execute | Receives execution flow |


## Output Ports

*No output ports*

## Usage Examples

### Example 1: Subgraph End

Complete subgraph and return.

**Workflow:**
```
[subgraph actions] → SubOutput Execute
```



Every subgraph must have at least one SubOutput Execute node.

## See Also

- [Node Editor](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Editor)
- [Node Categories Overview](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview)
