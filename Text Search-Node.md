# Text Search
## Version 1.000
### Author: Arnaud Cassone © Artcraft Visuals

>[CKSW](https://github.com/CraftKontrol/CKSW-Wiki/wiki/) > [UI Detection](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview#6-ui-detection-5-nodes) > [Text Search](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Text-Search-Node)

Searches visible text on screen using OCR and pattern matching.

The Text Search node finds specific text content anywhere on the current screen using Optical Character Recognition (OCR). Unlike UI Search which queries the UI hierarchy, Text Search actually reads what's visible on screen - usernames, captions, numbers, hashtags, button labels - and returns their positions. This is invaluable for finding text elements that don't have resource IDs, locating dynamic content, and interacting with text-based UI elements.

**How it works:**
1. Captures screenshot of current screen (or uses cached screenshot)
2. Performs OCR using configured OCR engine (Tesseract, OCR.Space, Google Vision)
3. Extracts all visible text with bounding box coordinates
4. Searches extracted text for matching patterns or exact strings
5. Returns matching text and position as [x, y] center coordinates
6. Supports regex patterns, case-insensitive matching, and partial matches

**Parameters:**
- **search_query** (string): Text to search for (exact string or regex pattern)
- **match_type** (dropdown): 'exact', 'contains', 'starts_with', 'ends_with', 'regex'
- **case_sensitive** (boolean): Case-sensitive matching (default: false)
- **region** (bounds): Limit search to specific screen region [x, y, width, height] (optional)
- **return_all** (boolean): Return all matches vs first match (default: false)
- **ocr_engine** (dropdown): 'default', 'tesseract', 'ocr_space', 'google_vision'

**Output variables:**
- **{text_found}**: Boolean - whether text was located
- **{text_position}**: Center coordinates [x, y] of found text
- **{text_bounds}**: Full bounding box [x, y, width, height]
- **{text_match}**: The actual matched text string
- **{text_matches}**: Array of all matches (if return_all=true)
- **{text_confidence}**: OCR confidence score 0-1

**When to use:**
- Finding text without resource IDs (labels, captions, counts)
- Locating dynamic usernames or content
- Reading follower counts, like counts, stats
- Finding buttons by visible text label
- Searching captions for keywords
- Extracting hashtags and mentions
- Verifying text presence before actions

**Finding and tapping text button:**
```
Text Search(
  search_query='Follow',
  match_type='exact',
  case_sensitive=false
) →

Condition(text_found==true) → 
  Log('Follow button found at {text_position}') →
  Tap({text_position}) →
  Wait(1s) →
  History Save(action_type='follow', success=true)
→ Else → 
  Log('Follow button not found - may already be following')
→ End Condition
```

**Extracting follower count:**
```
Text Search(
  search_query='[0-9.,]+[KM]? followers',  # Matches "1.2M followers", "500K followers", etc.
  match_type='regex',
  case_sensitive=false
) →

Condition(text_found==true) → 
  Log('Found follower text: {text_match}') →
  # Extract numeric value
  [Parse text_match to get number] →
  Context Set(variable_name='follower_count', value={parsed_number}) →
  Log('Follower count: {follower_count}')
→ Else → 
  Log('Follower count not visible')
→ End Condition
```

**Searching within specific region:**
```
# Only search bottom portion of screen (action buttons area)
Context Set(variable_name='bottom_region', value=[0, screen_height*0.8, screen_width, screen_height*0.2]) →

Text Search(
  search_query='Like|Comment|Share',  # Matches any of these
  match_type='regex',
  region={bottom_region},
  return_all=true
) →

Log('Found {text_matches.length} action buttons: {text_matches}')
```

**Finding hashtags in caption:**
```
Text Search(
  search_query='#[a-zA-Z0-9_]+',  # Matches #hashtag format
  match_type='regex',
  return_all=true
) →

Condition(text_found==true) → 
  Log('Found hashtags: {text_matches}') →
  Context Set(variable_name='content_hashtags', value={text_matches}) →
  
  # Check if content matches target hashtags
  Condition('#dance' IN text_matches OR '#choreography' IN text_matches) → 
    Log('✅ Content matches target niche') →
    [Proceed with engagement]
  → End Condition
→ End Condition
```

**Multilingual text search:**
```
# Search for Follow button in multiple languages
Text Search(
  search_query='Follow|Suivre|Folgen|フォロー|关注',
  match_type='regex',
  case_sensitive=false
) →

Condition(text_found==true) → 
  Log('Follow button found ({text_match})') →
  Tap({text_position})
→ End Condition
```

**Verifying text presence:**
```
# Check if "Comments are turned off" message exists
Text Search(
  search_query='Comments are turned off',
  match_type='contains',
  case_sensitive=false
) →

Condition(text_found==true) → 
  Log('⚠️ Comments disabled on this content - skipping comment action') →
  Context Set(variable_name='can_comment', value=false)
→ Else → 
  Context Set(variable_name='can_comment', value=true)
→ End Condition
```

**Finding username:**
```
Text Search(
  search_query='@[a-zA-Z0-9._]+',  # Matches @username format
  match_type='regex',
  return_all=false
) →

Condition(text_found==true) → 
  Context Set(variable_name='creator_username', value={text_match}) →
  Log('Creator username: {creator_username}')
→ End Condition
```

**Multiple search with fallback:**
```
# Try exact match first
Text Search(
  search_query='Follow',
  match_type='exact'
) →

Condition(text_found==false) → 
  Log('Exact match failed - trying contains') →
  Text Search(
    search_query='Follow',
    match_type='contains'
  ) →
  
  Condition(text_found==false) → 
    Log('Contains match failed - trying case insensitive') →
    Text Search(
      search_query='follow',
      match_type='contains',
      case_sensitive=false
    )
  → End Condition
→ End Condition
```

**Reading numeric stats:**
```
# Extract likes, comments, shares counts
Text Search(
  search_query='[0-9.,]+[KM]?',
  match_type='regex',
  region=[right_side_bounds],  # Stats typically on right side
  return_all=true
) →

Log('Found stats: {text_matches}') →
# text_matches might be: ['1.2M', '350', '12K']
# Parse and categorize: likes, comments, shares
```

**Finding "More" or "See more" links:**
```
Text Search(
  search_query='more|see more|show more',
  match_type='regex',
  case_sensitive=false
) →

Condition(text_found==true) → 
  Log('Expandable text detected at {text_position}') →
  Tap({text_position}) →
  Wait(0.5s) →
  Log('Text expanded')
→ End Condition
```

**Confidence-based validation:**
```
Text Search(
  search_query='Subscribe',
  match_type='exact'
) →

Condition(text_found==true AND text_confidence >= 0.9) → 
  Log('High confidence match: {text_match}') →
  Tap({text_position})
  
→ Else If(text_found==true AND text_confidence >= 0.7) → 
  Log('Medium confidence - possible match') →
  Log('Matched text: {text_match}') →
  # Proceed with caution
  
→ Else → 
  Log('Low confidence or not found - skipping')
→ End Condition
```

**Caption keyword detection:**
```
# Check if caption contains specific keywords
Open Description → Wait(0.5s) → 

Text Search(
  search_query='tutorial|how to|learn|guide|tips',
  match_type='regex',
  case_sensitive=false
) →

Condition(text_found==true) → 
  Log('Educational content detected: {text_match}') →
  Context Set(variable_name='content_type', value='educational')
→ Else → 
  Context Set(variable_name='content_type', value='other')
→ End Condition
```

**All matches extraction:**
```
# Find all visible usernames/mentions
Text Search(
  search_query='@[a-zA-Z0-9._]+',
  match_type='regex',
  return_all=true
) →

Log('Found {text_matches.length} mentions') →

[Loop through text_matches] →
  Log('Mention {loop_index}: {text_match}') →
  Context Set(variable_name='mentions', value={text_match}, operation='append')
→ End Loop →

Log('All mentions: {mentions}')
```

**OCR engine selection:**
```
# Use Google Vision for best accuracy on complex text
Text Search(
  search_query='complex multilingual text',
  ocr_engine='google_vision',
  match_type='contains'
) →

# Use Tesseract for fast local processing
Text Search(
  search_query='simple english text',
  ocr_engine='tesseract',
  match_type='exact'
)
```

**Debugging text search:**
```
Text Search(
  search_query='Follow',
  match_type='exact'
) →

Log(
  message='Text Search Debug:
    Query: Follow
    Found: {text_found}
    Match: {text_match}
    Position: {text_position}
    Confidence: {text_confidence}
    OCR Engine: {ocr_engine_used}',
  level='debug'
) →

# Save screenshot with text overlays
Condition(text_found==false) → 
  Screenshot → 
  [Overlay all detected text for debugging] →
  Log('OCR results saved for analysis')
→ End Condition
```

**Best practices:** Use region parameter to narrow search area (faster, more accurate), choose appropriate match_type (exact for buttons, contains for descriptions, regex for patterns), set case_sensitive=false for flexibility, validate text_confidence for critical operations, use return_all=true when finding multiple instances, combine with Screenshot node for stable OCR (pause video first on TikTok), select OCR engine based on needs (Tesseract=fast, Google Vision=accurate), implement fallback strategies (try multiple search queries), add Wait after tapping found text (allow UI response), cache OCR results for multiple searches on same screen.

## Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `search_text` | String | `` | Text to find |
| `case_sensitive` | Boolean | `false` | Exact case matching |


## Input Ports

| Port | Type | Description |
|------|------|-------------|
| Execute In | Execute | Receives execution flow |


## Output Ports

| Port | Type | Description |
|------|------|-------------|
| Execute Out | Execute | Continues after search |
| found | Data | True if text found |
| element_count | Data | Number of matching elements |


## Usage Examples

### Example 1: Find Text Button

Search for 'Follow' text.

**Workflow:**
```
Text Search('Follow') → Condition(found==true): OCR Tap('Follow')
```



Searches UI dump (fast), not OCR (slow). Only finds text in UI hierarchy.

## See Also

- [Node Editor](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Editor)
- [Node Categories Overview](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview)
