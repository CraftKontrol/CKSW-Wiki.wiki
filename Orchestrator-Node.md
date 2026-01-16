# Orchestrator
## Version 1.000
### Author: Arnaud Cassone © Artcraft Visuals

>[CKSW](https://github.com/CraftKontrol/CKSW-Wiki/wiki/) > [Data Nodes](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview#5-data-nodes-6-nodes) > [Orchestrator](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Orchestrator-Node)

Advanced multi-action coordinator with integrated AI decision-making. Manages complex engagement strategies considering history, diversity, and rate limits.

## Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `strategy` | Dropdown | `balanced` | Engagement strategy |
| `max_actions` | Integer | `3` | Max actions per content |


## Input Ports

| Port | Type | Description |
|------|------|-------------|
| Execute In | Execute | Receives execution flow |
| category | Data | Content category |
| quality | Data | Content quality |


## Output Ports

| Port | Type | Description |
|------|------|-------------|
| Execute Out | Execute | Continues after orchestration |
| action_plan | Data | Ordered list of actions to perform |


## Usage Examples

### Example 1: Smart Engagement

Orchestrator decides multi-action strategy.

**Workflow:**
```
AI Analyze → Orchestrator(strategy='balanced') → [execute action plan]
```



## Strategies

- **passive**: View only, rare engagement
- **balanced**: Mix of likes and occasional comments
- **active**: Frequent engagement, comments, follows
- **aggressive**: Maximum engagement

See: [Advanced Systems](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Advanced-Systems)

## See Also

- [Node Editor](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Editor)
- [Node Categories Overview](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview)
