# Anchor Tap
## Version 1.000
### Author: Arnaud Cassone © Artcraft Visuals

>[CKSW](https://github.com/CraftKontrol/CKSW-Wiki/wiki/) > [Phone Actions](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview#2-phone-actions-12-nodes) > [Anchor Tap](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Anchor-Tap-Node)

Taps a learned UI element by name. Uses fallback strategies if element not found.

The Anchor Tap node is the intelligent, reliable way to tap UI elements. Instead of using fixed coordinates like the Tap node, Anchor Tap finds elements dynamically using resource IDs, fallback IDs, content descriptions, and bounds learned through Learn Mode. This makes workflows robust across different devices, app versions, and UI states.

**Key characteristics:**
- Taps learned elements by name (not coordinates)
- Uses multi-tier fallback strategies for reliability
- Dynamically finds elements in current UI hierarchy
- More robust than fixed coordinate taps
- Essential for reliable UI automation

**How it works:**
1. Anchor Tap node receives execution flow with element name
2. Loads learned element configuration for that name
3. Performs UI Dump to get current screen hierarchy
4. Searches hierarchy using fallback strategy:
   - Try primary resource-id
   - Try fallback resource-ids
   - Try fallback content-desc
   - Try bounds position (last resort)
5. If found: Calculates center point of element
6. Applies random offset (if enabled)
7. Executes tap at calculated position
8. Returns success/failure status
9. Execution continues

**Parameters:**
- **element_name**: Identifier of learned element (e.g., 'like_icon', 'follow_button')
- **timeout**: Maximum time to wait for element to appear (default: 5.0s)

**Fallback strategy (automatic):**

**Tier 1: Primary resource-id**
```
resource-id="like_icon"
```
Most reliable, try first.

**Tier 2: Fallback resource-ids**
```
resource-ids=["like", "heart_icon", "favorite"]
```
Partial matches, handles variations.

**Tier 3: Fallback content-desc**
```
content-desc contains "like" (case-insensitive)
```
Accessibility descriptions.

**Tier 4: Bounds position**
```
bounds=[915,1544][1011,1640]
```
Last resort, position-based.

**Learning elements:**
Before using Anchor Tap, teach the system with Learn Mode:

1. Open Learn Mode (Ctrl+L)
2. Capture current screen
3. Click element you want to learn
4. System extracts all properties
5. Give element a name (e.g., 'like_button')
6. Save element configuration

Configuration saved to: `platforms/{platform}/{platform}_elements.json`

**When to use:**
- Tapping buttons, icons, any UI element
- Anywhere fixed coordinates would be unreliable
- Cross-device workflows
- After app updates that might change layouts
- Any repeating UI interaction

**Why Anchor Tap vs Tap:**

**Use Anchor Tap when:**
- Element has resource-id or content-desc
- UI layout might change
- Supporting multiple devices
- App versions vary
- Reliability is critical

**Use plain Tap when:**
- Element has no identifiers
- Custom calculated positions
- Temporary/one-off taps
- Specific coordinate precision needed

**Best practices:**
- Learn all elements before building workflows
- Use descriptive element names
- Test learned elements with Learn Mode test feature
- Update learned elements if app UI changes
- Set appropriate timeout (5s usually sufficient)
- Add Wait(0.5-1s) after Anchor Tap

**Error handling:**
Anchor Tap fails if:
- Element name not learned
- Element not currently visible on screen
- UI has changed significantly since learning
- Timeout exceeded

Check `success` output port to handle failures:
```
Anchor Tap('like_icon') → 
Condition(success==true) → 
    TRUE: Wait(0.5s) → [continue] →
    FALSE: Log('Like failed') → [fallback action] →
```

**Common patterns:**
```
Loop(10) →
    Scroll Down → Wait(2s) →
    Anchor Tap('like_icon') → Wait(0.5s) →
End
```

Reliable like automation using learned elements.

```
Page Detect → Condition(page_type=='for_you_feed') →
    TRUE: Anchor Tap('like_icon') →
    FALSE: Anchor Tap('home_tab') → Wait(2s) → [retry] →
```

Verify page before tapping, navigate if wrong page.

## Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `element_name` | String | `` | Learned element identifier |
| `timeout` | Float | `5.0` | Max time to find element |


## Input Ports

| Port | Type | Description |
|------|------|-------------|
| Execute In | Execute | Receives execution flow |


## Output Ports

| Port | Type | Description |
|------|------|-------------|
| Execute Out | Execute | Continues after tap |
| success | Data | True if element found and tapped |


## Usage Examples

### Example 1: Like Button

Tap learned like button.

**Workflow:**
```
Anchor Tap('like_icon') → Wait(1s)
```



## Learn Elements First

Use **Learn Mode** (Ctrl+L) to teach the system where buttons are before using Anchor Tap.

## See Also

- [Node Editor](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Editor)
- [Node Categories Overview](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview)
