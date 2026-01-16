# History Save
## Version 1.000
### Author: Arnaud Cassone © Artcraft Visuals

>[CKSW](https://github.com/CraftKontrol/CKSW-Wiki/wiki/) > [Data Nodes](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview#5-data-nodes-6-nodes) > [History Save](https://github.com/CraftKontrol/CKSW-Wiki/wiki/History-Save-Node)

Manually saves an action record to history database. (Most actions auto-save.)

## Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `action_type` | String | `` | Action type |
| `result` | String | `success` | success/failure |


## Input Ports

| Port | Type | Description |
|------|------|-------------|
| Execute In | Execute | Receives execution flow |
| metadata | Data | Additional data to store (JSON) |


## Output Ports

| Port | Type | Description |
|------|------|-------------|
| Execute Out | Execute | Continues after saving |


## Usage Examples

### Example 1: Save Custom Action

Record custom workflow action.

**Workflow:**
```
[custom action] → History Save(action_type='custom_action', result='success')
```



## Auto-Saved Actions

These actions automatically save to history:
- Like, Follow, Comment
- All Social Actions

Manual save only needed for custom actions.

## See Also

- [Node Editor](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Editor)
- [Node Categories Overview](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview)
