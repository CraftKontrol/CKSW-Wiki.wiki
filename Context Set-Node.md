# Context Set
## Version 1.000
### Author: Arnaud Cassone © Artcraft Visuals

>[CKSW](https://github.com/CraftKontrol/CKSW-Wiki/wiki/) > [Data Nodes](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview#5-data-nodes-6-nodes) > [Context Set](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Context-Set-Node)

Stores a value in the workflow context with a given key. Values persist throughout workflow execution.

## Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `key` | String | `` | Variable name |
| `value` | String | `` | Value to store (can be dynamic from input) |


## Input Ports

| Port | Type | Description |
|------|------|-------------|
| Execute In | Execute | Receives execution flow |
| value | Data | Dynamic value to store |


## Output Ports

| Port | Type | Description |
|------|------|-------------|
| Execute Out | Execute | Continues after setting value |


## Usage Examples

### Example 1: Store Counter

Initialize loop counter.

**Workflow:**
```
Context Set(key='counter', value='0') → Loop → Context Get('counter') → [actions]
```

### Example 2: Store Analysis Result

Save category for later use.

**Workflow:**
```
AI Analyze → Context Set(key='category') ← category
```



## Variable Scope

Context variables are available to all nodes in current workflow execution. Cleared when workflow ends.

## See Also

- [Node Editor](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Editor)
- [Node Categories Overview](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview)
