# Screenshot
## Version 1.000
### Author: Arnaud Cassone © Artcraft Visuals

>[CKSW](https://github.com/CraftKontrol/CKSW-Wiki/wiki/) > [Phone Actions](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview#2-phone-actions-12-nodes) > [Screenshot](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Screenshot-Node)

Captures a screenshot of the current screen.

The Screenshot node captures the current display of your Android device and saves it as a PNG image file. This is essential for AI-powered content analysis, visual documentation, OCR operations, and archiving content. The captured image includes everything visible on screen at the moment of capture, providing a perfect snapshot for downstream processing.

**Key characteristics:**
- Captures full screen image at device resolution
- Saves as PNG format (lossless quality)
- Returns file path for use in downstream nodes
- Fast execution (typically <500ms)
- Essential for AI analysis and OCR workflows

**How it works:**
1. Screenshot node receives execution flow
2. Sends ADB screencap command to device
3. Device captures current framebuffer to PNG
4. File transfers to computer via ADB
5. Saves to specified directory with timestamp filename
6. Returns file path through data output port
7. Execution continues to next node

**Parameters:**
- **save_path**: Directory where screenshots are saved (default: 'screenshots/')
- **filename**: Custom filename or 'auto' for timestamp (default: 'auto')

**Automatic naming:**
When filename='auto', generates timestamps:
- Format: `screenshot_YYYYMMDD_HHMMSS.png`
- Example: `screenshot_20250116_143022.png`
- Prevents overwriting previous captures
- Sortable by capture time

**Custom naming:**
Specify exact filename for specific purposes:
```python
Screenshot(filename='like_button_test.png')
Screenshot(filename='video_{loop_index}.png')
```

**When to use:**
- Before AI Analyze for content classification
- Before Image Caption for visual description
- Before OCR for text extraction
- Documentation and debugging
- Creating training data
- Visual workflow verification
- Archiving content for later review

**Output data:**
- **image_path**: Full path to saved screenshot file
- Can be connected to Image Caption, OCR, or stored in Context

**File storage:**
Screenshots accumulate in the save directory. Consider:
- Periodic cleanup of old screenshots
- Organize by date subdirectories
- Archive important captures separately
- Monitor disk space usage

**Best practices:**
- Add Wait(0.5s) after Screenshot to ensure file is saved
- Pause videos before screenshot (especially TikTok)
- Use descriptive filenames for specific captures
- Clean up old screenshots regularly
- Screenshot BEFORE actions that change UI
- Store path in Context if needed multiple times

**Platform-specific tips:**

**TikTok:**
```
Pause Video → Wait(0.5s) → Screenshot → Image Caption
```
Pausing prevents motion blur and ensures stable UI for dump operations.

**Instagram:**
```
Screenshot → Wait(0.5s) → Open Description → Screenshot
```
Capture both collapsed and expanded description views.

**Common patterns:**
```
Loop → 
    Scroll Down → Wait(2s) →
    Screenshot → 
    Image Caption → 
    AI Analyze → 
    Context Set(category={category}) →
    Log('Captured: {category}')
```

This captures and categorizes multiple content pieces automatically.

## Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `save_path` | String | `screenshots/` | Save directory |
| `filename` | String | `auto` | Filename (auto generates timestamp) |


## Input Ports

| Port | Type | Description |
|------|------|-------------|
| Execute In | Execute | Receives execution flow |


## Output Ports

| Port | Type | Description |
|------|------|-------------|
| Execute Out | Execute | Continues after capture |
| image_path | Data | Path to saved screenshot |


## Usage Examples

### Example 1: Capture for AI Analysis

Screenshot then analyze with AI.

**Workflow:**
```
Screenshot → Image Caption → AI Analyze → AI Decision
```



## Output

Screenshots saved to `screenshots/` folder with timestamp: `screenshot_20250120_143022.png`

## See Also

- [Node Editor](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Editor)
- [Node Categories Overview](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview)
