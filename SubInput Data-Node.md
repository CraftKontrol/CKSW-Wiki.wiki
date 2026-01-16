# SubInput Data
## Version 1.000
### Author: Arnaud Cassone © Artcraft Visuals

>[CKSW](https://github.com/CraftKontrol/CKSW-Wiki/wiki/) > [Subgraph](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview#9-subgraph-5-nodes) > [SubInput Data](https://github.com/CraftKontrol/CKSW-Wiki/wiki/SubInput-Data-Node)

Data input parameter for subgraph. Receives values from SubGraph node caller.

## Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `name` | String | `` | Parameter name |
| `default_value` | String | `` | Default if not provided |


## Input Ports

*No input ports*

## Output Ports

| Port | Type | Description |
|------|------|-------------|
| value | Data | Input parameter value |


## Usage Examples

### Example 1: Subgraph Parameter

Accept comment text as input.

**Workflow:**
```
SubInput Data(name='comment_text') → Text Input ← comment_text
```



Use for passing data into subgraph. Name must match SubGraph caller input.

## See Also

- [Node Editor](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Editor)
- [Node Categories Overview](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview)
