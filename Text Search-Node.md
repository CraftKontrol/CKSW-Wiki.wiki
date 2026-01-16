# Text Search
## Version 1.000
### Author: Arnaud Cassone © Artcraft Visuals

>[CKSW](https://github.com/CraftKontrol/CKSW-Wiki/wiki/) > [UI Detection](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview#6-ui-detection-5-nodes) > [Text Search](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Text-Search-Node)

Searches UI hierarchy for elements containing specific text.

## Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `search_text` | String | `` | Text to find |
| `case_sensitive` | Boolean | `false` | Exact case matching |


## Input Ports

| Port | Type | Description |
|------|------|-------------|
| Execute In | Execute | Receives execution flow |


## Output Ports

| Port | Type | Description |
|------|------|-------------|
| Execute Out | Execute | Continues after search |
| found | Data | True if text found |
| element_count | Data | Number of matching elements |


## Usage Examples

### Example 1: Find Text Button

Search for 'Follow' text.

**Workflow:**
```
Text Search('Follow') → Condition(found==true): OCR Tap('Follow')
```



Searches UI dump (fast), not OCR (slow). Only finds text in UI hierarchy.

## See Also

- [Node Editor](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Editor)
- [Node Categories Overview](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview)
