# History Load
## Version 1.000
### Author: Arnaud Cassone © Artcraft Visuals

>[CKSW](https://github.com/CraftKontrol/CKSW-Wiki/wiki/) > [Data Nodes](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview#5-data-nodes-6-nodes) > [History Load](https://github.com/CraftKontrol/CKSW-Wiki/wiki/History-Load-Node)

Loads historical action data for rate limiting and pattern analysis.

The History Load node retrieves records of past engagement actions (likes, follows, comments, etc.) from CKSW's persistent history database. This data is essential for enforcing platform rate limits, analyzing engagement patterns over time, avoiding duplicate actions, and making informed decisions based on past behavior. History data persists across workflow runs and includes timestamps, action types, content URLs, and success status.

**How it works:**
1. Connects to history database (SQLite file in CKSW directory)
2. Queries records based on specified filters (time range, action type, platform)
3. Returns action history as array of records
4. Each record includes: timestamp, action_type, target, success, metadata
5. Makes data available for analysis and decision making
6. Supports filtering and aggregation

**Parameters:**
- **time_range** (dropdown): 'last_hour', 'last_24_hours', 'last_7_days', 'last_30_days', 'all_time', 'custom'
- **custom_start** (datetime): Start time for custom range (ISO format)
- **custom_end** (datetime): End time for custom range (ISO format)
- **action_types** (array): Filter by action types: ['like', 'follow', 'comment', 'share', 'view']
- **platform** (dropdown): Filter by platform: 'all', 'tiktok', 'instagram', 'facebook', 'twitter', 'youtube'
- **limit** (number): Maximum records to return (default: 1000)
- **aggregate** (boolean): Return aggregated counts instead of individual records (default: false)

**Output variables:**
- **{history_records}**: Array of history records (if aggregate=false)
- **{total_count}**: Total number of actions in time range
- **{like_count}**: Number of likes
- **{follow_count}**: Number of follows
- **{comment_count}**: Number of comments
- **{success_rate}**: Percentage of successful actions (0-1)

**When to use:**
- Enforcing rate limits before engagement
- Checking if already interacted with content
- Analyzing engagement patterns over time
- Resuming interrupted workflows (skip processed content)
- Generating engagement reports
- Optimizing engagement timing based on success rates
- Preventing duplicate actions

**Rate limiting pattern - CRITICAL:**
```
History Load(
  time_range='last_hour',
  action_types=['like'],
  platform='tiktok',
  aggregate=true
) →

Condition(like_count >= 30) → 
  Log('TikTok hourly like limit reached (30/hour)') → 
  Wait(3600) → [or] → Exit
→ Else → 
  Log('Likes this hour: {like_count}/30 - continuing') →
  [Proceed with engagement workflow]
→ End Condition
```

**Multi-action rate limit checking:**
```
History Load(
  time_range='last_24_hours',
  action_types=['like', 'follow', 'comment'],
  platform='instagram',
  aggregate=true
) →

Log('24h Instagram activity:') →
Log('Likes: {like_count}/400') →
Log('Follows: {follow_count}/200') →
Log('Comments: {comment_count}/50') →

Condition(
  like_count >= 400 OR 
  follow_count >= 200 OR 
  comment_count >= 50
) → 
  Log('Daily limit reached - stopping') → 
  Exit
→ Else → 
  Context Set(variable_name='likes_remaining', value={400 - like_count}) →
  Context Set(variable_name='follows_remaining', value={200 - follow_count}) →
  Context Set(variable_name='comments_remaining', value={50 - comment_count}) →
  [Continue with remaining allowance]
→ End Condition
```

**Avoiding duplicate interactions:**
```
Share(target='copy_link') → 
Context Set(variable_name='current_url', value={clipboard}) →

History Load(
  time_range='all_time',
  action_types=['like', 'follow', 'comment'],
  limit=10000
) →

[Check if current_url exists in history_records] →
Condition(current_url IN history_records.target) → 
  Log('Already engaged with this content - skipping') → 
  Scroll Down
→ Else → 
  Log('New content - proceeding with engagement') →
  Like + Comment
→ End Condition
```

**Success rate analysis:**
```
History Load(
  time_range='last_7_days',
  action_types=['like', 'follow', 'comment'],
  aggregate=false
) →

# Calculate success rates by action type
[Group records by action_type and calculate success percentage] →

Log('7-day success rates:') →
Log('Likes: {like_success_rate}%') →
Log('Follows: {follow_success_rate}%') →
Log('Comments: {comment_success_rate}%') →

Condition(comment_success_rate < 0.5) → 
  Log('WARNING: Low comment success rate - possible shadowban') →
  [Reduce commenting frequency]
→ End Condition
```

**Time-based engagement optimization:**
```
History Load(
  time_range='last_30_days',
  aggregate=false
) →

# Analyze which hours have highest success rates
[Group by hour of day, calculate success rates] →

Context Set(variable_name='best_hours', value={top_3_hours}) →
Log('Best engagement hours: {best_hours}') →

Context Get(variable_name='current_hour') →
Condition(current_hour IN best_hours) → 
  Log('Prime engagement time - using aggressive strategy') →
  [Higher engagement thresholds]
→ Else → 
  Log('Off-peak time - using conservative strategy') →
  [Lower engagement thresholds]
→ End Condition
```

**Workflow resumption after interruption:**
```
# At workflow start
History Load(
  time_range='last_24_hours',
  action_types=['like'],
  limit=1000
) →

# Get URLs of already-processed content
Context Set(variable_name='processed_urls', value={history_records.target}) →

# In main loop
Loop(100) →
  Share(target='copy_link') →
  Context Get(variable_names=['processed_urls']) →
  
  Condition({clipboard} IN processed_urls) → 
    Log('Already processed - skipping') → 
    Scroll Down → Continue
  → End Condition →
  
  [Proceed with normal engagement logic]
→ Loop End
```

**Weekly engagement report:**
```
History Load(
  time_range='last_7_days',
  aggregate=false
) →

# Generate comprehensive report
Log('=== 7-Day Engagement Report ===') →
Log('Total actions: {total_count}') →
Log('Likes: {like_count}') →
Log('Follows: {follow_count}') →
Log('Comments: {comment_count}') →
Log('Shares: {share_count}') →
Log('Success rate: {success_rate * 100}%') →
Log('Daily average: {total_count / 7}') →

# Detailed daily breakdown
[Group by date, show per-day stats] →

# Platform distribution
[Group by platform, show platform breakdown]
```

**Pattern detection for shadowban warning:**
```
History Load(
  time_range='last_24_hours',
  action_types=['comment'],
  aggregate=false
) →

# Check for sudden drops in success rate
[Compare last 4 hours success vs previous 20 hours] →

Condition(recent_success_rate < (previous_success_rate * 0.5)) → 
  Log('⚠️ WARNING: Comment success rate dropped significantly') →
  Log('Possible shadowban detected') →
  Log('Pausing commenting for 24 hours') →
  Context Set(variable_name='commenting_paused', value=true, persist=true) →
  Exit
→ End Condition
```

**Custom time range analysis:**
```
History Load(
  time_range='custom',
  custom_start='2026-01-01T00:00:00Z',
  custom_end='2026-01-15T23:59:59Z',
  aggregate=false
) →

Log('Engagement analysis for January 1-15, 2026:') →
[Detailed analysis of first two weeks of month]
```

**Best practices:** Load history at workflow start to check rate limits immediately, use aggregate=true when you only need counts (faster), check for shadowban indicators (sudden success rate drops), store processed URLs to avoid duplicates, combine with Context nodes for cross-workflow state, use time_range='last_hour' for hourly rate limits, use 'last_24_hours' for daily limits, analyze success patterns to optimize timing, respect platform limits (don't try to circumvent detection), generate periodic reports for monitoring account health, implement early-warning system for rate limit approaches (80% of limit), use limit parameter carefully (large queries can be slow).

## Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `action_type` | Dropdown | `all` | Action type filter |
| `limit` | Integer | `50` | Number of actions to load |
| `days` | Integer | `7` | Time range in days |


## Input Ports

| Port | Type | Description |
|------|------|-------------|
| Execute In | Execute | Receives execution flow |


## Output Ports

| Port | Type | Description |
|------|------|-------------|
| Execute Out | Execute | Continues after loading |
| actions | Data | List of action records |
| count | Data | Number of actions loaded |


## Usage Examples

### Example 1: Load Comment History

Get recent comments for diversity check.

**Workflow:**
```
History Load(action_type='comment', limit=20) → [diversity analysis]
```



## Output Format

```python
[
  {\"action\": \"like\", \"timestamp\": \"2025-01-20T14:30\"...},
  ...
]
```

## See Also

- [Node Editor](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Editor)
- [Node Categories Overview](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview)
