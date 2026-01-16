# Open App
## Version 1.000
### Author: Arnaud Cassone © Artcraft Visuals

>[CKSW](https://github.com/CraftKontrol/CKSW-Wiki/wiki/) > [Phone Actions](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview#2-phone-actions-12-nodes) > [Open App](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Open-App-Node)

Launches an application on the device.

The Open App node starts an Android application using its package name. This is typically the first action in any mobile automation workflow, establishing the environment where subsequent actions will occur. The node can launch apps from any state (not running, running in background, or already foreground) and can optionally target a specific activity within the app.

**Key characteristics:**
- Launches apps by package name identifier
- Optional specific activity targeting
- Works from any app state (closed, background, foreground)
- Essential workflow initialization step
- Returns success/failure status

**How it works:**
1. Open App node receives execution flow
2. Constructs ADB activity manager command
3. If activity specified: Launches exact activity
4. If no activity: Launches default launcher activity
5. Android system brings app to foreground
6. Waits for app initialization
7. Returns success status
8. Execution continues after app is running

**Parameters:**
- **package**: Android package name (default: 'com.zhiliaoapp.musically')
- **activity**: Specific activity to launch (optional, default: empty = default launcher)

**Common package names:**

**Social Media:**
- TikTok: `com.zhiliaoapp.musically`
- Instagram: `com.instagram.android`
- Bluesky: `xyz.blueskyweb.app`
- Twitter/X: `com.twitter.android`
- Facebook: `com.facebook.katana`

**Others:**
- YouTube: `com.google.android.youtube`
- Chrome: `com.android.chrome`
- Gmail: `com.google.android.gm`

**Finding package names:**
```bash
# List installed packages
adb shell pm list packages | grep [search_term]

# Get current running app
adb shell dumpsys window | grep mCurrentFocus
```

**Activity parameter:**
Advanced usage for targeting specific app screens:
```python
# Launch TikTok directly to For You feed
Open App(
    package='com.zhiliaoapp.musically',
    activity='com.ss.android.ugc.aweme.main.MainActivity'
)

# Launch Instagram to camera
Open App(
    package='com.instagram.android',
    activity='com.instagram.creation.camera.CameraActivity'
)
```

**When to use:**
- Start of every mobile automation workflow
- After device unlock to enter app environment
- Switching between different apps
- Returning to app after background operations
- Ensuring app is active before actions

**Best practices:**
- Always add Wait(3-5s) after Open App for initialization
- Use at workflow start after Unlock Phone
- Verify app is installed before attempting launch
- Handle launch failures with error checking
- Consider app launch time (some apps take 5-10s)

**Timing considerations:**
- Lightweight apps: 1-2s launch time
- Social media apps: 3-5s launch time
- Heavy apps: 5-10s launch time
- Always err on side of longer waits

**Error handling:**
Open App may fail if:
- Package name incorrect or misspelled
- App not installed on device
- App crashes during launch
- Insufficient memory
- Permission issues

**Common patterns:**
```
Start → Unlock Phone → Wait(1s) → 
Open App('com.zhiliaoapp.musically') → Wait(4s) →
Page Detect → Condition(page_type=='for_you_feed') → [actions]
```

Complete initialization: unlock, launch, wait, verify page, proceed.

```
Open App → Wait(3s) → UI Dump → Page Detect → 
Condition(page_type!='for_you_feed') → 
    TRUE: [navigate to feed] →
    FALSE: [start browsing] →
```

Launch app and navigate to correct starting page.

## Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `package` | String | `com.zhiliaoapp.musically` | App package name |
| `activity` | String | `` | Specific activity (optional) |


## Input Ports

| Port | Type | Description |
|------|------|-------------|
| Execute In | Execute | Receives execution flow |


## Output Ports

| Port | Type | Description |
|------|------|-------------|
| Execute Out | Execute | Continues after app opens |


## Usage Examples

### Example 1: Start TikTok

Open TikTok app.

**Workflow:**
```
Start → Open App('com.zhiliaoapp.musically') → Wait(3s) → [actions]
```



## Common Package Names

- **TikTok**: `com.zhiliaoapp.musically`
- **Instagram**: `com.instagram.android`
- **Bluesky**: `xyz.blueskyweb.app`

## See Also

- [Node Editor](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Editor)
- [Node Categories Overview](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview)
