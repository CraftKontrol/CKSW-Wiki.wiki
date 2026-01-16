# UI Search
## Version 1.000
### Author: Arnaud Cassone © Artcraft Visuals

>[CKSW](https://github.com/CraftKontrol/CKSW-Wiki/wiki/) > [UI Detection](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview#6-ui-detection-5-nodes) > [UI Search](https://github.com/CraftKontrol/CKSW-Wiki/wiki/UI-Search-Node)

Searches current UI hierarchy for an element matching specified properties.

## Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `resource_id` | String | `` | Element resource-id |
| `class_name` | String | `` | Element class |
| `text` | String | `` | Element text content |


## Input Ports

| Port | Type | Description |
|------|------|-------------|
| Execute In | Execute | Receives execution flow |


## Output Ports

| Port | Type | Description |
|------|------|-------------|
| Execute Out | Execute | Continues after search |
| found | Data | True if element found |
| bounds | Data | Element coordinates [x1,y1][x2,y2] |


## Usage Examples

### Example 1: Find Button

Search for follow button.

**Workflow:**
```
UI Search(resource_id='follow_button') → Condition(found==true): Tap
```



## Search Strategies

Searches in order:
1. Exact resource_id
2. Partial resource_id match
3. Class + text combination

## See Also

- [Node Editor](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Editor)
- [Node Categories Overview](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview)
