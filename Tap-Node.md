# Tap
## Version 1.000
### Author: Arnaud Cassone © Artcraft Visuals

>[CKSW](https://github.com/CraftKontrol/CKSW-Wiki/wiki/) > [Phone Actions](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview#2-phone-actions-12-nodes) > [Tap](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Tap-Node)

Taps at specified screen coordinates.

The Tap node simulates a finger tap on the Android device screen at precise X,Y coordinates. This is one of the most fundamental actions in mobile automation, used to interact with buttons, icons, text fields, and any tappable UI element. The node supports optional randomization to add human-like variance to tap positions, helping avoid detection as automated behavior.

**Key characteristics:**
- Precise coordinate-based tapping
- Optional random offset (±10 pixels) for human-like behavior
- Supports dynamic coordinates from data inputs
- Works with learned elements via Anchor Tap for easier targeting
- Fast execution (typically <100ms)

**How it works:**
1. Tap node receives execution flow and coordinates
2. Applies random offset if enabled (±10px on X and Y)
3. Sends ADB tap command to device at calculated position
4. Device registers touch event at specified location
5. Node outputs success/failure status
6. Execution continues to next node

**Parameters:**
- **x**: X coordinate (pixels from left edge, default: 500)
- **y**: Y coordinate (pixels from top edge, default: 1000)
- **randomize_offset**: Add random ±10px variance (default: true)

**When to use:**
- Tapping buttons, icons, or UI elements at known positions
- Interacting with elements that don't have reliable resource-ids
- Custom tap positions calculated from Anchor Extract
- Precise positioning needed for specific UI areas
- Fallback when Anchor Tap fails to find element

**Finding coordinates:**
1. **Learn Mode** (recommended): Teach system element positions
2. **scrcpy + Developer Options**: Enable "Show taps" to see coordinates
3. **UI Dump**: Parse XML for element bounds, calculate center
4. **Screenshot + image editor**: Measure pixel positions
5. **Anchor Extract**: Get coords from learned elements programmatically

**Coordinate system:**
- Origin (0,0) is top-left corner of screen
- X increases from left to right
- Y increases from top to bottom
- Coordinates are in pixels
- Screen resolution varies by device (e.g., 1080x2340)

**Randomization benefits:**
With `randomize_offset=true`:
- Tap(500, 1000) → Actual tap: (490-510, 990-1010)
- Appears more human-like
- Reduces pattern detection risk
- Still accurate for most UI elements

**Best practices:**
- Use Anchor Tap instead when possible (more reliable)
- Enable randomization for natural behavior
- Account for different screen resolutions
- Test coordinates on your specific device
- Add Wait(0.5s) after taps to let UI respond
- Use Context variables for dynamic coordinates

**Common patterns:**
```
Anchor Extract('like_button') → Context Set(x={x}, y={y}) → 
Tap(x={x}, y={y}+50) → Wait(0.5s)
```

This extracts coordinates from learned element, then taps 50 pixels below it (offset tap).

## Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `x` | Integer | `500` | X coordinate |
| `y` | Integer | `1000` | Y coordinate |
| `randomize_offset` | Boolean | `true` | Add ±10px random offset |


## Input Ports

| Port | Type | Description |
|------|------|-------------|
| Execute In | Execute | Receives execution flow |
| x | Data | Dynamic X coordinate (optional) |
| y | Data | Dynamic Y coordinate (optional) |


## Output Ports

| Port | Type | Description |
|------|------|-------------|
| Execute Out | Execute | Continues after tap |


## Usage Examples

### Example 1: Tap Specific Location

Tap at fixed coordinates.

**Workflow:**
```
Start → Tap(x=500, y=1000) → End
```

### Example 2: Tap from Anchor

Get coordinates from learned element.

**Workflow:**
```
Anchor Extract(like_icon) → Tap
```



## Finding Coordinates

Use **Learn Mode** to find element coordinates automatically, or use scrcpy with **Settings → Developer Options → Show Taps** enabled.

## See Also

- [Node Editor](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Editor)
- [Node Categories Overview](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview)
