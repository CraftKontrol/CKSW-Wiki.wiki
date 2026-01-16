# Anchor Extract
## Version 1.000
### Author: Arnaud Cassone © Artcraft Visuals

>[CKSW](https://github.com/CraftKontrol/CKSW-Wiki/wiki/) > [UI Detection](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview#6-ui-detection-5-nodes) > [Anchor Extract](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Anchor-Extract-Node)

Extracts learned element positions from UI for reliable element location.

The Anchor Extract node retrieves the current position and properties of elements you've previously learned using Learn Mode. While UI Search finds elements dynamically by criteria, Anchor Extract uses your pre-configured element signatures (learned button locations, icon patterns) to reliably locate specific interface elements even when resource IDs change or aren't available. This is the foundation of CKSW's reliable cross-platform automation.

**How it works:**
1. Loads learned element configuration from Learn Mode database
2. Performs UI Dump to get current screen hierarchy
3. Matches current UI against learned element signatures using multiple strategies:
   - Resource ID matching (most reliable)
   - Content description matching
   - Visual position matching (relative to screen bounds)
   - Class + bounds pattern matching
   - Icon/image recognition (if configured)
4. Returns element position as center coordinates [x, y]
5. Includes confidence score for match quality
6. Falls back to learned absolute position if dynamic match fails

**Parameters:**
- **element_name** (dropdown): Learned element to extract ('like_button', 'comment_button', 'follow_button', 'share_button', custom elements)
- **fallback_strategy** (dropdown): 'learned_position', 'search_nearby', 'fail', 'visual_match'
- **confidence_threshold** (number 0-1): Minimum match confidence (default: 0.8)
- **update_learned** (boolean): Update learned position if found at different location (default: false)

**Output variables:**
- **{anchor_position}**: Element center coordinates [x, y]
- **{anchor_found}**: Boolean - whether element was located
- **{anchor_confidence}**: Match confidence score 0-1
- **{anchor_bounds}**: Full element bounds [x, y, width, height]
- **{anchor_method}**: Which matching strategy succeeded

**When to use:**
- Locating core engagement buttons (like, follow, comment, share)
- Finding platform-specific UI elements
- Reliable element location with fallback strategies
- After Learn Mode configuration
- Building portable workflows across devices
- Reducing workflow maintenance (adapt to UI changes)

**Basic anchor extraction and tap:**
```
Anchor Extract(
  element_name='like_button',
  fallback_strategy='learned_position',
  confidence_threshold=0.8
) →

Condition(anchor_found==true) → 
  Log('Like button found at {anchor_position} (confidence: {anchor_confidence})') →
  Tap({anchor_position}) →
  Wait(0.5s) →
  History Save(action_type='like', success=true)
→ Else → 
  Log('❌ Like button not found') →
  History Save(action_type='like', success=false)
→ End Condition
```

**Multiple element extraction:**
```
# Extract all engagement buttons
Anchor Extract(element_name='like_button') →
Context Set(variable_name='like_pos', value={anchor_position}) →

Anchor Extract(element_name='comment_button') →
Context Set(variable_name='comment_pos', value={anchor_position}) →

Anchor Extract(element_name='share_button') →
Context Set(variable_name='share_pos', value={anchor_position}) →

Anchor Extract(element_name='follow_button') →
Context Set(variable_name='follow_pos', value={anchor_position}) →

Log('All engagement buttons located') →
Log('Like: {like_pos}, Comment: {comment_pos}, Share: {share_pos}, Follow: {follow_pos}')
```

**Fallback strategy - learned position:**
```
Anchor Extract(
  element_name='like_button',
  fallback_strategy='learned_position',
  confidence_threshold=0.9
) →

Condition(anchor_confidence >= 0.9) → 
  Log('✅ High confidence match via {anchor_method}') →
  Tap({anchor_position})
  
→ Else If(anchor_found==true AND anchor_confidence >= 0.7) → 
  Log('⚠️ Medium confidence match - using learned position') →
  Tap({anchor_position})
  
→ Else → 
  Log('Low confidence - using stored learned position as fallback') →
  # Uses the exact position from Learn Mode
  Tap({anchor_position})
→ End Condition
```

**Fallback strategy - search nearby:**
```
Anchor Extract(
  element_name='follow_button',
  fallback_strategy='search_nearby',
  confidence_threshold=0.8
) →

Condition(anchor_found==false) → 
  Log('Anchor not found - searching nearby region') →
  # Searches within ±50 pixels of learned position
  UI Search(
    search_type='text',
    query='Follow',
    region={learned_position_bounds}
  ) →
  
  Condition(element_count > 0) → 
    Log('✅ Found via nearby search') →
    Tap({element_center})
  → Else → 
    Log('❌ All strategies failed')
  → End Condition
→ End Condition
```

**Confidence-based decision making:**
```
Anchor Extract(
  element_name='like_button',
  confidence_threshold=0.7
) →

Log('Match confidence: {anchor_confidence}') →
Log('Match method: {anchor_method}') →

Condition(anchor_confidence >= 0.95) → 
  Log('✅ Excellent match - very reliable') →
  Tap({anchor_position})
  
→ Else If(anchor_confidence >= 0.8) → 
  Log('✅ Good match - reliable') →
  Tap({anchor_position})
  
→ Else If(anchor_confidence >= 0.7) → 
  Log('⚠️ Acceptable match - may need re-learning') →
  Tap({anchor_position}) →
  Context Set(variable_name='relearn_needed', value=true)
  
→ Else → 
  Log('❌ Poor match - re-learning required') →
  [Trigger Learn Mode or skip action]
→ End Condition
```

**Updating learned positions (adaptive learning):**
```
Anchor Extract(
  element_name='comment_button',
  update_learned=true,
  confidence_threshold=0.7
) →

Condition(anchor_found==true AND anchor_method=='resource_id') → 
  Log('Element found via resource ID at new position') →
  Log('Updating learned position database') →
  # Automatically updates stored position for future use
  Tap({anchor_position})
→ End Condition
```

**Platform-specific anchor usage:**
```
Page Detect → 

Condition(platform=='tiktok') → 
  Anchor Extract(element_name='tiktok_like_button')
  
→ Else If(platform=='instagram') → 
  Anchor Extract(element_name='instagram_like_button')
  
→ Else If(platform=='facebook') → 
  Anchor Extract(element_name='facebook_like_button')
→ End Condition →

# Universal tap regardless of platform
Condition(anchor_found==true) → 
  Tap({anchor_position})
→ End Condition
```

**Validating multiple learned elements:**
```
# Check if all required elements are present
Anchor Extract(element_name='like_button') →
Context Set(variable_name='like_found', value={anchor_found}) →

Anchor Extract(element_name='comment_button') →
Context Set(variable_name='comment_found', value={anchor_found}) →

Anchor Extract(element_name='follow_button') →
Context Set(variable_name='follow_found', value={anchor_found}) →

Context Get(variable_names=['like_found', 'comment_found', 'follow_found']) →

Condition(like_found==true AND comment_found==true AND follow_found==true) → 
  Log('✅ All engagement elements present - workflow ready')
→ Else → 
  Log('⚠️ Some elements missing - partial functionality') →
  Condition(like_found==false) → Log('Missing: Like button') → End Condition →
  Condition(comment_found==false) → Log('Missing: Comment button') → End Condition →
  Condition(follow_found==false) → Log('Missing: Follow button') → End Condition
→ End Condition
```

**Visual match fallback (advanced):**
```
Anchor Extract(
  element_name='like_icon',
  fallback_strategy='visual_match',
  confidence_threshold=0.85
) →

# Visual match uses image recognition
Condition(anchor_method=='visual_match') → 
  Log('Located via visual icon recognition') →
  Log('This is slower but works when UI structure changes')
→ End Condition
```

**Debugging anchor extraction:**
```
Anchor Extract(element_name='like_button') →

Log(
  message='Anchor Extraction Debug:
    Element: like_button
    Found: {anchor_found}
    Position: {anchor_position}
    Confidence: {anchor_confidence}
    Method: {anchor_method}
    Bounds: {anchor_bounds}',
  level='debug'
) →

# Screenshot with position overlay for debugging
Condition(anchor_found==true) → 
  Screenshot → 
  [Annotate screenshot with anchor_position circle] →
  Log('Annotated screenshot saved for verification')
→ End Condition
```

**Handling UI variations across devices:**
```
# Learn Mode should be run on each device type
Anchor Extract(
  element_name='like_button',
  fallback_strategy='learned_position'
) →

Condition(anchor_confidence < 0.7) → 
  Log('⚠️ Low confidence - device UI may differ from learned device') →
  Log('Recommendation: Run Learn Mode on this device') →
  
  # Still attempt action with learned position
  Log('Attempting with stored position') →
  Tap({anchor_position})
→ End Condition
```

**Batch anchor extraction for caching:**
```
# Extract all anchors at once for performance
Context Set(variable_name='anchors', value={}) →

[List of anchor names: 'like_button', 'comment_button', 'share_button', 'follow_button'] →
[Loop through anchor names] →
  Anchor Extract(element_name={anchor_name}) →
  Condition(anchor_found==true) → 
    Context Set(variable_name='anchors.{anchor_name}', value={anchor_position})
  → End Condition
→ End Loop →

Log('Cached anchor positions: {anchors}') →

# Use cached positions throughout workflow without re-extracting
```

**Best practices:** Run Learn Mode before using Anchor Extract (essential setup), set appropriate confidence_threshold (0.8+ for critical actions), implement fallback strategies (don't fail on first miss), use update_learned=true cautiously (only when confident), combine with Log nodes to track confidence scores, re-run Learn Mode after platform updates, use platform-specific learned elements for multi-platform workflows, validate anchor_found before tapping, monitor confidence trends (declining = re-learn needed), prefer resource_id matches (most reliable), visual_match is slowest (use as last resort).

## Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `element_name` | String | `` | Learned element identifier |


## Input Ports

| Port | Type | Description |
|------|------|-------------|
| Execute In | Execute | Receives execution flow |


## Output Ports

| Port | Type | Description |
|------|------|-------------|
| Execute Out | Execute | Continues after extraction |
| x | Data | Center X coordinate |
| y | Data | Center Y coordinate |
| bounds | Data | Full bounds [x1,y1][x2,y2] |


## Usage Examples

### Example 1: Get Position for Custom Tap

Extract coords then offset tap.

**Workflow:**
```
Anchor Extract('like_icon') → Context Set(x={x}, y={y}) → Tap(x={x}+50, y={y})
```



Similar to Anchor Tap but doesn't tap, just returns coordinates.

## See Also

- [Node Editor](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Editor)
- [Node Categories Overview](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview)
