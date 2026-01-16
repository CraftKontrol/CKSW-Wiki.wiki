# Tags Finder
## Version 1.000
### Author: Arnaud Cassone © Artcraft Visuals

>[CKSW](https://github.com/CraftKontrol/CKSW-Wiki/wiki/) > [Text Processing](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview#8-text-processing-4-nodes) > [Tags Finder](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Tags-Finder-Node)

Extracts hashtags from text content.

## Parameters

*No parameters*

## Input Ports

| Port | Type | Description |
|------|------|-------------|
| Execute In | Execute | Receives execution flow |
| text | Data | Text to search for hashtags |


## Output Ports

| Port | Type | Description |
|------|------|-------------|
| Execute Out | Execute | Continues after extraction |
| tags | Data | List of hashtags |
| count | Data | Number of hashtags found |


## Usage Examples

### Example 1: Extract Hashtags

Find all hashtags in caption.

**Workflow:**
```
OCR → Tags Finder → Log('Found {count} hashtags: {tags}')
```



Returns hashtags with # symbol: ['#dance', '#viral']

## See Also

- [Node Editor](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Editor)
- [Node Categories Overview](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview)
