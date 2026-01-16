# OCR
## Version 1.000
### Author: Arnaud Cassone © Artcraft Visuals

>[CKSW](https://github.com/CraftKontrol/CKSW-Wiki/wiki/) > [OCR/Vision](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview#7-ocrvision-3-nodes) > [OCR](https://github.com/CraftKontrol/CKSW-Wiki/wiki/OCR-Node)

Extracts all visible text from a screenshot using OCR (Optical Character Recognition).

## Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `provider` | Dropdown | `tesseract` | OCR provider |
| `language` | String | `eng` | Text language |


## Input Ports

| Port | Type | Description |
|------|------|-------------|
| Execute In | Execute | Receives execution flow |
| image_path | Data | Path to screenshot |


## Output Ports

| Port | Type | Description |
|------|------|-------------|
| Execute Out | Execute | Continues after OCR |
| text | Data | Extracted text |
| words | Data | List of individual words |


## Usage Examples

### Example 1: Extract Caption Text

Read video description.

**Workflow:**
```
Screenshot → OCR → Tags Finder → Log('Hashtags: {tags}')
```



## OCR Providers

- **Tesseract**: Local, free, good quality
- **OCR.Space**: Online, free tier
- **Google Vision**: Best quality, requires API key

Configure: Settings → OCR

## See Also

- [Node Editor](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Editor)
- [Node Categories Overview](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview)
