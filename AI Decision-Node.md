# AI Decision
## Version 1.000
### Author: Arnaud Cassone © Artcraft Visuals

>[CKSW](https://github.com/CraftKontrol/CKSW-Wiki/wiki/) > [AI Nodes](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview#4-ai-nodes-4-nodes) > [AI Decision](https://github.com/CraftKontrol/CKSW-Wiki/wiki/AI-Decision-Node)

Makes intelligent decisions using Mistral AI based on content analysis and action history. Chooses from available options considering quality, diversity, and rate limits.

## Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `options` | List | `like,comment,skip` | Available actions |


## Input Ports

| Port | Type | Description |
|------|------|-------------|
| Execute In | Execute | Receives execution flow |
| category | Data | Content category |
| quality | Data | Content quality |
| sentiment | Data | Content sentiment |


## Output Ports

| Port | Type | Description |
|------|------|-------------|
| Execute Out | Execute | Continues after decision |
| decision | Data | Chosen action |
| reasoning | Data | Decision reasoning |


## Usage Examples

### Example 1: Smart Engagement

Let AI decide like/comment/skip.

**Workflow:**
```
AI Analyze → AI Decision(options=['like','comment','skip']) → Condition(decision=='like'): Like
```



## Decision Factors

1. Content quality & sentiment
2. Recent action diversity
3. Platform rate limits
4. Category preferences

See: [AI Decision Maker](https://github.com/CraftKontrol/CKSW-Wiki/wiki/AI-Decision-Maker)

## See Also

- [Node Editor](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Editor)
- [Node Categories Overview](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview)
