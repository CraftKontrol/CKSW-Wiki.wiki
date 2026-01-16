# SubOutput Data
## Version 1.000
### Author: Arnaud Cassone © Artcraft Visuals

>[CKSW](https://github.com/CraftKontrol/CKSW-Wiki/wiki/) > [Subgraph](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview#9-subgraph-5-nodes) > [SubOutput Data](https://github.com/CraftKontrol/CKSW-Wiki/wiki/SubOutput-Data-Node)

Data output from subgraph. Returns values to SubGraph node caller.

## Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `name` | String | `` | Output name |


## Input Ports

| Port | Type | Description |
|------|------|-------------|
| Execute In | Execute | Receives execution flow |
| value | Data | Value to return |


## Output Ports

*No output ports*

## Usage Examples

### Example 1: Return Result

Return success status from subgraph.

**Workflow:**
```
[subgraph actions] → SubOutput Data(name='success') ← success_value
```



Use for returning data from subgraph. Name must match SubGraph caller output.

## See Also

- [Node Editor](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Editor)
- [Node Categories Overview](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview)
