# Wait
## Version 1.000
### Author: Arnaud Cassone © Artcraft Visuals

>[CKSW](https://github.com/CraftKontrol/CKSW-Wiki/wiki/) > [Flow Control](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview#1-flow-control-8-nodes) > [Wait](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Wait-Node)

Pauses workflow execution for a specified duration.

The Wait node introduces a delay in your workflow execution. This is critical for social media automation to simulate human behavior, allow UI elements to load, respect rate limits, and avoid triggering anti-bot detection. The node can add randomization to wait times, making delays more natural and human-like.

**Key characteristics:**
- Configurable delay duration in seconds
- Optional randomization (±20% variance)
- Blocks execution during wait period
- No data processing, pure timing control
- Essential for rate limiting and human-like behavior

**How it works:**
1. Wait node receives execution flow
2. Calculates actual wait time (base duration ± random variance if enabled)
3. Pauses execution for calculated duration
4. After delay completes, activates output port
5. Execution continues to next node

**Parameters:**
- **duration**: Base wait time in seconds (default: 1.0)
- **randomize**: Add random variation ±20% (default: true)

**Randomization behavior:**
When `randomize=true`:
- `duration=1.0s` → Actual wait: 0.8s to 1.2s
- `duration=2.0s` → Actual wait: 1.6s to 2.4s
- `duration=5.0s` → Actual wait: 4.0s to 6.0s

This variance makes automation appear more human-like and helps avoid pattern detection.

**When to use:**
- Between actions to simulate human thinking time
- After UI changes to allow elements to load
- After scrolling to let content stabilize
- Between API calls to respect rate limits
- After opening apps to wait for launch
- Between comments to avoid spam detection
- After screenshots to ensure image is saved

**Recommended durations:**
- After app launch: 3-5 seconds
- Between scrolls: 1-2 seconds
- After tapping buttons: 0.5-1 second
- Between comments: 2-5 seconds
- After screenshots: 0.5 seconds
- In loops: 1-2 seconds minimum

**Best practices:**
- Always enable randomization for natural behavior
- Use longer waits for user-visible actions
- Shorter waits for backend operations
- Add waits after every action that changes UI
- Consider cumulative wait time in loops

**Common patterns:**
```
Scroll Down → Wait(2s) → Screenshot → Wait(0.5s) → AI Analyze
```

This ensures content loads after scroll and screenshot is saved before analysis.

## Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `duration` | Float | `1.0` | Wait time in seconds |
| `randomize` | Boolean | `true` | Add random variation (±20%) |


## Input Ports

| Port | Type | Description |
|------|------|-------------|
| Execute In | Execute | Receives execution flow |


## Output Ports

| Port | Type | Description |
|------|------|-------------|
| Execute Out | Execute | Continues after wait |


## Usage Examples

### Example 1: Delay Between Actions

Wait 2 seconds between scroll and like.

**Workflow:**
```
Scroll Down → Wait(2s) → Like
```



## Randomization

With `randomize=true`, actual wait time varies:- `duration=2.0` → Random wait between 1.6s - 2.4s
- Creates human-like behavior
- Avoids detection

## See Also

- [Node Editor](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Editor)
- [Node Categories Overview](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview)
