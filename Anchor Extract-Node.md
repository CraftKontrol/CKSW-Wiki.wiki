# Anchor Extract
## Version 1.000
### Author: Arnaud Cassone © Artcraft Visuals

>[CKSW](https://github.com/CraftKontrol/CKSW-Wiki/wiki/) > [UI Detection](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview#6-ui-detection-5-nodes) > [Anchor Extract](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Anchor-Extract-Node)

Extracts coordinates of a learned UI element without tapping it. Useful for getting positions.

## Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `element_name` | String | `` | Learned element identifier |


## Input Ports

| Port | Type | Description |
|------|------|-------------|
| Execute In | Execute | Receives execution flow |


## Output Ports

| Port | Type | Description |
|------|------|-------------|
| Execute Out | Execute | Continues after extraction |
| x | Data | Center X coordinate |
| y | Data | Center Y coordinate |
| bounds | Data | Full bounds [x1,y1][x2,y2] |


## Usage Examples

### Example 1: Get Position for Custom Tap

Extract coords then offset tap.

**Workflow:**
```
Anchor Extract('like_icon') → Context Set(x={x}, y={y}) → Tap(x={x}+50, y={y})
```



Similar to Anchor Tap but doesn't tap, just returns coordinates.

## See Also

- [Node Editor](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Editor)
- [Node Categories Overview](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview)
