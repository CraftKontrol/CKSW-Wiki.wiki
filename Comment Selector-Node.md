# Comment Selector
## Version 1.000
### Author: Arnaud Cassone © Artcraft Visuals

>[CKSW](https://github.com/CraftKontrol/CKSW-Wiki/wiki/) > [Text Processing](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview#8-text-processing-4-nodes) > [Comment Selector](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Comment-Selector-Node)

Generates multiple comment options with AI and lets you select the most diverse one.

## Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `options_count` | Integer | `3` | Number of comments to generate |


## Input Ports

| Port | Type | Description |
|------|------|-------------|
| Execute In | Execute | Receives execution flow |
| caption | Data | Content description |
| category | Data | Content category |


## Output Ports

| Port | Type | Description |
|------|------|-------------|
| Execute Out | Execute | Continues after selection |
| selected_comment | Data | Best comment (highest diversity) |
| all_options | Data | All generated comments |


## Usage Examples

### Example 1: Pick Best Comment

Generate 3 options, pick most unique.

**Workflow:**
```
AI Analyze → Comment Selector(options_count=3) → Text Input → Post Comment
```



Automatically selects comment with highest diversity score. Better than single AI Comment for avoiding repetition.

## See Also

- [Node Editor](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Editor)
- [Node Categories Overview](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview)
