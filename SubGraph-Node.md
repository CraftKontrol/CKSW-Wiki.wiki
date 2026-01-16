# SubGraph
## Version 1.000
### Author: Arnaud Cassone © Artcraft Visuals

>[CKSW](https://github.com/CraftKontrol/CKSW-Wiki/wiki/) > [Subgraph](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview#9-subgraph-5-nodes) > [SubGraph](https://github.com/CraftKontrol/CKSW-Wiki/wiki/SubGraph-Node)

Calls a subgraph workflow as a reusable component. Passes execute flow and data to subgraph inputs.

## Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `subgraph_name` | Dropdown | `` | Subgraph to call |


## Input Ports

| Port | Type | Description |
|------|------|-------------|
| Execute In | Execute | Receives execution flow |
| Input 1 | Data | Dynamic based on subgraph inputs |
| Input 2 | Data | Dynamic based on subgraph inputs |


## Output Ports

| Port | Type | Description |
|------|------|-------------|
| Execute Out | Execute | Continues after subgraph completes |
| Output 1 | Data | Dynamic based on subgraph outputs |
| Output 2 | Data | Dynamic based on subgraph outputs |


## Usage Examples

### Example 1: Call LikeAndComment Subgraph

Reuse common action sequence.

**Workflow:**
```
Loop → SubGraph('LikeAndComment') → Scroll Down
```



## Creating Subgraphs

File → New Subgraph → Build workflow with SubInput/SubOutput nodes

See: [Advanced Systems - Subgraphs](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Advanced-Systems)

## See Also

- [Node Editor](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Editor)
- [Node Categories Overview](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview)
