# OCR
## Version 1.000
### Author: Arnaud Cassone © Artcraft Visuals

>[CKSW](https://github.com/CraftKontrol/CKSW-Wiki/wiki/) > [OCR/Vision](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview#7-ocrvision-3-nodes) > [OCR](https://github.com/CraftKontrol/CKSW-Wiki/wiki/OCR-Node)

Performs Optical Character Recognition to extract all visible text from screen.

The OCR node reads all text visible on the current screen using optical character recognition technology, converting images of text into machine-readable strings. Unlike Text Search (which finds specific text) or Social Extract (which extracts structured social data), OCR returns ALL text on screen with positions, making it ideal for comprehensive text capture, caption reading, comment collection, and situations where you need to read everything visible.

**How it works:**
1. Captures screenshot of current screen (or uses cached)
2. Sends image to configured OCR engine (Tesseract, OCR.Space, Google Vision)
3. Engine analyzes image and detects all text regions
4. Extracts text with bounding box coordinates and confidence scores
5. Returns structured results: text array, positions, confidence scores
6. Supports multiple languages and special characters

**Parameters:**
- **ocr_engine** (dropdown): 'default', 'tesseract', 'ocr_space', 'google_vision'
- **language** (dropdown): 'auto', 'english', 'spanish', 'french', 'chinese', 'japanese', 'korean', etc.
- **region** (bounds): Limit OCR to specific screen area [x, y, width, height]
- **min_confidence** (number 0-1): Filter results below confidence threshold (default: 0.5)
- **return_format** (dropdown): 'structured' (with positions), 'text_only', 'json'

**Output variables:**
- **{ocr_text}**: All extracted text as single string (text_only format)
- **{ocr_results}**: Structured array with text, positions, confidence (structured format)
- **{ocr_blocks}**: Text organized by visual blocks/paragraphs
- **{ocr_lines}**: Text organized by lines
- **{ocr_confidence}**: Average confidence score 0-1

**When to use:**
- Reading full captions and descriptions
- Extracting all comments from comments section
- Capturing usernames and mentions
- Reading all hashtags on screen
- Collecting complete text data for AI analysis
- Debugging (seeing what text is visible)
- Form data extraction
- Screenshot text archiving

**Reading complete caption:**
```
Open Description → Wait(0.5s) → 
Screenshot → 
OCR(
  ocr_engine='google_vision',
  language='auto',
  return_format='text_only'
) →

Log('Caption text: {ocr_text}') →
Context Set(variable_name='full_caption', value={ocr_text}) →

# Send to AI for analysis
AI Analyze(context={full_caption})
```

**Extracting all hashtags from screen:**
```
OCR(
  ocr_engine='tesseract',
  return_format='text_only'
) →

Tags Finder(source_text={ocr_text}) →
Log('Found hashtags: {tags}') →
Context Set(variable_name='hashtag_list', value={tags}, operation='append')
```

**Reading multiple comments:**
```
Open Comments → Wait(1s) → 
OCR(
  ocr_engine='ocr_space',
  language='english',
  return_format='structured'
) →

Log('Extracted {ocr_results.length} text blocks') →

# Filter for comment-like text (longer than 5 characters)
[Loop through ocr_results] →
  Condition({text}.length >= 5) → 
    Log('Comment: {text}') →
    Context Set(variable_name='comments_list', value={text}, operation='append')
  → End Condition
→ End Loop →

# Analyze sentiment
[Analyze comments_list for positive/negative sentiment]
```

**Structured OCR with positions:**
```
OCR(
  ocr_engine='google_vision',
  return_format='structured',
  min_confidence=0.8
) →

Log('High-confidence text detected: {ocr_results.length} blocks') →

[Loop through ocr_results] →
  Log('Text: {text}
    Position: {bounds}
    Confidence: {confidence}')
→ End Loop
```

**Region-specific OCR:**
```
# Only read top portion of screen (profile info area)
Context Set(
  variable_name='profile_region',
  value=[0, 0, screen_width, screen_height * 0.3]
) →

OCR(
  region={profile_region},
  return_format='text_only'
) →

Log('Profile area text: {ocr_text}')
```

**Multi-language content:**
```
OCR(
  ocr_engine='google_vision',
  language='auto',  # Auto-detects language
  return_format='text_only'
) →

# Google Vision can detect: English, Spanish, French, German, Chinese, Japanese, Korean, Arabic, Hindi, etc.
Log('Detected text (multi-language): {ocr_text}')
```

**OCR engine comparison:**

**Tesseract (Local):**
- Speed: Fast (0.5-1s)
- Accuracy: Good for clear, large text
- Cost: Free (runs locally)
- Languages: 100+ languages supported
- Best for: High volume, privacy-sensitive, clear text
- Limitations: Struggles with small text, fancy fonts, low contrast

**OCR.Space (Cloud API):**
- Speed: Medium (1-2s)
- Accuracy: Good for general use
- Cost: Free tier available, paid for high volume
- Languages: 50+ languages
- Best for: General purpose, balanced performance
- Limitations: API rate limits, requires internet

**Google Vision (Cloud API):**
- Speed: Slower (2-3s)
- Accuracy: Excellent for all text types
- Cost: Paid (per 1000 images)
- Languages: 100+ languages, best multi-language support
- Best for: Complex text, handwriting, multilingual, maximum accuracy
- Limitations: More expensive, requires Google Cloud API key

**Caption and comment analysis workflow:**
```
Open Description → Wait(0.5s) → 
OCR(ocr_engine='google_vision', return_format='text_only') →
Context Set(variable_name='caption', value={ocr_text}) →

Close Description → Open Comments → Wait(1s) → 
Scroll Down (in comments) → Wait(0.5s) →
OCR(return_format='text_only') →
Context Set(variable_name='comments', value={ocr_text}) →

Close Comments →

AI Analyze(
  context={
    caption: {caption},
    sample_comments: {comments}
  },
  custom_prompt='Analyze content sentiment based on caption and user comments'
)
```

**Confidence filtering:**
```
OCR(
  return_format='structured',
  min_confidence=0.9
) →

# Only get highly confident text
Log('High confidence text blocks: {ocr_results.length}') →

[Loop through ocr_results] →
  Condition(confidence >= 0.95) → 
    Log('Very high confidence: {text}')
  → Else If(confidence >= 0.9) → 
    Log('High confidence: {text}')
  → End Condition
→ End Loop
```

**Comparing OCR engines:**
```
Screenshot → 

# Fast Tesseract for quick check
OCR(ocr_engine='tesseract', return_format='text_only') →
Context Set(variable_name='tesseract_result', value={ocr_text}) →

# Accurate Google Vision for verification
OCR(ocr_engine='google_vision', return_format='text_only') →
Context Set(variable_name='google_result', value={ocr_text}) →

# Compare results
Condition(tesseract_result == google_result) → 
  Log('✅ Both engines agree - high confidence') →
  Context Set(variable_name='final_text', value={tesseract_result})
→ Else → 
  Log('⚠️ Engines disagree - using Google result') →
  Log('Tesseract: {tesseract_result}') →
  Log('Google: {google_result}') →
  Context Set(variable_name='final_text', value={google_result})
→ End Condition
```

**Line-by-line text extraction:**
```
OCR(return_format='structured') →

# Group by lines for better organization
[Sort ocr_results by Y coordinate] →
Context Set(variable_name='text_lines', value=[]) →

[Group results by similar Y coordinates = same line] →
[Join text from same line] →
Context Set(variable_name='text_lines', value={line_text}, operation='append') →

Log('Extracted {text_lines.length} lines of text') →
[Loop through text_lines] →
  Log('Line {loop_index}: {line_text}')
→ End Loop
```

**Saving OCR results:**
```
OCR(return_format='text_only') →

# Save to file for archiving
Log(
  message='{current_timestamp},{content_url},{ocr_text}',
  save_to_file=true,
  file_path='D:/data/captions.csv'
)
```

**Handling OCR failures:**
```
Screenshot → 
OCR(ocr_engine='tesseract') →

Condition({ocr_results}.length == 0) → 
  Log('⚠️ OCR returned no text - retrying with Google Vision') →
  OCR(ocr_engine='google_vision') →
  
  Condition({ocr_results}.length == 0) → 
    Log('❌ Still no text - screen may be blank or have no readable text') →
    [Handle gracefully - may be video-only content]
  → End Condition
→ End Condition
```

**Performance optimization:**
```
# Use Tesseract for most content
OCR(ocr_engine='tesseract', return_format='text_only') →

# Only use Google Vision if Tesseract confidence is low
Condition(ocr_confidence < 0.7) → 
  Log('Low Tesseract confidence - upgrading to Google Vision') →
  OCR(ocr_engine='google_vision', return_format='text_only')
→ End Condition
```

**Best practices:** Choose engine based on needs (Tesseract=speed/cost, Google=accuracy), use region parameter to focus on relevant areas (faster, less noise), set min_confidence to filter uncertain results (0.7-0.8 good threshold), pause TikTok videos before OCR (motion blur interferes), add Wait after navigation for text to render, use language parameter when you know content language (improves accuracy), combine with Text Extract for specific field parsing, cache screenshots when running multiple OCR passes, validate results are reasonable (empty text = failed OCR), use structured format when positions matter, text_only for simple extraction.

## Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `provider` | Dropdown | `tesseract` | OCR provider |
| `language` | String | `eng` | Text language |


## Input Ports

| Port | Type | Description |
|------|------|-------------|
| Execute In | Execute | Receives execution flow |
| image_path | Data | Path to screenshot |


## Output Ports

| Port | Type | Description |
|------|------|-------------|
| Execute Out | Execute | Continues after OCR |
| text | Data | Extracted text |
| words | Data | List of individual words |


## Usage Examples

### Example 1: Extract Caption Text

Read video description.

**Workflow:**
```
Screenshot → OCR → Tags Finder → Log('Hashtags: {tags}')
```



## OCR Providers

- **Tesseract**: Local, free, good quality
- **OCR.Space**: Online, free tier
- **Google Vision**: Best quality, requires API key

Configure: Settings → OCR

## See Also

- [Node Editor](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Editor)
- [Node Categories Overview](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview)
