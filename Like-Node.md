# Like
## Version 1.000
### Author: Arnaud Cassone © Artcraft Visuals

>[CKSW](https://github.com/CraftKontrol/CKSW-Wiki/wiki/) > [Social Actions](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview#3-social-actions-9-nodes) > [Like](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Like-Node)

Likes the current content (video, post, photo, etc). Automatically finds and taps the like button using learned elements.

The Like node is one of the most commonly used social actions in automation workflows. It automatically locates and taps the like button/heart icon for the current content, whether it's a video, photo, post, story, or reel. The node uses learned elements from Learn Mode, applying intelligent fallback strategies to ensure reliability across UI changes, themes, and platform updates.

**How it works:**
1. Like node receives execution flow
2. Loads 'like_icon' element configuration from learned elements database
3. Performs UI dump to get current screen hierarchy
4. Searches for like button using multiple fallback strategies:
   - Resource ID match (most reliable)
   - Content description match
   - Visual position match (bottom-center area)
   - Icon recognition (heart shape)
5. Finds element center coordinates
6. Applies random offset (±5-15 pixels) for human-like behavior
7. Executes tap on like button
8. Optionally verifies action success (color change, state change)
9. Records action to history database for rate limiting
10. Returns success status

**Rate limiting - CRITICAL:** Social platforms strictly limit engagement actions to prevent spam. TikTok limits: approximately 30 likes per hour, 200 likes per day. Instagram: roughly 400 likes per day, with hourly burst limits. Exceeding these limits triggers temporary action blocks, account warnings, or shadowbans where your engagement becomes invisible to others. CKSW automatically tracks and enforces these limits through the History system.

**When to use:**
- Engaging with quality content in your niche
- Building presence through strategic engagement
- Automated content appreciation in curated feeds
- Testing engagement workflows during development
- Collecting liked content for later analysis or reference

**AI-powered selective liking:** Don't like everything - use AI analysis to be strategic. Example workflow that maintains high engagement quality:
```
Loop(50) → Scroll Down → Wait(2s) → Screenshot → 
Image Caption → AI Analyze(quality, category, engagement_potential) → 
Condition(quality=='high' AND category=='dance_music' AND engagement_score >= 8) → 
Like → Wait(1s)
```

**Best practices:** Always learn like button location first using Learn Mode, strictly respect platform rate limits (never exceed daily maximums), combine with AI Analyze for selective, quality-based liking, add Wait(0.5-1s) after like for UI update, monitor success rate (should be >95%), use in loops with rate limit checking, track total daily likes with History nodes, vary wait times randomly for human-like behavior.

**Error handling:** If like fails repeatedly, re-run Learn Mode (UI may have changed), check if you're action-blocked (temporary restriction), verify element visibility (scrolling may have moved content), ensure content isn't already liked (some workflows need like-state detection).

## Parameters

*No parameters*

## Input Ports

| Port | Type | Description |
|------|------|-------------|
| Execute In | Execute | Receives execution flow |


## Output Ports

| Port | Type | Description |
|------|------|-------------|
| Execute Out | Execute | Continues after like |
| success | Data | True if like successful |


## Usage Examples

### Example 1: Simple Like

Like current video.

**Workflow:**
```
Start → Open App → Scroll Down → Like → End
```

### Example 2: Conditional Like

Like only high-quality content.

**Workflow:**
```
Screenshot → AI Analyze → Condition(quality=='high') → TRUE: Like
```



## Rate Limiting

**TikTok Limits**:
- 30 likes/hour
- 200 likes/day

Exceeding limits may result in temporary restrictions.

## Learn Like Button

Use Learn Mode to teach system where like button is for your platform.

## See Also

- [Node Editor](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Editor)
- [Node Categories Overview](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview)
