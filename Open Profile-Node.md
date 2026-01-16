# Open Profile
## Version 1.000
### Author: Arnaud Cassone © Artcraft Visuals

>[CKSW](https://github.com/CraftKontrol/CKSW-Wiki/wiki/) > [Phone Actions](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview#2-phone-actions-12-nodes) > [Open Profile](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Open-Profile-Node)

Opens the creator's profile from a video or post.

The Open Profile node navigates from the current content (video, post, story, reel) to the creator's profile page. This allows you to check follower counts, view bio information, see other content, or perform profile-specific actions like following. The node uses platform-specific methods to access profiles - TikTok uses a swipe-left gesture, Instagram taps the username or avatar, YouTube taps the channel name.

**How it works:**
1. Detects current platform from page state
2. Executes platform-specific profile navigation method
3. TikTok: Swipe left from video screen
4. Instagram: Tap username or avatar at top
5. Facebook: Tap profile name or picture
6. Waits for profile page to load
7. Verifies profile page appeared (page detection)
8. Returns success status

**When to use:**
- Checking creator follower count before following
- Viewing profile bio information or links
- Browsing creator's other content for quality assessment
- Verifying creator authenticity (real vs spam accounts)
- Collecting creator demographic information
- Profile-based engagement decisions (follow if followers > 10k)

**Platform specifics:** TikTok swipes left from video, Instagram/Facebook tap username/avatar, Twitter/X tap profile picture or display name, YouTube tap channel name below video.

**Common pattern - selective following:**
```
Open Profile → Wait(2s) → Social Extract('followers') → 
Condition(followers > 10000 AND followers < 1000000) → 
Follow → [back navigation] → Scroll Down
```

**Best practices:** Add Wait(2s) after Open Profile for page load, extract follower data with Social Extract, navigate back to content feed after profile actions, combine with AI analysis for creator quality assessment, verify profile page loaded successfully before extracting data.

## Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `method` | Dropdown | `tap_username` | How to open (tap_username, swipe_left) |


## Input Ports

| Port | Type | Description |
|------|------|-------------|
| Execute In | Execute | Receives execution flow |


## Output Ports

| Port | Type | Description |
|------|------|-------------|
| Execute Out | Execute | Continues after profile opens |


## Usage Examples

### Example 1: View Creator Profile

Open profile to check follower count.

**Workflow:**
```
Open Profile → Wait(2s) → Social Extract('followers') → Log
```



Platform-specific: TikTok swipes left, Instagram taps username.

## See Also

- [Node Editor](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Editor)
- [Node Categories Overview](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview)
