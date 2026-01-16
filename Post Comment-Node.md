# Post Comment
## Version 1.000
### Author: Arnaud Cassone © Artcraft Visuals

>[CKSW](https://github.com/CraftKontrol/CKSW-Wiki/wiki/) > [Social Actions](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview#3-social-actions-9-nodes) > [Post Comment](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Post-Comment-Node)

Submits the comment after text has been entered.

## Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `close_after` | Boolean | `true` | Close comment sheet after posting |


## Input Ports

| Port | Type | Description |
|------|------|-------------|
| Execute In | Execute | Receives execution flow |


## Output Ports

| Port | Type | Description |
|------|------|-------------|
| Execute Out | Execute | Continues after comment posted |
| success | Data | True if comment posted successfully |


## Usage Examples

### Example 1: Complete Comment Flow

Full commenting sequence.

**Workflow:**
```
Comment → Text Input('Great video!') → Post Comment → Wait(2s)
```



## Rate Limiting

- 10 comments/hour
- 50 comments/day

Strictly enforced. Violations may lead to shadowban.

## See Also

- [Node Editor](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Editor)
- [Node Categories Overview](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview)
