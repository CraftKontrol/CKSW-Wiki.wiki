# Close Comments
## Version 1.000
### Author: Arnaud Cassone © Artcraft Visuals

>[CKSW](https://github.com/CraftKontrol/CKSW-Wiki/wiki/) > [Social Actions](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview#3-social-actions-9-nodes) > [Close Comments](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Close-Comments-Node)

Closes the comments section and returns to main content view.

The Close Comments node dismisses the comments interface and returns you to the main content view. This is essential for workflow cleanliness after using Open Comments, ensuring you're back in the correct UI state before continuing with other actions like scrolling to the next content or performing engagement actions. Proper UI state management prevents automation errors and ensures reliable workflow execution.

**How it works:**
1. Detects current UI state (verifies comments are open)
2. Executes platform-specific close action:
   - TikTok: Swipe down or press back button
   - Instagram: Tap back button or tap outside comments
   - Facebook: Collapse comments section
   - Universal: Android back button
3. Waits for close transition animation (0.5s)
4. Verifies returned to main content view
5. Returns success status

**When to use:**
- After Open Comments to return to main content view
- Cleaning up UI state before continuing workflow
- Before scrolling to next content (different behavior in comments)
- Ensuring correct page state before next action
- Error recovery when stuck in comments view
- Completing comment analysis workflows

**Why it matters - UI state management:**
Many nodes behave differently depending on current UI state:
- **Scrolling from comments view**: May scroll within comments instead of to next content
- **Other actions**: May fail if wrong UI is active (e.g., Like button not visible in comments view)
- **Page detection**: Returns wrong page type if comments are open
- **Element finding**: Different elements available in different views

Proper state management with Close Comments ensures predictable, reliable automation.

**Common pattern - comment analysis workflow:**
```
Open Comments → Wait(1s) → 
Screenshot → OCR → Text Extract(comments={text}) → 
[analyze comment sentiment, keywords, engagement patterns] → 
Close Comments → Wait(0.5s) →
Scroll Down (now correctly scrolls to next content)
```

**Complete engagement decision workflow:**
```
Pause Video → Screenshot → AI Analyze(quality, category) →
Condition(quality=='high') →
  Open Comments → Wait(1s) → Screenshot → OCR →
  [sentiment analysis of existing comments] →
  Close Comments → Wait(0.5s) →
  Condition(positive_sentiment >= 0.7) →
    Like + Comment + Follow
→ End Condition →
Scroll Down
```

This sophisticated workflow checks content quality AND community sentiment before engaging.

**Platform-specific close methods:**
- **TikTok**: Swipe down gesture or back button, comments slide down
- **Instagram**: Tap back arrow (top-left) or tap outside comments area
- **Facebook**: Tap "Hide comments" or back button
- **Twitter/X**: Back button or tap outside
- **Universal method**: Android back button (works on most platforms)

**Error recovery use case:**
Sometimes workflows get stuck in comments view due to timing issues or UI changes. Close Comments acts as a reset:
```
[Workflow encounters unexpected state] →
Close Comments → Wait(0.5s) →
Page Detect → [verify correct page] →
[Continue normal workflow]
```

**Best practices:** ALWAYS close comments after Open Comments (never leave comments open), add Wait(0.5s) after close for transition completion, verify close succeeded before continuing (optional Page Detect), use as part of error recovery (cleanup unknown state), close before scrolling to next content (ensures correct scroll behavior), combine with Page Detect to verify returned to correct view, handle cases where comments weren't open (graceful failure).

## Parameters

*No parameters*

## Input Ports

| Port | Type | Description |
|------|------|-------------|
| Execute In | Execute | Receives execution flow |


## Output Ports

| Port | Type | Description |
|------|------|-------------|
| Execute Out | Execute | Continues after comments close |


## Usage Examples

### Example 1: Return to Feed

Close comments after reading.

**Workflow:**
```
Open Comments → [read comments] → Close Comments → Scroll Down
```



Returns to main content view.

## See Also

- [Node Editor](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Editor)
- [Node Categories Overview](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview)
