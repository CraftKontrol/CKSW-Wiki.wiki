# Social Extract
## Version 1.000
### Author: Arnaud Cassone © Artcraft Visuals

>[CKSW](https://github.com/CraftKontrol/CKSW-Wiki/wiki/) > [UI Detection](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview#6-ui-detection-5-nodes) > [Social Extract](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Social-Extract-Node)

Extracts social metrics from current content (likes, comments, shares, followers).

## Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `metric` | Dropdown | `all` | Metric to extract |


## Input Ports

| Port | Type | Description |
|------|------|-------------|
| Execute In | Execute | Receives execution flow |


## Output Ports

| Port | Type | Description |
|------|------|-------------|
| Execute Out | Execute | Continues after extraction |
| likes | Data | Like count |
| comments | Data | Comment count |
| shares | Data | Share count |
| followers | Data | Follower count (if on profile) |


## Usage Examples

### Example 1: Extract Engagement Metrics

Get likes/comments counts.

**Workflow:**
```
Social Extract(metric='all') → Log('Likes: {likes}, Comments: {comments}')
```



Platform-specific. TikTok shows likes, Instagram shows likes+comments.

## See Also

- [Node Editor](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Editor)
- [Node Categories Overview](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview)
