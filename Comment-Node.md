# Comment
## Version 1.000
### Author: Arnaud Cassone © Artcraft Visuals

>[CKSW](https://github.com/CraftKontrol/CKSW-Wiki/wiki/) > [Social Actions](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview#3-social-actions-9-nodes) > [Comment](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Comment-Node)

Opens the comment input field. Use with Text Input to write comment text.

## Parameters

*No parameters*

## Input Ports

| Port | Type | Description |
|------|------|-------------|
| Execute In | Execute | Receives execution flow |


## Output Ports

| Port | Type | Description |
|------|------|-------------|
| Execute Out | Execute | Continues after comment field opens |


## Usage Examples

### Example 1: AI Comment Workflow

Generate and post AI comment.

**Workflow:**
```
Screenshot → AI Analyze → AI Comment → Comment → Text Input → Post Comment
```



Opens comment sheet/dialog. Pair with Text Input and Post Comment.

## See Also

- [Node Editor](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Editor)
- [Node Categories Overview](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview)
