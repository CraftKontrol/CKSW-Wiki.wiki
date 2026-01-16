# Page Detect
## Version 1.000
### Author: Arnaud Cassone © Artcraft Visuals

>[CKSW](https://github.com/CraftKontrol/CKSW-Wiki/wiki/) > [UI Detection](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview#6-ui-detection-5-nodes) > [Page Detect](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Page-Detect-Node)

Detects current page type and platform for context-aware workflows.

The Page Detect node analyzes the current screen's UI hierarchy to identify what page or view is currently displayed - video feed, profile page, comments section, search results, etc. - and which platform you're on (TikTok, Instagram, Facebook, etc.). This information is critical for adaptive workflows that behave differently based on context, ensuring actions are appropriate for the current page and preventing errors from attempting impossible actions.

**How it works:**
1. Performs UI Dump to get current screen hierarchy
2. Analyzes UI elements, resource IDs, and structure patterns
3. Matches patterns against known page signatures for each platform
4. Identifies platform (TikTok, Instagram, YouTube, etc.)
5. Identifies page type (feed, profile, comments, search, etc.)
6. Returns platform name, page type, and confidence score
7. Makes results available as {platform}, {page_type}, {page_confidence}

**Parameters:**
- **auto_correct** (boolean): Attempt to navigate to expected page if wrong page detected (default: false)
- **confidence_threshold** (number 0-1): Minimum confidence required (default: 0.7)
- **expected_page** (dropdown): Optional validation - warn if current page doesn't match

**Output variables:**
- **{platform}**: 'tiktok', 'instagram', 'facebook', 'twitter', 'youtube', 'unknown'
- **{page_type}**: 'feed', 'video', 'profile', 'comments', 'search', 'home', 'notifications', 'messages', 'settings'
- **{page_confidence}**: Confidence score 0-1 (higher = more certain)

**When to use:**
- Beginning of workflows to verify correct starting point
- Before platform-specific actions
- After navigation to verify page loaded correctly
- In multi-platform workflows that adapt behavior
- Error detection (wrong page = something went wrong)
- Conditional logic based on current context

**Basic page detection pattern:**
```
Page Detect → 
Log(message='Current location: {platform} - {page_type} (confidence: {page_confidence})') →

Condition(platform=='tiktok' AND page_type=='feed') → 
  Log('Correct page detected - starting TikTok feed workflow') →
  [TikTok-specific actions]
→ Else → 
  Log('⚠️ Unexpected page: {platform}/{page_type}') →
  Exit
→ End Condition
```

**Platform-adaptive workflow:**
```
Page Detect → 

Condition(platform=='tiktok') → 
  Log('TikTok detected - using swipe navigation') →
  Pause Video → Wait(0.5s) → UI Dump → [TikTok workflow]
  
→ Else If(platform=='instagram') → 
  Log('Instagram detected - using tap navigation') →
  Screenshot → [Instagram workflow]
  
→ Else If(platform=='youtube') → 
  Log('YouTube detected - using scroll navigation') →
  [YouTube workflow]
  
→ Else → 
  Log('❌ Unsupported platform: {platform}') →
  Exit
→ End Condition
```

**Navigation verification:**
```
# Attempt to open profile
Open Profile → 
Wait(2s) → 
Page Detect(expected_page='profile') → 

Condition(page_type=='profile' AND page_confidence >= 0.8) → 
  Log('✅ Profile page loaded successfully') →
  Social Extract('followers', 'posts', 'bio') →
  [Profile analysis actions]
  
→ Else → 
  Log('❌ Failed to reach profile page. Current: {page_type}') →
  Log('Confidence: {page_confidence}') →
  [Recovery logic or skip]
→ End Condition
```

**Multi-platform automation:**
```
Start → 
Page Detect → 
Context Set(variable_name='detected_platform', value={platform}) →

# Load platform-specific configuration
Condition(platform=='tiktok') → 
  Context Set(variable_name='like_limit', value=30) →
  Context Set(variable_name='scroll_method', value='swipe_up')
  
→ Else If(platform=='instagram') → 
  Context Set(variable_name='like_limit', value=60) →
  Context Set(variable_name='scroll_method', value='scroll_down')
  
→ Else If(platform=='facebook') → 
  Context Set(variable_name='like_limit', value=50) →
  Context Set(variable_name='scroll_method', value='scroll_down')
→ End Condition →

Log('Platform: {detected_platform}, Like Limit: {like_limit}') →
[Continue with adaptive workflow]
```

**Page-specific action routing:**
```
Loop(100) →
  Page Detect → 
  
  Condition(page_type=='feed' OR page_type=='video') → 
    # Normal content engagement
    Screenshot → AI Analyze → 
    Condition(quality=='high') → Like → End Condition →
    Scroll Down
    
  → Else If(page_type=='profile') → 
    # Profile-specific actions
    Log('On profile page - extracting data') →
    Social Extract('followers', 'bio') →
    [Navigate back to feed]
    
  → Else If(page_type=='comments') → 
    # Close comments and return to feed
    Log('In comments view - returning to feed') →
    Close Comments
    
  → Else → 
    # Unknown page - attempt recovery
    Log('⚠️ Unknown page detected: {page_type}') →
    [Recovery navigation]
  → End Condition
→ Loop End
```

**TikTok-specific page handling:**
```
Page Detect → 

Condition(platform=='tiktok') → 
  Condition(page_type=='feed' OR page_type=='video') → 
    # TikTok video feed - MUST pause for UI operations
    Pause Video → Wait(0.5s) → UI Dump → 
    Log('TikTok video page - paused for UI access') →
    [Safe TikTok operations]
    
  → Else If(page_type=='profile') → 
    # TikTok profile - no pause needed
    Log('TikTok profile page - direct access OK') →
    UI Dump → [Profile operations]
    
  → End Condition
→ End Condition
```

**Confidence validation:**
```
Page Detect → 
Log(message='Page detection confidence: {page_confidence}') →

Condition(page_confidence < 0.7) → 
  Log('⚠️ Low confidence page detection') →
  Log('Platform: {platform} (uncertain)') →
  Log('Page Type: {page_type} (uncertain)') →
  
  # Retry detection after wait
  Wait(1s) → Page Detect → 
  
  Condition(page_confidence < 0.7) → 
    Log('❌ Still low confidence - manual verification needed') →
    Exit
  → End Condition
→ End Condition
```

**Auto-correction navigation:**
```
Page Detect(
  auto_correct=true,
  expected_page='feed'
) → 

Condition(page_type != 'feed') → 
  Log('Wrong page detected: {page_type}') →
  Log('Auto-correction enabled - attempting navigation to feed') →
  
  # Platform-specific home navigation
  Condition(platform=='tiktok') → 
    [Tap home icon] → Wait(2s) → Page Detect
  → Else If(platform=='instagram') → 
    [Tap home icon] → Wait(2s) → Page Detect
  → End Condition →
  
  Condition(page_type=='feed') → 
    Log('✅ Successfully navigated to feed')
  → Else → 
    Log('❌ Auto-correction failed')
  → End Condition
→ End Condition
```

**State machine pattern:**
```
Context Set(variable_name='workflow_state', value='initializing') →

Loop(continuous) →
  Page Detect → 
  
  Condition(page_type=='feed') → 
    Context Set(variable_name='workflow_state', value='browsing') →
    [Content browsing logic]
    
  → Else If(page_type=='profile') → 
    Context Set(variable_name='workflow_state', value='analyzing_creator') →
    [Creator analysis logic]
    
  → Else If(page_type=='comments') → 
    Context Set(variable_name='workflow_state', value='reading_comments') →
    [Comment analysis logic]
    
  → End Condition →
  
  Log('Workflow State: {workflow_state}, Page: {page_type}')
→ Loop End
```

**Debugging page detection:**
```
Page Detect → 

Log(
  message='Page Detection Debug Info:
    Platform: {platform}
    Page Type: {page_type}
    Confidence: {page_confidence}
    UI Elements Found: {ui_element_count}
    Key Identifiers: {detected_identifiers}',
  level='debug'
) →

# Save UI dump for analysis if uncertain
Condition(page_confidence < 0.8) → 
  UI Dump → 
  Log(message='UI hierarchy saved for manual analysis', level='debug')
→ End Condition
```

**Platform detection signatures:**
- **TikTok**: Package name 'com.zhiliaoapp.musically', characteristic UI elements (like heart, comment speech bubble at right)
- **Instagram**: Package name 'com.instagram.android', bottom navigation bar with specific icons
- **Facebook**: Package name 'com.facebook.katana', distinctive blue header bar
- **YouTube**: Package name 'com.google.android.youtube', red branding elements
- **Twitter/X**: Package name 'com.twitter.android', characteristic timeline layout

**Page type signatures:**
- **feed/video**: Scrollable content, like/comment buttons, no profile info at top
- **profile**: User stats (followers, following, posts), profile picture, bio section, edit profile or follow button
- **comments**: Comment list, reply buttons, comment input field
- **search**: Search bar prominent, results grid or list
- **home**: Navigation bar at bottom or side, multiple sections visible

**Best practices:** Always detect page at workflow start (verify correct starting point), detect after navigation actions (verify success), use confidence threshold to catch uncertain states, combine with Log nodes to track page transitions, implement recovery logic for unexpected pages, use platform detection for adaptive workflows, verify expected_page after critical navigation, handle 'unknown' results gracefully (don't crash), re-detect after errors (state may have changed), combine with UI Dump for detailed analysis when confidence is low.

## Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `platform` | Dropdown | `tiktok` | Platform to detect |
| `confidence_threshold` | Float | `0.5` | Minimum confidence (0-1) |


## Input Ports

| Port | Type | Description |
|------|------|-------------|
| Execute In | Execute | Receives execution flow |


## Output Ports

| Port | Type | Description |
|------|------|-------------|
| Execute Out | Execute | Continues after detection |
| page_type | Data | Detected page (e.g., for_you_feed, profile_page) |
| confidence | Data | Detection confidence (0-1) |


## Usage Examples

### Example 1: Conditional Actions by Page

Different actions for different pages.

**Workflow:**
```
Page Detect → Condition(page_type=='for_you_feed'): [feed actions]
                                              ELSE: [other actions]
```



## Learn Page Signatures

Use Learn Mode → Learn Page to teach system about different page types.

See: [Learn Mode](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Learn-Mode)

## See Also

- [Node Editor](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Editor)
- [Node Categories Overview](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview)
