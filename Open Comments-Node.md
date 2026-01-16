# Open Comments
## Version 1.000
### Author: Arnaud Cassone © Artcraft Visuals

>[CKSW](https://github.com/CraftKontrol/CKSW-Wiki/wiki/) > [Social Actions](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview#3-social-actions-9-nodes) > [Open Comments](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Open-Comments-Node)

Opens the comments section/sheet.

## Parameters

*No parameters*

## Input Ports

| Port | Type | Description |
|------|------|-------------|
| Execute In | Execute | Receives execution flow |


## Output Ports

| Port | Type | Description |
|------|------|-------------|
| Execute Out | Execute | Continues after comments open |


## Usage Examples

### Example 1: Read Comments

Open comments to analyze sentiment.

**Workflow:**
```
Open Comments → Wait(1s) → Screenshot → OCR → [analyze text]
```



Opens existing comments (read mode), not for writing new comment.

## See Also

- [Node Editor](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Editor)
- [Node Categories Overview](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview)
