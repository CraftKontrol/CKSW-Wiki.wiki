# Scroll Up
## Version 1.000
### Author: Arnaud Cassone © Artcraft Visuals

>[CKSW](https://github.com/CraftKontrol/CKSW-Wiki/wiki/) > [Phone Actions](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview#2-phone-actions-12-nodes) > [Scroll Up](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Scroll-Up-Node)

Scrolls upward on the screen (swipe down gesture).

The Scroll Up node performs a vertical scrolling gesture that moves content upward on the screen. From the user's perspective, this means swiping your finger downward, which causes the content to scroll up and reveal items that were below. This is commonly used for navigating backwards through feeds, returning to previous content, or moving up through long lists.

**Key characteristics:**
- Predefined vertical swipe gesture (optimized coordinates)
- Configurable scroll distance and duration
- Simpler than Swipe node for basic vertical scrolling
- Automatically centered horizontally
- Useful for reversing scroll direction in feeds

**How it works:**
1. Scroll Up node receives execution flow
2. Calculates start point (low Y position) and end point (high Y position)
3. Uses center X coordinate for device width
4. Executes swipe gesture from bottom to top region
5. Content scrolls upward, revealing lower items
6. Execution continues after scroll completes

**Parameters:**
- **distance**: Scroll distance in pixels (default: 800)
- **duration_ms**: Scroll duration in milliseconds (default: 300)

**When to use:**
- Navigating back up through scrolled content
- Returning to top of feeds or lists
- Reversing accidental over-scrolling
- Moving to previous items in vertical layouts
- Accessing content above current view

**Scroll direction clarification:**
- **Scroll Up** = Content moves UP = Swipe finger DOWN
- Reveals content that was below current view
- Opposite of natural reading/browsing direction

**Best practices:**
- Less common than Scroll Down for feed browsing
- Useful in loops that occasionally reverse direction
- Add Wait(0.5-1s) after scrolling to let content settle
- Consider using for random browsing patterns (mix up/down)
- Test distance value on your specific device

**Common patterns:**
```
Loop(5) → Scroll Down → Wait(1s) → End → 
Scroll Up → Scroll Up → Wait(1s)
```

This scrolls down 5 times, then scrolls back up twice.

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

### Example 1: Scroll to Top

Scroll upward through content.

**Workflow:**
```
Loop(5) → Scroll Up → Wait(0.5s) → End
```



Scrolls content upward (finger swipes down).

## See Also

- [Node Editor](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Editor)
- [Node Categories Overview](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview)
