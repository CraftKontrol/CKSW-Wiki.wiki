# UI Dump
## Version 1.000
### Author: Arnaud Cassone © Artcraft Visuals

>[CKSW](https://github.com/CraftKontrol/CKSW-Wiki/wiki/) > [Phone Actions](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview#2-phone-actions-12-nodes) > [UI Dump](https://github.com/CraftKontrol/CKSW-Wiki/wiki/UI-Dump-Node)

Exports the current UI hierarchy as XML for element analysis.

The UI Dump node captures the complete UI hierarchy of the current Android screen as an XML file. This XML contains detailed information about every UI element visible on screen: resource IDs, class names, text content, coordinates, and properties. It's essential for Learn Mode, Page Detection, element finding, and debugging UI interactions.

**Key characteristics:**
- Captures full UI tree structure as XML
- Includes all element properties and attributes
- Returns XML file path for parsing
- Required for Page Detection and UI Search nodes
- Critical for Learn Mode element discovery

**How it works:**
1. UI Dump node receives execution flow
2. Sends ADB uiautomator dump command to device
3. Device generates XML hierarchy of current view
4. XML file transfers to computer via ADB
5. Saves to specified directory with timestamp
6. Returns XML path through data output port
7. UIAutomator module can parse this XML
8. Execution continues to next node

**Parameters:**
- **save_path**: Directory where dumps are saved (default: 'ui_dumps/')

**XML structure example:**
```xml
<hierarchy>
  <node resource-id="like_icon" 
        class="android.widget.ImageView"
        text=""
        content-desc="Like"
        bounds="[915,1544][1011,1640]"
        clickable="true"
        enabled="true"/>
  <node resource-id="comment_icon".../>
</hierarchy>
```

**Element information captured:**
- **resource-id**: Unique identifier for element
- **class**: Widget type (Button, ImageView, TextView, etc.)
- **text**: Visible text content
- **content-desc**: Accessibility description
- **bounds**: Screen coordinates [x1,y1][x2,y2]
- **clickable**: Whether element responds to taps
- **enabled**: Whether element is active
- **checkable/checked**: For checkbox/toggle elements

**When to use:**
- Before Page Detect node for page identification
- With UI Search to find elements by properties
- During Learn Mode for element discovery
- Debugging element finding issues
- Analyzing app structure and IDs
- Verifying element existence before actions

**Critical for:**
- **Learn Mode**: Finding elements to teach system
- **Page Detection**: Matching current screen against signatures
- **UI Search**: Locating elements dynamically
- **Anchor Tap**: Finding learned element positions

**Platform-specific issues:**

**TikTok:**
UI Dump sometimes returns empty XML during video playback. **Solution:**
```
Pause Video → Wait(0.5s) → UI Dump
```

The pause stabilizes UI and ensures successful dump.

**Why it fails:**
- Video player overlay interferes with uiautomator
- Rapid UI updates during playback
- Hardware acceleration conflicts
- Solution: Pause video to freeze UI

**Best practices:**
- Always check if dump succeeded (XML file size > 0)
- Pause videos before dumping (especially TikTok)
- Add Wait(0.5s) after UI changes before dumping
- Cache dump results if analyzing multiple times
- Clean up old dump files regularly
- Use descriptive filenames for specific scenarios

**Performance:**
- Dump execution: 200-500ms
- XML parsing: 50-100ms
- Total: ~300-600ms per dump
- Relatively expensive operation

**Common patterns:**
```
UI Dump → Page Detect → Condition(page_type=='for_you_feed') → 
    TRUE: [feed actions] →
    FALSE: [navigate to feed] →
```

This verifies current page before proceeding with actions.

```
Pause Video → Wait(0.5s) → UI Dump → UI Search('like_icon') → 
Condition(found==true) → Anchor Tap('like_icon')
```

TikTok-specific: Pause, dump, find element, tap.

## Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `save_path` | String | `ui_dumps/` | Save directory |


## Input Ports

| Port | Type | Description |
|------|------|-------------|
| Execute In | Execute | Receives execution flow |


## Output Ports

| Port | Type | Description |
|------|------|-------------|
| Execute Out | Execute | Continues after dump |
| xml_path | Data | Path to UI dump XML |


## Usage Examples

### Example 1: Page Detection

Dump UI then detect current page.

**Workflow:**
```
UI Dump → Page Detect → Log
```



## When UI Dump Fails

**TikTok Issue**: Sometimes UI dump returns empty. Solution: Pause video first, then dump.

```
Pause Video → Wait(0.5s) → UI Dump
```

## See Also

- [Node Editor](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Editor)
- [Node Categories Overview](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview)
