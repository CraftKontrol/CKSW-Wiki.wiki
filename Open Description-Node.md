# Open Description
## Version 1.000
### Author: Arnaud Cassone © Artcraft Visuals

>[CKSW](https://github.com/CraftKontrol/CKSW-Wiki/wiki/) > [Social Actions](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview#3-social-actions-9-nodes) > [Open Description](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Open-Description-Node)

Expands the video/post description to read full caption and hashtags.

## Parameters

*No parameters*

## Input Ports

| Port | Type | Description |
|------|------|-------------|
| Execute In | Execute | Receives execution flow |


## Output Ports

| Port | Type | Description |
|------|------|-------------|
| Execute Out | Execute | Continues after description expands |


## Usage Examples

### Example 1: Extract Full Caption

Read complete description text.

**Workflow:**
```
Open Description → Wait(0.5s) → OCR → Tags Finder
```



Reveals truncated captions and all hashtags.

## See Also

- [Node Editor](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Editor)
- [Node Categories Overview](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview)
