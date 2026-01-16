# Core Systems
## Version 1.000
### Author: Arnaud Cassone © Artcraft Visuals

>[CKSW](https://github.com/CraftKontrol/CKSW-Wiki/wiki/) > [Core Systems](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Core-Systems)

Technical documentation for all backend systems powering CraftKontrol SocialWorker.

## ADB Manager

Android Debug Bridge manager for device communication.

**Core Functions:**
- Device connection and monitoring
- Command execution (tap, swipe, text input)
- UI hierarchy dumping
- Screenshot capture
- App launch and termination
- Key event sending

**Connection Management:**
```python
adb.connect()  # Auto-detect connected device
adb.disconnect()
adb.get_device_list()  # List all connected devices
adb.get_screen_size()  # Get device resolution
```

**Actions:**
```python
adb.tap(x, y)  # Tap coordinates
adb.swipe(x1, y1, x2, y2, duration_ms)  # Swipe gesture
adb.text(string)  # Type text
adb.press_key(keycode)  # Send key event
```

**Data Capture:**
```python
adb.screenshot(save_path)  # Capture screen
adb.dump_ui_hierarchy(save_path)  # Export UI XML
```

**App Control:**
```python
adb.start_app(package, activity=None)  # Launch app
adb.stop_app(package)  # Force stop app
adb.get_current_activity()  # Get foreground activity
```

**Configuration:**
- ADB path: Settings → ADB → adb.exe location
- Timeout: Default 10 seconds
- Retry logic: 3 attempts on failure

## UI Automator

Parses Android UI hierarchy and finds elements.

**Hierarchy Parsing:**
```python
elements = ui_automator.parse_ui_dump(xml_path)
# Returns list of UIElement objects
```

**Element Finding:**
```python
element = ui_automator.find_element(
    resource_id="like_icon",
    class_name="ImageView",
    text=None,
    content_desc=None
)
```

**Fallback Strategies:**
1. Exact resource-id match
2. Fallback resource-ids (comma-separated)
3. Fallback content-desc (case-insensitive)
4. Bounds-based position match

**Element Properties:**
- resource-id: Unique identifier
- class: Widget type (Button, ImageView, etc.)
- text: Visible text content
- content-desc: Accessibility description
- bounds: Screen coordinates [x1,y1][x2,y2]
- clickable: Boolean
- enabled: Boolean

**Find with Fallback:**
```python
strategies = [
    {"type": "resource_id", "value": "like_icon"},
    {"type": "resource_id_contains", "values": ["like", "heart"]},
    {"type": "content_desc", "values": ["like", "favorite"]}
]
element = ui_automator.find_with_fallback(strategies)
```

## Action Executor

Executes automation actions with rate limiting and randomness.

**Action Types:**
- tap, swipe, scroll_up/down, text, wait
- screenshot, ui_dump
- open_app, exit_app, unlock_phone
- like, follow, comment, post_comment, share
- pause_video, open_comments, close_comments

**Execution Flow:**
1. Check rate limits (`can_perform_action`)
2. Get element mapping (learned elements)
3. Find element using UIAutomator
4. Apply randomness offset
5. Execute action via ADB
6. Record action for rate limiting
7. Return ActionResult

**ActionResult:**
```python
result = ActionResult(
    success=True,
    message="Tapped at (500, 800)",
    data={"x": 500, "y": 800}
)
```

**Configuration:**
- Element mappings: `platforms/{platform}/{platform}_elements.json`
- Fallback strategies per action
- Coordinate offsets for human-like behavior

## Rate Limiter

Prevents platform bans through action rate limiting.

**Configuration (per platform):**
```json
{
  "tiktok": {
    "likes": {
      "per_hour": 30,
      "per_day": 200
    },
    "follows": {
      "per_hour": 20,
      "per_day": 100
    },
    "comments": {
      "per_hour": 10,
      "per_day": 50
    }
  }
}
```

**Checking Limits:**
```python
can_perform, reason = rate_limiter.can_perform_action("tiktok", "likes")
if can_perform:
    # Execute action
    rate_limiter.record_action("tiktok", "likes")
```

**Cooldown System:**
- Global minimum spacing: 3 seconds between any actions
- Per-action cooldowns
- Hourly rolling windows
- Daily rolling windows

**Tracking:**
- Action history: {platform: {action: [timestamps]}}
- Last action time per platform
- Automatic cleanup of old timestamps

## Randomness Engine

Generates human-like behavior patterns.

**Randomized Elements:**

**Tap Offsets:**
```python
offset_x, offset_y = randomness.get_tap_offset(max_offset=10)
# Returns ±10 pixel random offset
```

**Wait Times:**
```python
wait_time = randomness.get_wait_time(min_sec=0.5, max_sec=2.0)
# Returns Gaussian-distributed wait time
```

**Scroll Parameters:**
```python
start_y, end_y, duration = randomness.get_scroll_params()
# Returns varied scroll positions and speed
```

**Action Probability:**
```python
should_act = randomness.should_perform_action(probability=0.8)
# Returns True 80% of the time (randomly)
```

**Distribution:**
- Uses Gaussian (normal) distribution for natural variance
- Avoids perfectly uniform patterns
- Configurable via Settings → Safety → Randomness

## Scrcpy Manager

Manages scrcpy process for live phone preview.

**Process Control:**
```python
scrcpy.start(embedded=False, window_title="CKSW")
scrcpy.stop()
scrcpy.is_running  # Boolean status
```

**Configuration:**
```python
{
  "scrcpy_path": "C:\\scrcpy\\scrcpy.exe",
  "window_width": 400,
  "window_height": 866,
  "always_on_top": False,
  "no_control": False  # View-only mode
}
```

**Arguments Passed to scrcpy:**
- `--window-title`: Custom window title
- `--window-width/height`: Window dimensions
- `--always-on-top`: Keep window on top
- `--no-control`: Disable device control

**Process Management:**
- Detached process (doesn't block CKSW)
- Auto-restart on crash (optional)
- Clean shutdown on CKSW exit

## Image Captioner

Generates captions for images using Google Vision API.

**Providers:**
- **Google Vision** (primary): Best quality, requires API key

**Caption Generation:**
```python
result = captioner.caption_image(
    image_path="/path/to/image.png",
    provider="google_vision",
    max_labels=5,
    min_score=0.7,
    detail_level="short"  # short/medium/detailed
)
```

**CaptionResult:**
```python
{
    "caption": "A person dancing in a park",
    "labels": [
        {"name": "person", "score": 0.95},
        {"name": "dance", "score": 0.88},
        {"name": "park", "score": 0.82}
    ],
    "provider": "google_vision"
}
```

**Detail Levels:**
- **short**: Single sentence description
- **medium**: 2-3 sentences with context
- **detailed**: Comprehensive description with emotions/mood

**Configuration:**
- Settings → Caption → Google Vision API Key
- Language hints: Preferred languages for labels
- Max labels: 1-20 labels to return
- Min confidence: 0.0-1.0 threshold

## Page Detector

Detects current page/screen type from UI hierarchy.

**Detection Process:**
1. Load page signatures from `data/page_signatures.json`
2. Dump current UI hierarchy
3. Score each page signature against current UI
4. Return highest-scoring page above threshold

**Anchor Matching:**
```python
anchors = [
    {"resource_id": "for_you_tab", "required": True},
    {"class": "RecyclerView"},
    {"text_contains": "For You"}
]
```

**Scoring:**
- Each anchor match contributes to score
- Required anchors short-circuit (must match)
- Score = matched_anchors / total_anchors
- Confidence threshold (default 0.5)

**PageDetectionResult:**
```python
{
    "page_type": "for_you_feed",
    "confidence": 0.85,
    "matched_anchors": 6,
    "total_anchors": 7
}
```

**Usage:**
```python
result = page_detector.detect(
    platform="tiktok",
    min_score=0.5
)
print(result.page_type)  # "for_you_feed"
```

## Database System

SQLite database for history storage.

**Location:** `database/socialworker.db`

**Tables:**

**actions**
```sql
CREATE TABLE actions (
    id INTEGER PRIMARY KEY,
    timestamp DATETIME DEFAULT CURRENT_TIMESTAMP,
    platform TEXT NOT NULL,
    action_type TEXT NOT NULL,
    result TEXT,  -- success/failure
    content_url TEXT,
    metadata TEXT  -- JSON
);
```

**ai_decisions**
```sql
CREATE TABLE ai_decisions (
    id INTEGER PRIMARY KEY,
    timestamp DATETIME DEFAULT CURRENT_TIMESTAMP,
    platform TEXT NOT NULL,
    decision TEXT NOT NULL,
    options TEXT,  -- JSON array
    reasoning TEXT,
    confidence REAL,
    context TEXT  -- JSON
);
```

**comments**
```sql
CREATE TABLE comments (
    id INTEGER PRIMARY KEY,
    action_id INTEGER,
    text_content TEXT NOT NULL,
    diversity_score REAL,
    language TEXT,
    tone TEXT,
    emoji_count INTEGER,
    FOREIGN KEY(action_id) REFERENCES actions(id)
);
```

**Operations:**
```python
db.insert_action(platform, action_type, result, metadata)
db.get_recent_actions(limit=100, platform=None)
db.get_ai_decisions(days=7, platform=None)
db.calculate_statistics(start_date, end_date)
```

## Analytics Engine

Calculates diversity scores and pattern detection.

**Diversity Score Calculation:**
```python
score = analytics.calculate_diversity_score(
    text="New comment text",
    history=[...]  # Recent comments
)
# Returns 0.0-1.0 (1.0 = most diverse)
```

**Metrics:**
- **Word overlap**: Jaccard similarity of word sets
- **Phrase overlap**: Common 2-3 word phrases
- **Structure similarity**: Length and punctuation patterns

**Pattern Detection:**
```python
patterns = analytics.detect_patterns(comments)
# Returns: {
#     "repeated_phrases": [...],
#     "common_templates": [...],
#     "emoji_patterns": [...]
# }
```

**Statistics:**
```python
stats = analytics.get_statistics(days=30)
# Returns action counts, success rates, diversity trends
```

## Version Manager

Tracks application version and updates.

**Version File:** `version.json`
```json
{
    "version": "1.000",
    "build": "2025.01.15",
    "changelog": [...]
}
```

**Operations:**
```python
version = version_manager.get_current_version()
is_new = version_manager.check_for_updates()
changelog = version_manager.get_changelog()
```

**Update Process:**
1. Check GitHub releases API
2. Compare versions
3. Download new version (optional)
4. Prompt user to update

## Platform Architecture

Plugin system for multiple platforms.

**Base Platform Class:**
```python
class BasePlatform(ABC):
    @abstractmethod
    def get_actions(self) -> List[str]:
        pass
    
    @abstractmethod
    def get_element_config_path(self) -> Path:
        pass
    
    @abstractmethod
    def get_platform_config(self) -> dict:
        pass
```

**Platform Implementations:**
- `platforms/tiktok/tiktok_platform.py`
- `platforms/instagram/` (planned)
- `platforms/bluesky/` (planned)

**Adding New Platform:**
1. Create folder: `platforms/newplatform/`
2. Implement `NewPlatformPlatform(BasePlatform)`
3. Create `newplatform_elements.json`
4. Create `newplatform_config.json`
5. Register in platform registry

**Platform Configuration:**
```json
{
    "name": "tiktok",
    "package": "com.zhiliaoapp.musically",
    "actions": ["like", "follow", "comment", ...],
    "rate_limits": {...},
    "page_signatures": [...]
}
```

## Next Steps

- Review [User Interface](https://github.com/CraftKontrol/CKSW-Wiki/wiki/User-Interface) for UI components
- Explore [Advanced Systems](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Advanced-Systems) for subgraphs
- Check [Installation Setup](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Installation-Setup) for configuration
