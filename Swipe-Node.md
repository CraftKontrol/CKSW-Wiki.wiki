# Swipe
## Version 1.000
### Author: Arnaud Cassone © Artcraft Visuals

>[CKSW](https://github.com/CraftKontrol/CKSW-Wiki/wiki/) > [Phone Actions](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview#2-phone-actions-12-nodes) > [Swipe](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Swipe-Node)

Performs a swipe gesture from one point to another.

The Swipe node creates a touch gesture that moves from a starting coordinate to an ending coordinate over a specified duration. This simulates a finger dragging across the screen and is used for scrolling, swiping between pages, pulling to refresh, and navigating gesture-based interfaces. The swipe speed and distance affect how the UI responds.

**Key characteristics:**
- Four-coordinate definition (start X/Y, end X/Y)
- Configurable duration controls swipe speed
- Supports all directions (up, down, left, right, diagonal)
- Can be gentle (slow) or quick (fast) based on duration
- Essential for feed navigation and gesture controls

**How it works:**
1. Swipe node receives execution flow
2. Calculates swipe path from start to end coordinates
3. Sends ADB swipe command with start, end, and duration
4. Device simulates continuous touch motion along path
5. UI responds to gesture (scrolls, swipes, etc.)
6. Execution continues after swipe completes

**Parameters:**
- **start_x**: Starting X coordinate (pixels, default: 500)
- **start_y**: Starting Y coordinate (pixels, default: 1500)
- **end_x**: Ending X coordinate (pixels, default: 500)
- **end_y**: Ending Y coordinate (pixels, default: 500)
- **duration_ms**: Swipe duration in milliseconds (default: 300)

**Swipe directions:**
- **Up** (scroll down content): High Y → Low Y, same X
  - Example: start(500,1500) → end(500,500)
- **Down** (scroll up content): Low Y → High Y, same X  
  - Example: start(500,500) → end(500,1500)
- **Left** (next page): High X → Low X, same Y
  - Example: start(900,1000) → end(100,1000)
- **Right** (previous page): Low X → High X, same Y
  - Example: start(100,1000) → end(900,1000)
- **Diagonal**: Change both X and Y for angled swipes

**Duration guidelines:**
- **100-200ms**: Quick flick (fast scroll)
- **300-500ms**: Normal swipe (standard scroll)
- **500-1000ms**: Slow drag (controlled movement)
- **1000ms+**: Very slow (pull-to-refresh actions)

**When to use:**
- Scrolling through feeds or lists
- Swiping between pages/tabs
- Pull-to-refresh gestures
- Dismissing notifications
- Custom gesture navigation
- Drawer/menu opening

**Scroll Up vs Scroll Down nodes:**
For simple vertical scrolling, use the dedicated Scroll Up/Down nodes instead. They automatically handle coordinates and provide simpler configuration. Use Swipe node when you need:
- Custom directions (horizontal, diagonal)
- Precise control over start/end points
- Variable swipe speeds
- Complex gesture patterns

**Best practices:**
- Use center X coordinate for vertical swipes (device-width / 2)
- Start Y ~80% down for scroll up, ~20% down for scroll down
- Standard duration: 300ms for natural feel
- Add Wait(0.5-1s) after swipes to let content settle
- Test on your device - optimal values vary

**Common patterns:**
```
Loop(10) → Swipe(start_x=500, start_y=1500, end_x=500, end_y=500, duration=300) → 
Wait(1s) → Screenshot → AI Analyze
```

This scrolls through content with natural timing, analyzing each screen.

## Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `start_x` | Integer | `500` | Starting X |
| `start_y` | Integer | `1500` | Starting Y |
| `end_x` | Integer | `500` | Ending X |
| `end_y` | Integer | `500` | Ending Y |
| `duration_ms` | Integer | `300` | Swipe duration in milliseconds |


## Input Ports

| Port | Type | Description |
|------|------|-------------|
| Execute In | Execute | Receives execution flow |


## Output Ports

| Port | Type | Description |
|------|------|-------------|
| Execute Out | Execute | Continues after swipe |


## Usage Examples

### Example 1: Swipe Left

Swipe from right to left.

**Workflow:**
```
Swipe(start_x=900, start_y=1000, end_x=100, end_y=1000, duration=300)
```



## Swipe Directions

- **Left**: High x → Low x
- **Right**: Low x → High x
- **Up**: High y → Low y
- **Down**: Low y → High y

## See Also

- [Node Editor](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Editor)
- [Node Categories Overview](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview)
