# Text Extract
## Version 1.000
### Author: Arnaud Cassone © Artcraft Visuals

>[CKSW](https://github.com/CraftKontrol/CKSW-Wiki/wiki/) > [OCR/Vision](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview#7-ocrvision-3-nodes) > [Text Extract](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Text-Extract-Node)

Extracts text from a specific region of the screen using OCR.

## Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `region` | String | `full` | Screen region (full/top/bottom/center) |
| `provider` | Dropdown | `tesseract` | OCR provider |


## Input Ports

| Port | Type | Description |
|------|------|-------------|
| Execute In | Execute | Receives execution flow |
| x1 | Data | Region top-left X |
| y1 | Data | Region top-left Y |
| x2 | Data | Region bottom-right X |
| y2 | Data | Region bottom-right Y |


## Output Ports

| Port | Type | Description |
|------|------|-------------|
| Execute Out | Execute | Continues after extraction |
| text | Data | Extracted text from region |


## Usage Examples

### Example 1: Extract Description Only

OCR bottom third of screen.

**Workflow:**
```
Screenshot → Text Extract(region='bottom') → Log('Description: {text}')
```



Faster than full-screen OCR when you know text location.

## See Also

- [Node Editor](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Editor)
- [Node Categories Overview](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview)
