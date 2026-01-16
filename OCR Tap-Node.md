# OCR Tap
## Version 1.000
### Author: Arnaud Cassone © Artcraft Visuals

>[CKSW](https://github.com/CraftKontrol/CKSW-Wiki/wiki/) > [Phone Actions](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview#2-phone-actions-12-nodes) > [OCR Tap](https://github.com/CraftKontrol/CKSW-Wiki/wiki/OCR-Tap-Node)

Finds text on screen using OCR and taps it.

## Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `text_to_find` | String | `` | Text to search for |
| `case_sensitive` | Boolean | `false` | Exact case matching |


## Input Ports

| Port | Type | Description |
|------|------|-------------|
| Execute In | Execute | Receives execution flow |


## Output Ports

| Port | Type | Description |
|------|------|-------------|
| Execute Out | Execute | Continues after tap |
| found | Data | True if text found |


## Usage Examples

### Example 1: Tap Button by Text

Find and tap 'Follow' button.

**Workflow:**
```
OCR Tap('Follow') → Wait(1s)
```



## OCR Providers

Configure in Settings → OCR:
- Tesseract (local, free)
- OCR.Space (online, free tier)
- Google Vision (best quality, requires API key)

## See Also

- [Node Editor](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Editor)
- [Node Categories Overview](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview)
