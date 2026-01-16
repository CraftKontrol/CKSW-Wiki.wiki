# Scroll Down
## Version 1.000
### Author: Arnaud Cassone © Artcraft Visuals

>[CKSW](https://github.com/CraftKontrol/CKSW-Wiki/wiki/) > [Phone Actions](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview#2-phone-actions-12-nodes) > [Scroll Down](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Scroll-Down-Node)

Scrolls downward on the screen (swipe up gesture). Most common action for browsing feeds.

The Scroll Down node is one of the most frequently used nodes in social media automation. It performs a vertical scrolling gesture that moves content downward, revealing new items above. For the user, this means swiping finger upward, which is the natural browsing gesture on mobile apps. In TikTok, one scroll typically advances to the next video.

**Key characteristics:**
- Optimized for feed navigation and browsing
- Predefined coordinates for vertical scrolling
- Configurable distance and speed
- Simpler configuration than generic Swipe node
- Essential for automated content discovery

**How it works:**
1. Scroll Down node receives execution flow
2. Calculates start point (high Y position) and end point (low Y position)
3. Uses center X coordinate for device width
4. Executes upward swipe gesture
5. Content scrolls down, revealing next items
6. For TikTok: Advances to next video
7. Execution continues after scroll completes

**Parameters:**
- **distance**: Scroll distance in pixels (default: 800, ~one full screen)
- **duration_ms**: Scroll duration in milliseconds (default: 300, natural speed)

**Platform-specific behavior:**

**TikTok:**
- One scroll = one video advance
- Distance: 800-1000 pixels recommended
- Duration: 300ms for natural feel
- Content loads immediately after scroll

**Instagram Feed:**
- Variable scroll distance based on post sizes
- May need multiple scrolls per post
- Distance: 600-1200 pixels
- Duration: 300-400ms

**When to use:**
- Browsing through For You feeds
- Discovering new content automatically
- Moving through video timelines
- Scrolling lists and galleries
- Feed automation workflows
- Content collection loops

**Best practices:**
- Always add Wait(1-2s) after scroll to let content load
- Use in Loop nodes for browsing multiple items
- Check rate limits in long loop sequences
- Combine with Screenshot for content capture
- Pair with Page Detect to verify feed view
- Monitor for end-of-feed conditions

**Timing recommendations:**
- Fast browsing: 300ms duration, 0.5s wait
- Natural browsing: 300ms duration, 1-2s wait
- Analytical browsing: 300ms duration, 3-5s wait (allows full content load)

**Common patterns:**
```
Start → Open App → Wait(3s) → 
Loop(10) → 
    Scroll Down → 
    Wait(2s) → 
    Screenshot → 
    AI Analyze → 
    Condition(quality=='high') → Like → 
End
```

This is a complete feed browsing workflow: open app, scroll through 10 videos, analyze each, like high-quality ones.

## Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `distance` | Integer | `800` | Scroll distance in pixels |
| `duration_ms` | Integer | `300` | Scroll duration |


## Input Ports

| Port | Type | Description |
|------|------|-------------|
| Execute In | Execute | Receives execution flow |


## Output Ports

| Port | Type | Description |
|------|------|-------------|
| Execute Out | Execute | Continues after scroll |


## Usage Examples

### Example 1: Browse Feed

Scroll through TikTok For You page.

**Workflow:**
```
Start → Open App → Loop(10) → Scroll Down → Wait(2s) → Like → End
```



## TikTok Feed Navigation

For TikTok, one scroll = one video. Use in loops to browse multiple videos.

## See Also

- [Node Editor](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Editor)
- [Node Categories Overview](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview)
