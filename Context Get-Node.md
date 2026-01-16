# Context Get
## Version 1.000
### Author: Arnaud Cassone © Artcraft Visuals

>[CKSW](https://github.com/CraftKontrol/CKSW-Wiki/wiki/) > [Data Nodes](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview#5-data-nodes-6-nodes) > [Context Get](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Context-Get-Node)

Retrieves a value from the workflow context by key.

## Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `key` | String | `` | Variable name to retrieve |


## Input Ports

| Port | Type | Description |
|------|------|-------------|
| Execute In | Execute | Receives execution flow |


## Output Ports

| Port | Type | Description |
|------|------|-------------|
| Execute Out | Execute | Continues after getting value |
| value | Data | Retrieved value |


## Usage Examples

### Example 1: Access Stored Value

Retrieve category from context.

**Workflow:**
```
Context Get(key='category') → Condition(value == 'dance_music')
```



## Special Variables

- `{loop_index}`: Current loop iteration (0-based)
- `{workflow_id}`: Unique workflow execution ID
- `{timestamp}`: Current timestamp

## See Also

- [Node Editor](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Editor)
- [Node Categories Overview](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview)
