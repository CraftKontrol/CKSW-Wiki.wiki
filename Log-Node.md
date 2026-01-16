# Log
## Version 1.000
### Author: Arnaud Cassone © Artcraft Visuals

>[CKSW](https://github.com/CraftKontrol/CKSW-Wiki/wiki/) > [Data Nodes](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview#5-data-nodes-6-nodes) > [Log](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Log-Node)

Prints a message to the Logs tab. Useful for debugging and monitoring workflow execution.

## Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `message` | String | `` | Message to log |
| `level` | Dropdown | `INFO` | Log level (DEBUG/INFO/WARNING/ERROR) |


## Input Ports

| Port | Type | Description |
|------|------|-------------|
| Execute In | Execute | Receives execution flow |
| value | Data | Dynamic value to include in message |


## Output Ports

| Port | Type | Description |
|------|------|-------------|
| Execute Out | Execute | Continues after logging |


## Usage Examples

### Example 1: Debug Output

Log variable values.

**Workflow:**
```
AI Analyze → Log(message='Category: {category}, Quality: {quality}')
```

### Example 2: Error Logging

Log errors with WARNING level.

**Workflow:**
```
[action] → Condition(success==false) → Log(level='WARNING', message='Action failed')
```



## Variable Interpolation

Use `{variable_name}` in message to insert context values:
```
Log('Loop iteration: {loop_index}')
```

## See Also

- [Node Editor](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Editor)
- [Node Categories Overview](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview)
