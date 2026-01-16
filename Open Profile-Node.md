# Open Profile
## Version 1.000
### Author: Arnaud Cassone © Artcraft Visuals

>[CKSW](https://github.com/CraftKontrol/CKSW-Wiki/wiki/) > [Phone Actions](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview#2-phone-actions-12-nodes) > [Open Profile](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Open-Profile-Node)

Opens the creator's profile from a video or post.

## Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `method` | Dropdown | `tap_username` | How to open (tap_username, swipe_left) |


## Input Ports

| Port | Type | Description |
|------|------|-------------|
| Execute In | Execute | Receives execution flow |


## Output Ports

| Port | Type | Description |
|------|------|-------------|
| Execute Out | Execute | Continues after profile opens |


## Usage Examples

### Example 1: View Creator Profile

Open profile to check follower count.

**Workflow:**
```
Open Profile → Wait(2s) → Social Extract('followers') → Log
```



Platform-specific: TikTok swipes left, Instagram taps username.

## See Also

- [Node Editor](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Editor)
- [Node Categories Overview](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview)
