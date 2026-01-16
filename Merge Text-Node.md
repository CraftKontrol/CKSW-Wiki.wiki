# Merge Text
## Version 1.000
### Author: Arnaud Cassone © Artcraft Visuals

>[CKSW](https://github.com/CraftKontrol/CKSW-Wiki/wiki/) > [Text Processing](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview#8-text-processing-4-nodes) > [Merge Text](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Merge-Text-Node)

Combines multiple text strings into one with optional separator.

## Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `separator` | String | ` ` | Text separator |


## Input Ports

| Port | Type | Description |
|------|------|-------------|
| Execute In | Execute | Receives execution flow |
| text1 | Data | First text |
| text2 | Data | Second text |
| text3 | Data | Third text (optional) |


## Output Ports

| Port | Type | Description |
|------|------|-------------|
| Execute Out | Execute | Continues after merge |
| merged_text | Data | Combined text |


## Usage Examples

### Example 1: Build Custom Comment

Combine parts into comment.

**Workflow:**
```
AI Comment → Merge Text('{comment_text}', ' 🔥', separator='') → Text Input
```



Useful for adding emoji or custom text to AI comments.

## See Also

- [Node Editor](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Editor)
- [Node Categories Overview](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview)
