# OCR Tap
## Version 1.000
### Author: Arnaud Cassone © Artcraft Visuals

>[CKSW](https://github.com/CraftKontrol/CKSW-Wiki/wiki/) > [Phone Actions](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview#2-phone-actions-12-nodes) > [OCR Tap](https://github.com/CraftKontrol/CKSW-Wiki/wiki/OCR-Tap-Node)

Finds text on screen using OCR and taps it.

The OCR Tap node combines Optical Character Recognition with tap functionality to interact with UI elements based on their visible text rather than resource IDs or coordinates. It captures the current screen, uses OCR to locate specific text, calculates the text's center coordinates, and taps that location. This is incredibly useful for tapping buttons or elements that don't have reliable resource IDs but display consistent text labels like "Follow", "Subscribe", or "Buy Now".

**How it works:**
1. OCR Tap receives execution flow and target text parameter
2. Captures screenshot of current screen
3. Runs OCR on screenshot using configured OCR provider
4. Searches OCR results for matching text (case-sensitive optional)
5. If text found: Calculates center point of text bounding box
6. Applies random offset for human-like behavior
7. Executes tap at calculated position
8. Returns found status (true/false) and execution continues

**When to use:**
- Tapping buttons with visible text labels but no resource IDs
- Finding and clicking dynamic text elements
- Multilingual workflows (search for translated text)
- Fallback strategy when Anchor Tap fails
- Text-based navigation in unknown UIs
- Temporary or rarely-used buttons without IDs

**OCR providers:** Configure in Settings → OCR Engine: Tesseract (local, free, fast), OCR.Space (online API, good accuracy), Google Vision (best quality, requires API key, slowest)

**Performance considerations:** OCR Tap is slower than Anchor Tap (~2-3 seconds vs ~0.5 seconds). Use Anchor Tap when possible. OCR accuracy depends on text size, contrast, and font clarity.

**Best practices:** Use Anchor Tap when possible (faster, more reliable), add Wait(1-2s) after OCR Tap for UI response, verify text is clearly visible and not truncated, use exact text matching for better accuracy, test with your OCR provider first, consider case-sensitivity settings.

## Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `text_to_find` | String | `` | Text to search for |
| `case_sensitive` | Boolean | `false` | Exact case matching |


## Input Ports

| Port | Type | Description |
|------|------|-------------|
| Execute In | Execute | Receives execution flow |


## Output Ports

| Port | Type | Description |
|------|------|-------------|
| Execute Out | Execute | Continues after tap |
| found | Data | True if text found |


## Usage Examples

### Example 1: Tap Button by Text

Find and tap 'Follow' button.

**Workflow:**
```
OCR Tap('Follow') → Wait(1s)
```



## OCR Providers

Configure in Settings → OCR:
- Tesseract (local, free)
- OCR.Space (online, free tier)
- Google Vision (best quality, requires API key)

## See Also

- [Node Editor](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Editor)
- [Node Categories Overview](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview)
