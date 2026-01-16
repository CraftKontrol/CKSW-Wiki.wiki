# AI Analyze
## Version 1.000
### Author: Arnaud Cassone © Artcraft Visuals

>[CKSW](https://github.com/CraftKontrol/CKSW-Wiki/wiki/) > [AI Nodes](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview#4-ai-nodes-4-nodes) > [AI Analyze](https://github.com/CraftKontrol/CKSW-Wiki/wiki/AI-Analyze-Node)

Analyzes content using Mistral AI and classifies it into categories. Assesses quality, sentiment, and engagement potential.

## Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `categories` | List | `auto` | Available categories for classification |


## Input Ports

| Port | Type | Description |
|------|------|-------------|
| Execute In | Execute | Receives execution flow |
| caption | Data | Content description |
| labels | Data | Image labels (from Image Caption) |


## Output Ports

| Port | Type | Description |
|------|------|-------------|
| Execute Out | Execute | Continues after analysis |
| category | Data | Classified category |
| quality | Data | Quality rating (low/medium/high) |
| sentiment | Data | Sentiment (negative/neutral/positive) |
| engagement_score | Data | Engagement potential (1-10) |


## Usage Examples

### Example 1: Complete Analysis Pipeline

Capture, caption, and analyze.

**Workflow:**
```
Screenshot → Image Caption → AI Analyze → Log(Category: {category}, Quality: {quality})
```



## Configuration

Settings → Mistral AI:
- API Key required
- Model: mistral-small-latest (recommended)
- Temperature: 0.2 (consistent classification)

See: [AI Content Analyzer](https://github.com/CraftKontrol/CKSW-Wiki/wiki/AI-Content-Analyzer)

## See Also

- [Node Editor](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Editor)
- [Node Categories Overview](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview)
