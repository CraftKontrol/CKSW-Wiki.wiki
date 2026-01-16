# AI Comment
## Version 1.000
### Author: Arnaud Cassone © Artcraft Visuals

>[CKSW](https://github.com/CraftKontrol/CKSW-Wiki/wiki/) > [AI Nodes](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview#4-ai-nodes-4-nodes) > [AI Comment](https://github.com/CraftKontrol/CKSW-Wiki/wiki/AI-Comment-Node)

Generates a natural, context-aware comment using Mistral AI based on content analysis.

## Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `tone` | Dropdown | `friendly` | Comment tone |
| `length` | Dropdown | `medium` | Comment length (short/medium/long) |
| `emoji_count` | Integer | `2` | Number of emoji to include |


## Input Ports

| Port | Type | Description |
|------|------|-------------|
| Execute In | Execute | Receives execution flow |
| caption | Data | Content description |
| category | Data | Content category |


## Output Ports

| Port | Type | Description |
|------|------|-------------|
| Execute Out | Execute | Continues after generation |
| comment_text | Data | Generated comment |
| diversity_score | Data | Diversity vs recent comments (0-1) |


## Usage Examples

### Example 1: AI-Powered Commenting

Generate diverse, natural comments.

**Workflow:**
```
AI Analyze → AI Comment(tone='friendly', length='medium') → Comment → Text Input → Post Comment
```



## Diversity System

Automatically checks last 20 comments to ensure variety. Regenerates if diversity score < 0.7.

See: [AI Comment Generator](https://github.com/CraftKontrol/CKSW-Wiki/wiki/AI-Comment-Generator)

## See Also

- [Node Editor](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Editor)
- [Node Categories Overview](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview)
