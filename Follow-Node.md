# Follow
## Version 1.000
### Author: Arnaud Cassone © Artcraft Visuals

>[CKSW](https://github.com/CraftKontrol/CKSW-Wiki/wiki/) > [Social Actions](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview#3-social-actions-9-nodes) > [Follow](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Follow-Node)

Follows the creator of the current content.

The Follow node locates and taps the follow button for the currently displayed content's creator. This is a powerful engagement action that builds your following list, increases your visibility with creators, and can trigger reciprocal follows. Follow actions are among the most heavily rate-limited by social platforms and should be used strategically with quality filtering to avoid spam detection and shadowbans.

**How it works:**
1. Loads 'follow_button' learned element from database
2. Performs UI dump of current screen hierarchy
3. Searches for follow button using fallback strategies:
   - Resource ID match (platform-specific)
   - Content description ("Follow", "Subscribe")
   - Button text matching
   - Visual position (typically top-right area)
4. Calculates tap position with random offset
5. Executes tap on follow button
6. Optionally verifies button state changed to "Following"
7. Records follow action to history with timestamp
8. Returns success status

**Rate limiting - EXTREMELY STRICT:** Following has the strictest rate limits of all social actions. TikTok: approximately 20 follows per hour, 100 follows per day maximum. Instagram: 200 follows per day absolute maximum, with hourly burst limits around 20-30. Following too aggressively is the fastest way to trigger anti-spam measures, temporary action blocks (hours to days), or permanent shadowbans where your account engagement becomes invisible to the community.

**Strategic following principles:** Quality over quantity is essential. Following thousands of random accounts appears spammy and damages your account reputation. Instead, use AI analysis to follow high-quality creators in your niche:
```
Screenshot → Image Caption → AI Analyze(quality, engagement, niche_relevance) → 
Condition(quality=='high' AND engagement_score >= 9 AND category=='your_target_niche' AND verified==true) → 
Open Profile → Social Extract('followers') → 
Condition(followers >= 5000 AND followers <= 500000) → 
Follow → Wait(5s)
```

**When to use:**
- Following quality creators in your specific niche
- Building network with highly engaging accounts
- Reciprocal following strategies (they followed you first)
- Community growth automation with strict filtering
- Networking with verified or influential creators

**Follow ratio management:** Platforms monitor your following/followers ratio. If you follow 1000 people but only have 100 followers, you appear spammy. Maintain healthy ratio by: following selectively (not everyone), periodically unfollowing inactive accounts, growing your own content quality to gain organic followers, limiting daily follows to 20-50 maximum.

**Best practices:** Extremely selective following based on multiple quality criteria, ALWAYS use Condition nodes for multi-factor filtering, respect rate limits strictly (never exceed daily maximums), monitor follow ratio weekly, unfollow inactive accounts periodically (manual or scheduled workflow), add longer waits between follows (3-5 seconds minimum, randomized), verify follow button state change, track follow history to avoid re-following, combine with profile analysis (follower count, bio, content quality).

## Parameters

*No parameters*

## Input Ports

| Port | Type | Description |
|------|------|-------------|
| Execute In | Execute | Receives execution flow |


## Output Ports

| Port | Type | Description |
|------|------|-------------|
| Execute Out | Execute | Continues after follow |
| success | Data | True if follow successful |


## Usage Examples

### Example 1: Follow High-Quality Creators

Follow if content is excellent.

**Workflow:**
```
AI Analyze → Condition(quality=='high' AND engagement_score>=9) → TRUE: Follow
```



## Rate Limiting

- 20 follows/hour
- 100 follows/day

Following too many too quickly triggers anti-spam.

## See Also

- [Node Editor](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Editor)
- [Node Categories Overview](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview)
