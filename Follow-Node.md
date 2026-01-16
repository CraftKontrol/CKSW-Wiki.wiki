# Follow
## Version 1.000
### Author: Arnaud Cassone © Artcraft Visuals

>[CKSW](https://github.com/CraftKontrol/CKSW-Wiki/wiki/) > [Social Actions](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview#3-social-actions-9-nodes) > [Follow](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Follow-Node)

Follows the creator of current content.

## Parameters

*No parameters*

## Input Ports

| Port | Type | Description |
|------|------|-------------|
| Execute In | Execute | Receives execution flow |


## Output Ports

| Port | Type | Description |
|------|------|-------------|
| Execute Out | Execute | Continues after follow |
| success | Data | True if follow successful |


## Usage Examples

### Example 1: Follow High-Quality Creators

Follow if content is excellent.

**Workflow:**
```
AI Analyze → Condition(quality=='high' AND engagement_score>=9) → TRUE: Follow
```



## Rate Limiting

- 20 follows/hour
- 100 follows/day

Following too many too quickly triggers anti-spam.

## See Also

- [Node Editor](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Editor)
- [Node Categories Overview](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview)
