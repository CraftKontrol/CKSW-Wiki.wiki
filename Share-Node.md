# Share
## Version 1.000
### Author: Arnaud Cassone © Artcraft Visuals

>[CKSW](https://github.com/CraftKontrol/CKSW-Wiki/wiki/) > [Social Actions](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview#3-social-actions-9-nodes) > [Share](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Share-Node)

Opens the share dialog for current content.

The Share node activates the platform's native share functionality for the currently displayed content. This opens the share menu where you can copy links, share to other applications, save content locally, or perform platform-specific share actions. Different share targets can be specified to automate specific sharing workflows without manual menu navigation.

**How it works:**
1. Finds 'share_button' learned element (typically right-side icon)
2. Taps share button to open share menu
3. Share menu appears with available options
4. If specific target specified: Locates and taps target option
5. Executes share action (copy URL, open app, save file, etc.)
6. Returns success status

**Parameters:**
- **target** (dropdown, optional) - Share destination to automatically select:
  - `copy_link` (default) - Copy content URL to clipboard
  - `instagram` - Share to Instagram story/feed
  - `facebook` - Share to Facebook
  - `twitter` - Share to Twitter/X
  - `messages` - Share via Messages app
  - `whatsapp` - Share via WhatsApp
  - `download` - Save content to device storage
  - `more` - Opens full share menu (manual selection)

**Share targets explained:**
- **copy_link**: Copies content URL to system clipboard, accessible via {clipboard} variable or Context nodes. Useful for URL collection, tracking, or external processing.
- **instagram/facebook/twitter**: Cross-platform content sharing. Opens target app with content pre-loaded. Requires target app installed and logged in.
- **messages/whatsapp**: Messaging app sharing. Opens app with content ready to send. Requires choosing recipient.
- **download**: Saves video/image to device storage. Location varies by platform and device settings.
- **more**: Opens full native share menu without auto-selection. Use when target not in preset list.

**When to use:**
- Copying content URLs for tracking or collection
- Cross-platform content sharing automation
- Saving high-quality content locally
- Sharing via messaging apps
- Building curated content collections
- URL extraction for external analysis

**Common use case - high-quality content URL collection:**
```
Loop(20) → Scroll Down → Wait(2s) → 
Screenshot → Image Caption → AI Analyze(quality, category, virality_score) → 
Condition(quality=='high' AND virality_score >= 9) → 
Share(target='copy_link') → 
Context Set(url={clipboard}) → 
Log('Saved URL: {url}') → 
Context Get('url_list') → 
Context Set(url_list={url_list},{url})
```

This workflow scrolls through content, analyzes quality with AI, and collects URLs of high-quality, viral-potential content for later review, downloading, or reposting strategies.

**Platform differences:** TikTok: Right-side share arrow, copies to tiktok.com short URL. Instagram: Paper airplane icon, shares to instagram.com/reel URL. YouTube: Share button below video, youtube.com/watch?v= format. Twitter: Share icon, t.co short URL.

**Best practices:** Use copy_link for URL collection (most versatile), verify clipboard content after copy_link, add Wait(1s) after share action for app transitions, handle cases where share button not available (some private/restricted content), combine with Context nodes for URL storage, test cross-platform sharing with target apps installed.

## Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `target` | Dropdown | `copy_link` | Share destination |


## Input Ports

| Port | Type | Description |
|------|------|-------------|
| Execute In | Execute | Receives execution flow |


## Output Ports

| Port | Type | Description |
|------|------|-------------|
| Execute Out | Execute | Continues after share |


## Usage Examples

### Example 1: Copy Link

Copy content link to clipboard.

**Workflow:**
```
Share(target='copy_link') → Wait(1s)
```



Share targets: copy_link, instagram, whatsapp, messages

## See Also

- [Node Editor](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Editor)
- [Node Categories Overview](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview)
