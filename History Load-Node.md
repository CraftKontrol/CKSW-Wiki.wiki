# History Load
## Version 1.000
### Author: Arnaud Cassone © Artcraft Visuals

>[CKSW](https://github.com/CraftKontrol/CKSW-Wiki/wiki/) > [Data Nodes](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview#5-data-nodes-6-nodes) > [History Load](https://github.com/CraftKontrol/CKSW-Wiki/wiki/History-Load-Node)

Loads recent action history from database for analysis and diversity checking.

## Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `action_type` | Dropdown | `all` | Action type filter |
| `limit` | Integer | `50` | Number of actions to load |
| `days` | Integer | `7` | Time range in days |


## Input Ports

| Port | Type | Description |
|------|------|-------------|
| Execute In | Execute | Receives execution flow |


## Output Ports

| Port | Type | Description |
|------|------|-------------|
| Execute Out | Execute | Continues after loading |
| actions | Data | List of action records |
| count | Data | Number of actions loaded |


## Usage Examples

### Example 1: Load Comment History

Get recent comments for diversity check.

**Workflow:**
```
History Load(action_type='comment', limit=20) → [diversity analysis]
```



## Output Format

```python
[
  {\"action\": \"like\", \"timestamp\": \"2025-01-20T14:30\"...},
  ...
]
```

## See Also

- [Node Editor](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Editor)
- [Node Categories Overview](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview)
