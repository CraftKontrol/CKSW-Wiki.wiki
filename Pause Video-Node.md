# Pause Video
## Version 1.000
### Author: Arnaud Cassone © Artcraft Visuals

>[CKSW](https://github.com/CraftKontrol/CKSW-Wiki/wiki/) > [Social Actions](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview#3-social-actions-9-nodes) > [Pause Video](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Pause-Video-Node)

Pauses video playback by tapping screen center. Essential for TikTok before UI dumps or OCR.

The Pause Video node stops video playback by tapping the center of the screen. This simple action is absolutely critical for TikTok automation because many operations (UI Dump, OCR, Screenshot analysis, Image Caption) fail or return incorrect results during active video playback. Pausing stabilizes the UI, stops video overlay interference, and ensures reliable data capture.

**How it works:**
1. Calculates screen center coordinates (screen_width/2, screen_height/2)
2. Taps center point (universal pause gesture on video platforms)
3. Video playback stops, UI becomes static
4. Waits briefly for pause to register (0.3s)
5. Returns success status

**Critical for TikTok - UI DUMP ISSUE:** TikTok's UI Dump returns COMPLETELY EMPTY XML during active video playback. This is due to video player hardware acceleration and overlay rendering. The XML hierarchy becomes inaccessible while the video plays. Result: Page Detect fails, UI Search returns nothing, Anchor Extract finds no elements. SOLUTION: Always pause before any UI operation on TikTok.

**When to use - REQUIRED operations on TikTok:**
- Before UI Dump operations (returns empty without pause)
- Before Screenshot for stable, clear frame capture
- Before OCR text extraction (motion blur interferes)
- Before Image Caption for consistent frame analysis
- Before Page Detect (needs UI hierarchy access)
- Before UI Search (requires accessible element tree)
- When content analysis needs frozen frame reference

**Essential TikTok pattern:**
```
Pause Video → Wait(0.5s) → UI Dump → Page Detect → 
[content analysis and actions] → 
Scroll Down (automatically resumes video playback)
```

**Technical explanation - why pause matters:**
Video playback on TikTok (and similar platforms) uses hardware-accelerated rendering with a video overlay that sits on top of the normal UI hierarchy. While playing:
- **UI hierarchy dumping**: Video player overlay blocks hierarchy access, XML returns empty or minimal structure
- **OCR text recognition**: Motion blur from 30-60fps playback creates text recognition failures
- **Screenshot timing**: Capturing specific frames becomes unpredictable, may capture mid-transition frames
- **Element finding**: UI elements behind video overlay become inaccessible
- **Touch target calculation**: Dynamic UI makes coordinate calculation unreliable

**Platform differences:**
- **TikTok**: REQUIRES pause for UI operations (most critical)
- **Instagram Reels**: Similar video overlay issues, pause recommended
- **Instagram Photos**: NO pause needed (static content)
- **YouTube Shorts**: Pause recommended for consistent analysis
- **Facebook**: Mixed (videos need pause, images don't)

**Auto-resume behavior:** On most platforms, scrolling to the next content automatically resumes video playback. You don't need an "unpause" action - simply scroll to continue. The next content starts playing automatically.

**Best practices:** Always pause before UI Dump operations on TikTok (non-negotiable), add Wait(0.5s) after pause to let UI fully stabilize, scrolling auto-resumes playback (no manual unpause needed), not all platforms require pause (test your specific platform), pause for OCR and Image Caption for better accuracy, use platform detection to conditionally pause only when necessary.

## Parameters

*No parameters*

## Input Ports

| Port | Type | Description |
|------|------|-------------|
| Execute In | Execute | Receives execution flow |


## Output Ports

| Port | Type | Description |
|------|------|-------------|
| Execute Out | Execute | Continues after pause |


## Usage Examples

### Example 1: Pause for Analysis

Pause before taking screenshot.

**Workflow:**
```
Pause Video → Wait(0.5s) → Screenshot → Image Caption → AI Analyze
```



## TikTok Requirement

**Always pause before**:
- UI Dump (avoids empty dumps)
- OCR operations
- Screenshot analysis

## See Also

- [Node Editor](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Editor)
- [Node Categories Overview](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview)
