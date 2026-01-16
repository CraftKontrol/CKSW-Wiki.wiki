# Text Input
## Version 1.000
### Author: Arnaud Cassone © Artcraft Visuals

>[CKSW](https://github.com/CraftKontrol/CKSW-Wiki/wiki/) > [Text Processing](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview#8-text-processing-4-nodes) > [Text Input](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Text-Input-Node)

Types text into the currently focused input field (comment box, search, etc).

## Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `text` | String | `` | Text to type |


## Input Ports

| Port | Type | Description |
|------|------|-------------|
| Execute In | Execute | Receives execution flow |
| text | Data | Dynamic text to type |


## Output Ports

| Port | Type | Description |
|------|------|-------------|
| Execute Out | Execute | Continues after typing |


## Usage Examples

### Example 1: Post Comment

Type AI-generated comment.

**Workflow:**
```
AI Comment → Comment → Text Input → Post Comment
```



## Special Characters

Supports:
- Emoji: 🔥😂❤️
- Newlines: \

- Unicode: All UTF-8

## See Also

- [Node Editor](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Editor)
- [Node Categories Overview](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview)
