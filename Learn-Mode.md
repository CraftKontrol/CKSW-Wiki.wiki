# Learn Mode
## Version 1.000
### Author: Arnaud Cassone © Artcraft Visuals

>[CKSW](https://github.com/CraftKontrol/CKSW-Wiki/wiki/) > [Learn Mode](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Learn-Mode)

Teach CraftKontrol SocialWorker where UI elements are located on your device for each platform.

Learn Mode allows you to:
- **Capture UI elements** by tapping on your phone screen
- **Map global actions** (like, follow, comment) to platform-specific buttons
- **Configure fallback strategies** for when primary elements move
- **Test learned elements** to verify correct mapping
- **Update mappings** when app UI changes
- **Learn page signatures** for page detection system
- **Export/import** element configurations

## Why Learn Mode?

Every platform has different UI layouts and element IDs. Learn Mode solves this by letting you teach the system exactly where each button is on YOUR device, YOUR app version, YOUR language settings.

**Benefits:**
- Works with any app version or language
- Adapts to UI changes automatically with fallbacks
- Platform-agnostic architecture
- No hardcoded coordinates
- Supports custom UI modifications

## Accessing Learn Mode

### For Platform Actions
1. Open CraftKontrol SocialWorker
2. Go to platform tab (e.g., **TikTok**)
3. Click **Learn Mode** button
4. Learn Mode dialog opens

### For Page Detection
1. Go to platform tab
2. Click **Learn Page** button
3. Page Learn Dialog opens

## Learn Mode Dialog

### Interface Components

**Actions List** (Left)
- All available actions for the platform
- Status indicators:
  - ✅ Green = Learned and tested
  - ⚠️ Yellow = Learned but not tested
  - ❌ Red = Not learned
- Search box to filter actions
- Filter dropdown (All/Learned/Unlearned)

**Element Info** (Right)
- Selected action details
- Learned element properties
- Fallback configurations
- Test buttons

**Bottom Toolbar**
- Capture Element button
- Save Mapping button
- Test Action button
- Close button

## Learning an Element

### Step-by-Step Process

1. **Select Action**
   - Click action name in list (e.g., "Like")
   - Action highlights in blue

2. **Prepare Device**
   - Open target app on device
   - Navigate to correct screen
   - Ensure target element is visible

3. **Capture Element**
   - Click **Capture Element** button
   - Dialog shows "Waiting for tap..."
   - Tap the button on your phone screen
   - System captures UI hierarchy

4. **Verify Selection**
   - Element Selector Dialog opens
   - Shows all elements near tap location
   - Primary match is pre-selected
   - Review element properties

5. **Configure Fallbacks**
   - Add fallback resource IDs (comma-separated)
   - Add fallback content descriptions
   - Supports regex and contains matching

6. **Save Mapping**
   - Click **Save Mapping** button
   - Element stored in platform config
   - Action marked as learned

7. **Test**
   - Click **Test Action** button
   - System attempts to find and tap element
   - Success = green indicator
   - Failure = check logs for details

## Element Properties

### Primary Identification

**resource-id**
- Android unique element identifier
- Example: `com.zhiliaoapp.musically:id/like_icon`
- Most reliable for element finding

**class**
- Android widget type
- Example: `android.widget.ImageView`
- Used with resource-id for specificity

**text**
- Visible text content
- Language-dependent
- Less reliable for buttons (often empty)

**content-desc**
- Accessibility description
- Example: "Like button"
- Good fallback option

**bounds**
- Screen coordinates [x1,y1][x2,y2]
- Absolute pixel positions
- Used as last resort (breaks on layout changes)

### Fallback Strategies

CraftKontrol SocialWorker uses a multi-tier fallback system:

**Tier 1: Primary Resource ID**
- Exact match on learned resource-id
- Fastest and most reliable

**Tier 2: Fallback Resource IDs**
- Comma-separated list of alternative IDs
- Tries exact match first, then contains match
- Example: `like_icon, dpl, heart_button`

**Tier 3: Fallback Content Descriptions**
- Comma-separated list of content-desc patterns
- Case-insensitive contains match
- Example: `like, favorite, heart`

**Tier 4: Bounds Position**
- Falls back to learned coordinate position
- Percentage-based for screen size independence
- Last resort (least reliable)

## Fallback Configuration Examples

### Like Button Example

```
Primary resource-id: com.zhiliaoapp.musically:id/like_icon

Fallback resource IDs:
  like_icon, dpl, heart, favorite_button

Fallback content descriptions:
  like, favorite, heart icon, love button

Result: Finds element even if:
- App updates and changes resource-id
- Language changes content-desc
- UI rearranges but IDs remain similar
```

### Comment Button Example

```
Primary resource-id: com.zhiliaoapp.musically:id/comment_icon

Fallback resource IDs:
  comment_icon, comment, message_icon, et_comment

Fallback content descriptions:
  comment, comments, add comment, write comment

Result: Robust matching across updates
```

## Element Selector Dialog

When you tap to capture an element, the Element Selector Dialog shows all possible matches.

### Dialog Components

**Elements List**
- All UI elements near tap location
- Sorted by distance from tap
- Shows resource-id, class, text, content-desc

**Filters**
- All: Show everything
- By Resource ID: Only elements with IDs
- By Text: Only elements with text
- By Class: Filter by widget type

**Search Box**
- Real-time filter by any property
- Case-insensitive
- Searches IDs, text, desc, class

**Element Details**
- Full properties of selected element
- Bounds visualization
- Hierarchy path

### Selecting the Right Element

**Tips:**
1. Look for resource-id with action name (e.g., `like_icon`)
2. Prefer ImageView/Button classes over containers
3. Avoid elements with generic IDs like `view`, `container`
4. Check element is actually tappable (not parent container)
5. Verify element is visible and not obscured

**Common Mistakes:**
- Selecting parent container instead of button
- Choosing element that's cut off screen
- Picking element that only appears sometimes

## Testing Learned Elements

### Test Button

After learning an element:
1. Click **Test** button
2. System searches for element using all strategies
3. If found, performs test tap
4. Watch device for visual feedback
5. Check status indicator:
   - ✅ Success = element found and tapped
   - ❌ Failure = element not found (see logs)

### Test Workflow

**Best Practice:**
1. Learn element in one app state
2. Change app state (scroll, navigate)
3. Return to original state
4. Test element
5. If fails, review fallback strategies

### Troubleshooting Failed Tests

**Element Not Found:**
- Check app is on correct screen
- Verify element is visible (not scrolled off)
- Review fallback IDs for typos
- Try refreshing UI dump

**Wrong Element Tapped:**
- Too many fallback matches
- Refine fallback patterns
- Make primary resource-id more specific

**Element Found But No Tap:**
- Element might be disabled/hidden
- Check for overlays blocking element
- Verify element bounds are correct

## Page Detection Learning

Page Learn Dialog teaches the system to recognize different screens.

### Opening Page Learn Dialog

1. Go to platform tab (e.g., TikTok)
2. Click **Learn Page** button
3. Navigate device to target page
4. Click **Refresh UI** to dump current screen

### Learning a Page Signature

1. **Refresh UI Dump**
   - Captures current screen layout
   - Parses all UI elements

2. **Name the Page**
   - Enter descriptive name (e.g., "For You Feed")
   - Must be unique per platform

3. **Select Anchors**
   - Choose 3-5 unique elements that identify this page
   - Click checkboxes next to reliable elements
   - Prefer elements with unique resource-ids

4. **Mark Required Anchors**
   - Check "Required" for must-have elements
   - Page detection short-circuits if required missing
   - Use for highly distinctive elements

5. **Configure Anchor Properties**
   - Choose which properties to match:
     - Resource ID (recommended)
     - Class (for generic elements)
     - Text (language-specific)
     - Content Description (accessibility)
     - Bounds (position-based, less reliable)
   - Use "content_desc" toggle for accessibility descriptions

6. **Set Minimum Score**
   - Confidence threshold (0.0-1.0)
   - Default: 0.5 (50% match)
   - Higher = more strict, fewer false positives

7. **Test Page Detection**
   - Click **Test** button
   - Shows detected page type and confidence
   - Verify correct page identified

8. **Save Signature**
   - Click **Save** button
   - Signature added to `data/page_signatures.json`

### Page Signature Examples

**For You Feed** (TikTok)
```
Anchors:
✓ resource-id: for_you_tab (Required)
✓ resource-id: video_player
✓ resource-id: author_name
✓ class: RecyclerView

Min Score: 0.6
Result: Reliable detection of main feed
```

**Profile Page** (TikTok)
```
Anchors:
✓ resource-id: profile_avatar (Required)
✓ resource-id: follow_button
✓ resource-id: follower_count
✓ resource-id: video_grid

Min Score: 0.7
Result: Distinguishes profile from feed
```

**Comments Section** (TikTok)
```
Anchors:
✓ resource-id: comment_list (Required)
✓ resource-id: comment_input
✓ resource-id: send_button
✓ text_contains: "Add comment"

Min Score: 0.5
Result: Detects when comments are open
```

## Platform Configuration Files

### Location

`platforms/{platform}/{platform}_elements.json`

Example: `platforms/tiktok/tiktok_elements.json`

### Format

```json
{
  "like": {
    "resource_id": "com.zhiliaoapp.musically:id/like_icon",
    "class": "android.widget.ImageView",
    "fallback_resource_ids": "like_icon,dpl,heart",
    "fallback_content_descs": "like,favorite,heart icon",
    "bounds": [900, 500, 1000, 600],
    "bounds_percent": [0.833, 0.416, 0.925, 0.5],
    "screen_size": [1080, 2400],
    "timestamp": "2025-01-15T10:30:00"
  }
}
```

### Manual Editing

You can edit element configs manually:
1. Open elements.json in text editor
2. Modify properties carefully
3. Save file
4. Restart application to reload

**Caution:** Invalid JSON will prevent loading. Always backup before editing.

## TikTok-Specific Notes

### Idle State Retry

TikTok videos auto-play, causing UI dump failures ("could not get idle state").

**Solution:** CKSocialWorker auto-retries with pause:
1. Dump fails on first attempt
2. System taps pause button (coordinates 521, 349)
3. Waits 0.5 seconds
4. Retries dump successfully

This applies to:
- Learn Mode captures
- Page Learn Dialog refreshes
- UI Dump node executions

### Common TikTok Elements

| Action | Typical Resource ID |
|--------|-------------------|
| Like | `like_icon`, `dpl` |
| Follow | `follow_button`, `user_follow` |
| Comment | `comment_icon`, `et_comment` |
| Share | `share_icon`, `share_button` |
| Profile | `avatar`, `author_avatar` |
| Pause | `video_player`, `play_pause` |

## Best Practices

### When to Use Learn Mode

- **After initial installation** - Learn all actions
- **App updates** - Re-learn if actions fail
- **Language changes** - Update text-based fallbacks
- **Device changes** - Screen sizes differ
- **New platform** - Complete initial learning

### Learning Strategy

1. **Learn in order of importance**
   - Like, Follow, Comment first
   - Share, Profile, others second
   - Advanced actions last

2. **Test thoroughly**
   - Test each immediately after learning
   - Test after app navigation
   - Test after device rotation (if supported)

3. **Use generous fallbacks**
   - 3-5 fallback IDs minimum
   - Include partial matches
   - Cover alternate languages

4. **Document your setup**
   - Note app version in comments
   - Record screen resolution
   - Save backup of elements.json

### Fallback Tips

- **Be specific but flexible** - Balance precision with robustness
- **Include common variations** - like/favorite, comment/reply
- **Use lowercase** - Content-desc matching is case-insensitive
- **Avoid overly generic** - "button", "view" match too much
- **Test all tiers** - Temporarily break primary to test fallbacks

## Advanced Features

### Regex Support

Fallback patterns support regex (contain matching):
```
Fallback IDs: like.*icon, .*heart.*, favorite_\d+
```

### Multi-Language Support

Add fallbacks for different languages:
```
Fallback content-descs:
  like, favorite, aimer, gefällt, curtir, 좋아요
```

### State-Aware Anchors

Page detection anchors support toggle states:
```json
{
  "checked": true,
  "selected": false,
  "text_contains_checked": "Following",
  "text_contains_unchecked": "Follow"
}
```

## Troubleshooting

### Can't Capture Element

- **Device not connected**: Check ADB connection
- **App not open**: Navigate to correct screen first
- **UI dump timeout**: Pause video/animation first
- **Permissions**: Grant USB debugging permission

### Wrong Element Selected

- **Too close to tap**: Increase selection radius
- **Container selected**: Use filters to find actual button
- **Multiple matches**: Refine search in Element Selector

### Test Always Fails

- **Element moved**: Re-learn element position
- **App updated**: Resource IDs may have changed
- **Wrong screen**: Navigate to correct page
- **Element hidden**: Check for overlays/popups

### Fallbacks Not Working

- **Typos in patterns**: Double-check spelling
- **Too specific**: Broaden matching criteria
- **Wrong delimiter**: Use commas, not semicolons
- **Case mismatch**: Content-desc matching is case-insensitive

### Page Detection Unreliable

- **Too few anchors**: Add more distinctive elements
- **Not required**: Mark key anchors as required
- **Low threshold**: Increase min_score
- **Wrong anchors**: Choose page-specific elements

## Export/Import

### Exporting Configuration

Share your learned elements:
```bash
# Copy elements file
copy platforms\tiktok\tiktok_elements.json my_backup.json
```

### Importing Configuration

Use someone else's learned elements:
```bash
# Replace with their file
copy their_elements.json platforms\tiktok\tiktok_elements.json
```

**Note:** Screen sizes may differ - test all elements after import.

## Next Steps

- Use learned elements in [Node Editor](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Editor) workflows
- Configure [Page Detection](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Page-Detect) for smart navigation
- Build workflows with [Social Action nodes](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Like)
- Review [Core Systems](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Core-Systems) for technical details
