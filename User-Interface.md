# User Interface
## Version 1.000
### Author: Arnaud Cassone © Artcraft Visuals

>[CKSW](https://github.com/CraftKontrol/CKSW-Wiki/wiki/) > [User Interface](https://github.com/CraftKontrol/CKSW-Wiki/wiki/User-Interface)

Complete guide to the CraftKontrol SocialWorker user interface, covering all tabs, dialogs, and visual components.

## Main Window

The main window uses a Material Design 3 theme with CraftKontrol branding colors.

### Window Structure

**Title Bar**
- Application name and version
- Minimize, Maximize, Close buttons
- Window drag area

**Menu Bar** (Top)
- File: New, Open, Save, Exit
- Edit: Undo, Redo, Copy, Paste
- View: Zoom, Grid, Theme
- Tools: Learn Mode, Page Learn, Settings
- Help: Documentation, About

**Tab Bar** (Below Menu)
- Node Editor (main workflow canvas)
- TikTok (platform-specific tab)
- Instagram (platform tab)
- Statistics (analytics and charts)
- Logs (log viewer)
- Scheduler (task scheduling)
- Settings (configuration)

**Status Bar** (Bottom)
- Device connection status (green/red indicator)
- Execution status (idle/running/stopped)
- Node count in current workflow
- Zoom level
- Current time

### Theme Colors

**Primary Palette:**
- Primary: `#1976D2` (Blue)
- Secondary: `#424242` (Dark Gray)
- Success: `#4CAF50` (Green)
- Warning: `#FFC107` (Amber)
- Error: `#F44336` (Red)
- Info: `#2196F3` (Light Blue)

**Background:**
- Main: `#1E1E1E` (Dark)
- Surface: `#2D2D2D` (Slightly lighter)
- Canvas: `#252525` (Node editor background)

**Text:**
- Primary: `#FFFFFF` (White)
- Secondary: `#B0B0B0` (Light Gray)
- Disabled: `#666666` (Dark Gray)

## Node Editor Tab

Visual workflow creation canvas. See [Node Editor](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Editor) for complete documentation.

**Key Features:**
- Infinite scrollable canvas with grid
- Drag-and-drop node placement
- Visual connection wires
- Context menu (right-click)
- Properties panel (right side)
- Node palette (left side)
- Toolbar with Execute/Stop/Save/Load

**Keyboard Shortcuts:**
- Ctrl+N: Add node
- Ctrl+S: Save workflow
- Ctrl+Z/Y: Undo/Redo
- Del: Delete selection
- F5: Execute
- Esc: Stop

## Statistics Tab

Analytics visualization with pie charts and timeline.

### Pie Charts Section

Displays quality metrics using the PIE_META system:

**Success vs Errors** (Green accent, medium size)
- Success rate percentage
- Error rate percentage
- Total actions count

**Diversity vs Repeat** (Blue accent, large size)
- Unique comments percentage
- Repeated patterns percentage
- Diversity score trend

**Creative vs Obvious** (Purple accent, large size)
- Creative comment percentage
- Obvious/generic percentage
- Creativity score

**Short vs Length** (Orange accent, large size)
- Short comments (<50 chars)
- Medium comments (50-150 chars)
- Long comments (>150 chars)

**Risk Level** (Red accent, medium size)
- Low risk actions
- Medium risk actions
- High risk actions

**Total Actions / Risk** (Multi-color, large size)
- Action type distribution
- Risk-weighted totals
- Platform breakdown

### PIE_META System

Each pie chart has metadata controlling:
- **type**: quality, risk, volume
- **importance**: 1-3 (affects size)
- **padding**: Spacing around chart
- **base_size**: Default dimensions
- **min_size / max_size**: Size constraints
- **accent**: Primary color

### Timeline Section

Interactive time-series visualization.

**Features:**
- Line charts showing action counts over time
- Selectable date range (day/week/month/year)
- Fetches up to 365 days of history
- Multiple series (likes, follows, comments)
- Hover tooltips with exact counts
- Zoom and pan controls

**Range Selector:**
- Day: Last 24 hours (hourly buckets)
- Week: Last 7 days (daily buckets)
- Month: Last 30 days (daily buckets)
- Year: Last 12 months (monthly buckets)

**Configuration:**
- Settings → Statistics → Timeline
- `use_fake_data`: Enable synthetic data for testing
- Refresh interval: Auto-update every N seconds

### Summary Cards

Quick stats at top of page:

**Total Actions**
- Count of all recorded actions
- Percentage change from previous period

**Success Rate**
- Percentage of successful actions
- Trend indicator (up/down)

**Avg Diversity**
- Mean diversity score (0-1)
- Quality indicator

**Actions Today**
- Count since midnight
- Hourly rate

## Logs Tab

Real-time log viewer with filtering and search capabilities.

### Log Display

**Table View:**
- Timestamp column
- Level column (DEBUG/INFO/WARNING/ERROR)
- Module column (which component logged)
- Message column (log content)

**Features:**
- Color-coded by level (INFO=white, WARNING=yellow, ERROR=red)
- Auto-scroll to latest (optional)
- Copy log entries
- Select and export logs

### Filters

**Log Level Filter**
- ALL: Show everything
- DEBUG: Debug and above
- INFO: Info and above (default)
- WARNING: Warnings and errors only
- ERROR: Errors only
- CRITICAL: Critical only

**Module Filter**
- ALL: All components
- Or select specific: core, ai, ui, platforms, etc.
- Editable combo box for custom filter

**Time Range**
- Last N minutes (1-1440)
- Default: Last 60 minutes
- Slider or spin box control

**Search Box**
- Real-time filter by text
- Case-insensitive
- Searches all columns

### Controls

**Auto-Refresh Toggle**
- When enabled, polls logs every 5 seconds
- Live indicator shows when active
- Disable to freeze view for reading

**Clear Logs Button**
- Clears displayed logs (not files)
- Reloads from files

**Export Logs Button**
- Export visible logs to file
- Choose format: TXT, CSV, JSON
- Select destination

**Filter by Execution**
- Show only logs from specific workflow run
- Dropdown of recent executions

### Log Sources

**app.log** - Main application logs
- Startup/shutdown
- Configuration loading
- UI events
- General errors

**automation.log** - Workflow execution logs
- Node execution
- Action results
- AI responses
- Device communication

### Log Rotation

Logs automatically rotate when they reach size limit:
- Max size: 10MB per file
- Backups: Keep last 5 files
- Format: `app.log`, `app.log.1`, `app.log.2`, etc.

## Settings Tab

Comprehensive configuration interface organized into sub-tabs.

### General Settings

**Application:**
- Language: English (more languages coming)
- Theme: Dark/Light
- Auto-save: Enable/Disable
- Check for updates: On startup

**Paths:**
- Working directory
- Templates folder
- Database location
- Logs folder

### ADB Settings

**Connection:**
- ADB executable path
- Device serial (auto-detect or manual)
- Connection timeout (seconds)
- Retry attempts

**Advanced:**
- Enable TCP/IP mode
- Custom ADB port
- Debug logging

### scrcpy Settings

**Display:**
- scrcpy executable path
- Window width (pixels)
- Window height (pixels)
- Always on top: Yes/No
- No control (view-only): Yes/No

**Performance:**
- Bit rate (Mbps)
- Max FPS (15-60)
- Video codec: H.264/H.265
- Display buffer

### Mistral AI Settings

**API Configuration:**
- API Key (secure input, masked)
- Model selection:
  - mistral-small-latest (fast, cheap)
  - mistral-medium-latest (balanced)
  - mistral-large-latest (best quality)
- API endpoint URL
- Request timeout (seconds)
- Max retries

**Generation Parameters:**
- Temperature (0.0-1.0, creativity)
- Max tokens (response length)
- Top P (nucleus sampling)

### AI Personality Settings

**Comment Generation:**
- Language: English, French, Spanish, etc.
- Tone: casual, professional, enthusiastic, sarcastic
- Engagement level: low (1-2), medium (3-5), high (6-10)
- Emoji usage: Yes/No
- Emoji density: none, low, medium, high
- Max comment length (characters)

**Content Preferences:**
- Preferred topics (comma-separated)
- Avoid topics (comma-separated)
- Custom personality prompt

### OCR Settings

**Provider Selection:**
- Tesseract (local, free)
- OCR.Space (cloud, free tier)
- Google Vision (cloud, paid)

**Tesseract Configuration:**
- Tesseract executable path
- Language data path
- Default language (eng)
- PSM mode (6=single block)
- OEM mode (3=default)

**OCR.Space Configuration:**
- API key
- API endpoint
- Language
- OCR engine (1 or 2)

**Google Vision Configuration:**
- API key
- Project ID
- Language hints

### Caption Settings

**Google Vision:**
- API key
- Endpoint URL
- Max labels (1-20)
- Min confidence score (0.0-1.0)
- Language hints
- Detail level: short, medium, detailed

### CKServer Settings

**Connection:**
- Enable CKServer logging: Yes/No
- Server URL
- API key
- Project name
- Retry attempts

**Data Upload:**
- Auto-upload logs: Yes/No
- Upload frequency (minutes)
- Include screenshots: Yes/No

### Rate Limiting Settings

Per-platform action limits:

**TikTok:**
- Likes: Per hour / Per day
- Follows: Per hour / Per day
- Comments: Per hour / Per day
- Shares: Per hour / Per day

**Instagram:**
- (Similar structure)

**Global:**
- Enable rate limiting: Yes/No
- Minimum action spacing (seconds)
- Cooldown after error (seconds)

### Safety Settings

**Randomness:**
- Enable human-like behavior: Yes/No
- Tap offset range (pixels): 0-20
- Wait time variance (%): 0-100
- Scroll variation: Yes/No

**Error Handling:**
- Stop on error: Yes/No
- Max consecutive errors: 1-10
- Auto-recovery attempts: 0-5

**Emergency Stop:**
- Global hotkey: Ctrl+Shift+Esc (configurable)
- Enable hotkey: Yes/No

### UI Settings

**Node Editor:**
- Grid size (pixels): 10-50
- Auto-save: Yes/No
- Show grid: Yes/No
- Animate connections: Yes/No
- Execution speed (ms): 50-500
- Max undo levels: 10-100

**Statistics:**
- Refresh interval (seconds)
- Use fake data (testing): Yes/No
- Chart animations: Yes/No

**Logs:**
- Auto-refresh: Yes/No
- Refresh interval (seconds)
- Default log level
- Max displayed logs

### Buttons

**Reset to Defaults** - Restore all settings to factory defaults
**Import Settings** - Load settings from JSON file
**Export Settings** - Save settings to JSON file
**Apply** - Save changes without closing
**OK** - Save and close
**Cancel** - Discard changes and close

## Scheduler Tab

Task scheduling interface (Phase 2 - currently placeholder).

### Planned Features

**Task List:**
- Scheduled workflows
- Recurrence: Once, Daily, Weekly, Monthly
- Start time and date
- End conditions
- Enable/Disable toggle

**Task Configuration:**
- Workflow to execute
- Platform selection
- Rate limit overrides
- Notification settings

**Status:**
- Next run time
- Last run result
- Run history

**Note:** Scheduler is a placeholder in current version. Full implementation coming in Phase 2.

## Phone Preview

Live device screen mirroring via scrcpy.

### Features

- Real-time device screen display
- Click on preview to tap device (if control enabled)
- Window resizable
- Always-on-top option
- View-only mode available

### Controls

**Start Preview Button**
- Launches scrcpy process
- Opens preview window
- Auto-connects to device

**Stop Preview Button**
- Closes scrcpy window
- Releases device

**Settings Button**
- Quick access to scrcpy configuration

### Window Management

**Resizing:**
- Drag window borders
- Maintains aspect ratio
- Or set fixed size in Settings

**Position:**
- Drag to reposition
- Always-on-top keeps above CKSW

**Quality:**
- Adjust bit rate for performance
- Lower FPS if laggy
- Try H.265 codec on supported devices

## Execution Dialog

Displays workflow execution progress in real-time.

### Dialog Components

**Title Bar:**
- "Executing Workflow..."
- Stop button (red X)

**Progress Area:**
- Current node being executed (highlighted)
- Node status icons:
  - ⏳ Pending (gray)
  - ▶️ Executing (blue)
  - ✅ Success (green)
  - ❌ Failed (red)
  - ⏭️ Skipped (yellow)

**Log Output:**
- Real-time execution messages
- Node names and results
- Error details
- Timestamps

**Details Panel:**
- Execution time elapsed
- Nodes completed / total
- Success rate
- Current context variables

**Controls:**
- Stop button (emergency halt)
- Pause button (future feature)
- Close button (after completion)

### Execution Flow Visualization

The dialog shows the workflow visually with:
- Nodes in execution order
- Current node highlighted
- Completed nodes with checkmarks
- Failed nodes with X marks
- Real-time status updates

### Log Messages

Types of messages shown:
- **[INFO]** Node execution started
- **[SUCCESS]** Action completed
- **[ERROR]** Action failed with details
- **[WARNING]** Non-fatal issues
- **[DEBUG]** Detailed trace (if enabled)
- **[AI Decision]** AI decision prompts and results
- **[Page Detect]** Page detection results

### Stopping Execution

**Stop Button:**
- Click to request stop
- Workflow finishes current node then stops
- Clean shutdown

**Force Stop:**
- Press Ctrl+Shift+Esc (global hotkey)
- Immediate halt
- May leave device in unexpected state

## Dialogs

### Learn Mode Dialog

See [Learn Mode](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Learn-Mode) for complete documentation.

**Components:**
- Actions list with status indicators
- Element info panel
- Capture/Save/Test buttons
- Search and filter controls

### Element Selector Dialog

Appears when capturing elements in Learn Mode.

**Features:**
- List of all elements near tap location
- Sortable by distance, resource-id, class
- Filters: All, By Resource, By Text, By Class
- Search box for real-time filtering
- Element details preview
- Select button to confirm choice

### Page Learn Dialog

Configure page detection signatures.

**Components:**
- UI dump display (current screen)
- Anchors list (elements to match)
- Anchor configuration (properties to check)
- Required toggle for must-have anchors
- Test button to verify detection
- Save button to store signature

### About Dialog

Application information.

**Shows:**
- CraftKontrol SocialWorker logo
- Version number
- Author: Arnaud Cassone © Artcraft Visuals
- License: MIT
- Technologies used
- GitHub link
- Support email

## Hotkeys

Global and local keyboard shortcuts.

### Global Hotkeys

**Ctrl+Shift+Esc** - Emergency Stop
- Works anywhere in OS
- Immediately halts workflow execution
- Configure in Settings → Safety → Emergency Stop

### Application Hotkeys

**File Operations:**
- Ctrl+N: New workflow
- Ctrl+O: Open workflow
- Ctrl+S: Save workflow
- Ctrl+Shift+S: Save As
- Ctrl+W: Close tab
- Ctrl+Q: Quit application

**Editing:**
- Ctrl+Z: Undo
- Ctrl+Y or Ctrl+Shift+Z: Redo
- Ctrl+X: Cut
- Ctrl+C: Copy
- Ctrl+V: Paste
- Ctrl+A: Select All
- Del: Delete

**Node Editor:**
- Ctrl+F: Search nodes
- F5: Execute workflow
- Esc: Stop execution
- Ctrl+0: Reset zoom
- Space+Drag: Pan canvas
- Mouse Wheel: Zoom in/out

**View:**
- Ctrl+1-7: Switch tabs
- F11: Full screen
- Ctrl+Plus: Zoom in
- Ctrl+Minus: Zoom out

## Accessibility

### Screen Reader Support

- Alt text on all buttons
- Proper ARIA labels
- Keyboard navigation throughout

### High Contrast Mode

- Supports OS high contrast themes
- Increased contrast ratios
- Clear visual feedback

### Keyboard Navigation

- Tab: Move between controls
- Arrow keys: Navigate lists/trees
- Enter/Space: Activate buttons
- Esc: Cancel/Close dialogs

## Customization

### Color Themes

Future: Light theme option
- Currently: Dark theme only
- Coming: User-defined themes
- Custom accent colors

### Layout

**Adjustable panels:**
- Node Editor properties panel: Resize or hide
- Statistics chart sizes: Configurable via PIE_META
- Log viewer columns: Reorder and resize

### Window State

- Window position saved on close
- Tab selection remembered
- Splitter positions persisted

## Performance Tips

**Optimize UI responsiveness:**
- Disable animations if laggy (Settings → UI)
- Reduce log retention (Settings → Logs)
- Lower scrcpy bit rate/FPS
- Close unused tabs
- Minimize while executing long workflows

## Troubleshooting UI Issues

### UI Not Responding

- Check CPU usage (Task Manager)
- Close scrcpy if not needed
- Reduce animation settings
- Restart application

### Charts Not Loading

- Verify database connection
- Check date range selection
- Enable fake data temporarily (Settings → Statistics)
- Review logs for errors

### Theme Issues

- Restart application after theme change
- Clear Qt cache: Delete `.qt` folder in user directory
- Reset theme to default

## Next Steps

- Explore [Node Editor](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Editor) workflow creation
- Configure [Settings](https://github.com/CraftKontrol/CKSW-Wiki/wiki/User-Interface#settings-tab) for your setup
- Review [Statistics](https://github.com/CraftKontrol/CKSW-Wiki/wiki/User-Interface#statistics-tab) to track performance
- Check [Logs](https://github.com/CraftKontrol/CKSW-Wiki/wiki/User-Interface#logs-tab) for debugging
