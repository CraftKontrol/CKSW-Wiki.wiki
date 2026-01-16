# SubInput Execute
## Version 1.000
### Author: Arnaud Cassone © Artcraft Visuals

>[CKSW](https://github.com/CraftKontrol/CKSW-Wiki/wiki/) > [Subgraph](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview#9-subgraph-5-nodes) > [SubInput Execute](https://github.com/CraftKontrol/CKSW-Wiki/wiki/SubInput-Execute-Node)

Entry point for execute flow in subgraph. Place at start of subgraph workflow.

## Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `label` | String | `Execute In` | Input label |


## Input Ports

*No input ports*

## Output Ports

| Port | Type | Description |
|------|------|-------------|
| Execute Out | Execute | Starts subgraph execution |


## Usage Examples

### Example 1: Subgraph Start

Begin subgraph workflow.

**Workflow:**
```
SubInput Execute → [subgraph actions] → SubOutput Execute
```



Every subgraph must have at least one SubInput Execute node.

## See Also

- [Node Editor](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Editor)
- [Node Categories Overview](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview)
