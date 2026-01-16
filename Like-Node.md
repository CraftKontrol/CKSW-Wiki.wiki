# Like
## Version 1.000
### Author: Arnaud Cassone © Artcraft Visuals

>[CKSW](https://github.com/CraftKontrol/CKSW-Wiki/wiki/) > [Social Actions](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview#3-social-actions-9-nodes) > [Like](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Like-Node)

Likes the current content (video, post, etc). Automatically finds and taps the like button using learned elements.

## Parameters

*No parameters*

## Input Ports

| Port | Type | Description |
|------|------|-------------|
| Execute In | Execute | Receives execution flow |


## Output Ports

| Port | Type | Description |
|------|------|-------------|
| Execute Out | Execute | Continues after like |
| success | Data | True if like successful |


## Usage Examples

### Example 1: Simple Like

Like current video.

**Workflow:**
```
Start → Open App → Scroll Down → Like → End
```

### Example 2: Conditional Like

Like only high-quality content.

**Workflow:**
```
Screenshot → AI Analyze → Condition(quality=='high') → TRUE: Like
```



## Rate Limiting

**TikTok Limits**:
- 30 likes/hour
- 200 likes/day

Exceeding limits may result in temporary restrictions.

## Learn Like Button

Use Learn Mode to teach system where like button is for your platform.

## See Also

- [Node Editor](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Editor)
- [Node Categories Overview](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview)
