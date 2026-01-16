# Close Comments
## Version 1.000
### Author: Arnaud Cassone © Artcraft Visuals

>[CKSW](https://github.com/CraftKontrol/CKSW-Wiki/wiki/) > [Social Actions](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview#3-social-actions-9-nodes) > [Close Comments](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Close-Comments-Node)

Closes the comments section and returns to content.

## Parameters

*No parameters*

## Input Ports

| Port | Type | Description |
|------|------|-------------|
| Execute In | Execute | Receives execution flow |


## Output Ports

| Port | Type | Description |
|------|------|-------------|
| Execute Out | Execute | Continues after comments close |


## Usage Examples

### Example 1: Return to Feed

Close comments after reading.

**Workflow:**
```
Open Comments → [read comments] → Close Comments → Scroll Down
```



Returns to main content view.

## See Also

- [Node Editor](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Editor)
- [Node Categories Overview](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview)
