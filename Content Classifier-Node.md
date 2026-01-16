# Content Classifier
## Version 1.000
### Author: Arnaud Cassone © Artcraft Visuals

>[CKSW](https://github.com/CraftKontrol/CKSW-Wiki/wiki/) > [AI Nodes](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview#4-ai-nodes-4-nodes) > [Content Classifier](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Content-Classifier-Node)

Lightweight content classifier using rule-based logic (no AI). Fast alternative to AI Analyze for simple classification.

## Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `use_labels` | Boolean | `true` | Classify based on image labels |
| `use_text` | Boolean | `true` | Classify based on text content |


## Input Ports

| Port | Type | Description |
|------|------|-------------|
| Execute In | Execute | Receives execution flow |
| labels | Data | Image labels |
| text | Data | Text content |


## Output Ports

| Port | Type | Description |
|------|------|-------------|
| Execute Out | Execute | Continues after classification |
| category | Data | Classified category |


## Usage Examples

### Example 1: Quick Classification

Fast rule-based categorization.

**Workflow:**
```
Image Caption → Content Classifier → Log(Category: {category})
```



## Rules

- dance/music labels → dance_music
- food/cooking labels → daily_life
- #funny/#comedy → funny_comedy
- Default → other

Faster than AI but less accurate.

## See Also

- [Node Editor](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Editor)
- [Node Categories Overview](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview)
