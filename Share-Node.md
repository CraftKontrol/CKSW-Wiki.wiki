# Share
## Version 1.000
### Author: Arnaud Cassone © Artcraft Visuals

>[CKSW](https://github.com/CraftKontrol/CKSW-Wiki/wiki/) > [Social Actions](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview#3-social-actions-9-nodes) > [Share](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Share-Node)

Opens the share dialog for current content.

## Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `target` | Dropdown | `copy_link` | Share destination |


## Input Ports

| Port | Type | Description |
|------|------|-------------|
| Execute In | Execute | Receives execution flow |


## Output Ports

| Port | Type | Description |
|------|------|-------------|
| Execute Out | Execute | Continues after share |


## Usage Examples

### Example 1: Copy Link

Copy content link to clipboard.

**Workflow:**
```
Share(target='copy_link') → Wait(1s)
```



Share targets: copy_link, instagram, whatsapp, messages

## See Also

- [Node Editor](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Editor)
- [Node Categories Overview](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview)
