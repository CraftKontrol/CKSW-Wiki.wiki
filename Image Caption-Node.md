# Image Caption
## Version 1.000
### Author: Arnaud Cassone © Artcraft Visuals

>[CKSW](https://github.com/CraftKontrol/CKSW-Wiki/wiki/) > [OCR/Vision](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview#7-ocrvision-3-nodes) > [Image Caption](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Image-Caption-Node)

Generates a descriptive caption for an image using Google Vision API. Returns description and detected labels.

## Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `detail_level` | Dropdown | `short` | Caption detail (short/medium/detailed) |
| `max_labels` | Integer | `5` | Max labels to return |


## Input Ports

| Port | Type | Description |
|------|------|-------------|
| Execute In | Execute | Receives execution flow |
| image_path | Data | Path to image |


## Output Ports

| Port | Type | Description |
|------|------|-------------|
| Execute Out | Execute | Continues after captioning |
| caption | Data | Generated caption |
| labels | Data | List of detected labels |


## Usage Examples

### Example 1: Caption for AI Analysis

Describe screenshot for AI.

**Workflow:**
```
Screenshot → Image Caption → AI Analyze → AI Decision
```



## Google Vision Setup

Settings → Caption → Google Vision API Key

Get key: [Google Cloud Console](https://console.cloud.google.com/)

## See Also

- [Node Editor](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Editor)
- [Node Categories Overview](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview)
