# UI Search
## Version 1.000
### Author: Arnaud Cassone © Artcraft Visuals

>[CKSW](https://github.com/CraftKontrol/CKSW-Wiki/wiki/) > [UI Detection](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview#6-ui-detection-5-nodes) > [UI Search](https://github.com/CraftKontrol/CKSW-Wiki/wiki/UI-Search-Node)

Searches the UI hierarchy for elements matching specified criteria.

The UI Search node performs powerful queries against the current screen's UI hierarchy, finding elements that match specific resource IDs, text content, content descriptions, class names, or combinations of criteria. This is more flexible than learned elements (which find specific pre-learned locations) - UI Search dynamically finds elements anywhere on screen based on search criteria, adapting to UI changes and variations.

**How it works:**
1. Performs UI Dump to get current screen hierarchy (if not already cached)
2. Parses XML hierarchy into searchable structure
3. Executes search query across all elements
4. Filters by criteria: resource ID, text, description, class, bounds, attributes
5. Returns matching elements with positions, properties, and metadata
6. Supports complex queries with AND/OR logic and wildcards
7. Returns element list or first match based on parameters

**Parameters:**
- **search_type** (dropdown): 'resource_id', 'text', 'content_desc', 'class', 'combined', 'xpath'
- **query** (string): Search query (exact match or regex pattern)
- **case_sensitive** (boolean): Case-sensitive text matching (default: false)
- **return_all** (boolean): Return all matches vs first match only (default: false)
- **visible_only** (boolean): Only return visible elements (default: true)
- **clickable_only** (boolean): Only return clickable elements (default: false)

**Output variables:**
- **{element}**: First matching element (if return_all=false)
- **{elements}**: Array of all matching elements (if return_all=true)
- **{element_count}**: Number of matches found
- **{element_bounds}**: Coordinates [x, y, width, height]
- **{element_text}**: Text content of element
- **{element_center}**: Center point [x, y] for tapping

**When to use:**
- Finding elements without learned configurations
- Adaptive element location across UI variations
- Searching for dynamic content (user names, counts, etc.)
- Fallback when Anchor Tap fails
- Debugging UI structure and element properties
- Validating element existence before actions
- Finding multiple similar elements (all like buttons)

**Finding element by resource ID:**
```
UI Search(
  search_type='resource_id',
  query='com.instagram.android:id/like_button',
  return_all=false
) →

Condition(element_count > 0) → 
  Log('Like button found at: {element_center}') →
  Tap({element_center})
→ Else → 
  Log('❌ Like button not found')
→ End Condition
```

**Finding element by text content:**
```
UI Search(
  search_type='text',
  query='Follow',
  case_sensitive=false,
  visible_only=true,
  clickable_only=true
) →

Condition(element_count > 0) → 
  Log('Follow button found: {element_text}') →
  Tap({element_center}) →
  Wait(1s)
→ Else → 
  Log('Follow button not visible or creator already followed')
→ End Condition
```

**Finding elements by content description:**
```
UI Search(
  search_type='content_desc',
  query='Comment',
  return_all=false
) →

Condition(element_count > 0) → 
  Log('Comment button: {element_bounds}') →
  Tap({element_center})
→ End Condition
```

**Finding all instances of element type:**
```
UI Search(
  search_type='class',
  query='android.widget.ImageView',
  return_all=true
) →

Log('Found {element_count} image views on screen') →

[Loop through elements array] →
  Log('Image {loop_index}: Position={element_bounds}, Visible={element_visible}')
→ End Loop
```

**Combined search with multiple criteria:**
```
UI Search(
  search_type='combined',
  query='text="Follow" AND clickable=true AND visible=true',
  return_all=false
) →

# Finds elements that match ALL criteria
Condition(element_count > 0) → 
  Log('Clickable visible Follow button found')
→ End Condition
```

**Regex pattern matching:**
```
# Find elements with text matching pattern
UI Search(
  search_type='text',
  query='[0-9]+K followers',  # Matches "10K followers", "250K followers", etc.
  return_all=true
) →

Log('Found {element_count} follower count elements') →
Condition(element_count > 0) → 
  Log('Follower text: {element_text}') →
  [Extract number from text]
→ End Condition
```

**XPath queries for complex hierarchies:**
```
UI Search(
  search_type='xpath',
  query='//android.widget.Button[@text="Follow" and @clickable="true"]',
  return_all=false
) →

# XPath allows very specific element targeting
Condition(element_count > 0) → 
  Tap({element_center})
→ End Condition
```

**Fallback search strategy:**
```
# Try multiple search strategies until one works
UI Search(search_type='resource_id', query='like_button_id') →

Condition(element_count == 0) → 
  Log('Resource ID search failed - trying content description') →
  UI Search(search_type='content_desc', query='Like') →
  
  Condition(element_count == 0) → 
    Log('Content desc failed - trying text search') →
    UI Search(search_type='text', query='Like') →
    
    Condition(element_count == 0) → 
      Log('❌ All search strategies failed - like button not found')
    → End Condition
  → End Condition
→ End Condition
```

**Validating element exists before action:**
```
# Before attempting comment action
UI Search(
  search_type='resource_id',
  query='comment_input_field',
  visible_only=true
) →

Condition(element_count > 0) → 
  Log('Comment field visible - proceeding') →
  Text Input('Great content!') →
  Post Comment
→ Else → 
  Log('⚠️ Comment field not found - comments may be disabled') →
  Skip
→ End Condition
```

**Finding dynamic content:**
```
# Find username element to extract creator name
UI Search(
  search_type='resource_id',
  query='username_text',
  return_all=false
) →

Condition(element_count > 0) → 
  Context Set(variable_name='creator_username', value={element_text}) →
  Log('Creator: {creator_username}')
→ End Condition
```

**Finding multiple similar elements:**
```
# Find all like buttons in a comment thread
UI Search(
  search_type='content_desc',
  query='Like comment',
  return_all=true,
  clickable_only=true
) →

Log('Found {element_count} comment like buttons') →

# Like top 3 comments
[Loop through elements, limit 3] →
  Log('Liking comment {loop_index}') →
  Tap({element_center}) →
  Wait(0.5s)
→ End Loop
```

**Bounds-based positioning:**
```
UI Search(
  search_type='text',
  query='Share',
  return_all=false
) →

Condition(element_count > 0) → 
  # Extract exact coordinates
  Context Set(variable_name='share_x', value={element_center[0]}) →
  Context Set(variable_name='share_y', value={element_center[1]}) →
  
  Log('Share button coordinates: ({share_x}, {share_y})') →
  
  # Use coordinates for precise tap
  Tap(x={share_x}, y={share_y})
→ End Condition
```

**Searching within specific screen regions:**
```
# Only search bottom portion of screen (navigation bar area)
UI Search(
  search_type='class',
  query='android.widget.ImageButton',
  return_all=true
) →

# Filter elements by Y coordinate (bottom 200 pixels)
[Loop through elements] →
  Condition(element_bounds[1] > screen_height - 200) → 
    Log('Navigation button found: {element_content_desc}')
  → End Condition
→ End Loop
```

**Debugging UI structure:**
```
# Find and log all clickable elements
UI Search(
  search_type='class',
  query='*',  # All elements
  return_all=true,
  clickable_only=true
) →

Log('Clickable elements on screen: {element_count}') →

[Loop through elements] →
  Log('Element {loop_index}:
    Class: {element_class}
    Text: {element_text}
    Resource ID: {element_resource_id}
    Content Desc: {element_content_desc}
    Bounds: {element_bounds}',
    level='debug'
  )
→ End Loop
```

**Search performance optimization:**
```
# Cache UI hierarchy for multiple searches
UI Dump → 
Context Set(variable_name='ui_cache', value={ui_hierarchy}) →

# Perform multiple searches without re-dumping
UI Search(search_type='resource_id', query='like_id', use_cache=true) →
UI Search(search_type='resource_id', query='comment_id', use_cache=true) →
UI Search(search_type='resource_id', query='share_id', use_cache=true) →

# Much faster than 3 separate UI Dumps
```

**Platform-specific element searching:**
```
Page Detect → 

Condition(platform=='tiktok') → 
  UI Search(
    search_type='resource_id',
    query='com.zhiliaoapp.musically:id/like_icon'
  )
→ Else If(platform=='instagram') → 
  UI Search(
    search_type='resource_id',
    query='com.instagram.android:id/row_feed_photo_like'
  )
→ End Condition
```

**Best practices:** Use specific search criteria (resource_id better than text), combine with visible_only=true to avoid hidden elements, use clickable_only=true when searching for interactive elements, implement fallback strategies (try multiple search types), validate element_count > 0 before using results, cache UI hierarchy for multiple searches, use return_all=true when you need all instances, extract coordinates with element_center for tapping, combine with Log nodes to debug search results, use regex for flexible text matching, consider XPath for complex hierarchies.

## Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `resource_id` | String | `` | Element resource-id |
| `class_name` | String | `` | Element class |
| `text` | String | `` | Element text content |


## Input Ports

| Port | Type | Description |
|------|------|-------------|
| Execute In | Execute | Receives execution flow |


## Output Ports

| Port | Type | Description |
|------|------|-------------|
| Execute Out | Execute | Continues after search |
| found | Data | True if element found |
| bounds | Data | Element coordinates [x1,y1][x2,y2] |


## Usage Examples

### Example 1: Find Button

Search for follow button.

**Workflow:**
```
UI Search(resource_id='follow_button') → Condition(found==true): Tap
```



## Search Strategies

Searches in order:
1. Exact resource_id
2. Partial resource_id match
3. Class + text combination

## See Also

- [Node Editor](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Editor)
- [Node Categories Overview](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview)
