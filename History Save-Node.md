# History Save
## Version 1.000
### Author: Arnaud Cassone © Artcraft Visuals

>[CKSW](https://github.com/CraftKontrol/CKSW-Wiki/wiki/) > [Data Nodes](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview#5-data-nodes-6-nodes) > [History Save](https://github.com/CraftKontrol/CKSW-Wiki/wiki/History-Save-Node)

Saves current action to persistent history database for tracking and rate limiting.

The History Save node records engagement actions (likes, follows, comments, shares, views) to CKSW's persistent history database immediately after they occur. This creates an audit trail of all automation activities, enables accurate rate limit enforcement, supports duplicate detection, and provides data for analytics and optimization. Every engagement action should be followed by a History Save node to maintain accurate records.

**How it works:**
1. Receives action details (type, target, success status, metadata)
2. Adds timestamp (current time, UTC)
3. Adds platform information (auto-detected or specified)
4. Writes record to SQLite database
5. Database persists across workflow runs and sessions
6. Returns confirmation of save

**Parameters:**
- **action_type** (dropdown): 'like', 'follow', 'comment', 'share', 'view', 'unfollow', 'unlike', 'profile_visit', 'custom'
- **target** (string): Content URL, user ID, or target identifier (use {clipboard} after Share)
- **success** (boolean): Whether action succeeded (true/false)
- **metadata** (object): Additional data (comment text, error message, quality score, etc.)
- **platform** (dropdown): Override auto-detection: 'tiktok', 'instagram', 'facebook', 'twitter', 'youtube'

**When to use - AFTER EVERY ENGAGEMENT ACTION:**
- After Like node (record like action)
- After Follow node (record follow action)
- After Post Comment node (record comment action)
- After Share node (record share action)
- After any engagement for rate limit tracking
- When tracking workflow progress
- For duplicate prevention systems

**Standard engagement pattern with history:**
```
Like → 
History Save(
  action_type='like',
  target={current_url},
  success=true
) →
Wait(1s)
```

**Complete engagement with history tracking:**
```
Share(target='copy_link') → 
Context Set(variable_name='content_url', value={clipboard}) →

AI Analyze → 
Condition(quality=='high' AND engagement_score >= 8) → 
  
  # Like with history
  Like → 
  History Save(
    action_type='like',
    target={content_url},
    success={like_success},
    metadata={
      quality: {quality},
      category: {category},
      engagement_score: {engagement_score}
    }
  ) →
  Wait(1s) →
  
  # Follow with history
  Follow → 
  History Save(
    action_type='follow',
    target={content_url},
    success={follow_success},
    metadata={
      followers: {creator_followers}
    }
  ) →
  Wait(1s) →
  
  # Comment with history
  AI Comment → Comment → Text Input → Post Comment → 
  History Save(
    action_type='comment',
    target={content_url},
    success={comment_success},
    metadata={
      comment_text: {comment_text},
      diversity_score: {diversity_score}
    }
  )
→ End Condition
```

**Recording failures for debugging:**
```
Like → 
Condition({like_success}==true) → 
  History Save(
    action_type='like',
    target={current_url},
    success=true
  )
→ Else → 
  History Save(
    action_type='like',
    target={current_url},
    success=false,
    metadata={
      error: {error_message},
      page_state: {current_page}
    }
  ) →
  Log('Like failed: {error_message}')
→ End Condition
```

**Tracking content views for analysis:**
```
# Every content viewed, even without engagement
Screenshot → 
Share(target='copy_link') → 
History Save(
  action_type='view',
  target={clipboard},
  success=true,
  metadata={
    duration: {time_spent_viewing}
  }
) →

# Later analyze view-to-engagement ratio
[Compare view count vs engagement count]
```

**Rich metadata for machine learning:**
```
Screenshot → AI Analyze → Image Caption → 
Condition(should_engage==true) → 
  Like → 
  History Save(
    action_type='like',
    target={content_url},
    success=true,
    metadata={
      quality: {quality},
      category: {category},
      engagement_score: {engagement_score},
      virality_potential: {virality_potential},
      sentiment: {sentiment},
      has_text: {has_text},
      image_description: {image_description},
      timestamp_hour: {current_hour},
      timestamp_day_of_week: {current_day}
    }
  )
→ End Condition

# This rich data enables sophisticated pattern analysis:
# - What content quality gets liked most?
# - Which categories perform best?
# - What times of day yield best engagement?
# - Which visual features correlate with success?
```

**Custom action types for specific tracking:**
```
# Track profile visits
Open Profile → 
History Save(
  action_type='profile_visit',
  target={creator_username},
  success=true,
  metadata={
    followers: {followers},
    bio: {bio_text}
  }
) →

# Track URL collection
Share(target='copy_link') → 
History Save(
  action_type='url_collected',
  target={clipboard},
  success=true,
  metadata={
    collection_purpose: 'viral_content_research'
  }
)
```

**Platform-specific tracking:**
```
Page Detect → 

Condition(platform=='tiktok') → 
  Like → 
  History Save(
    action_type='like',
    target={url},
    success=true,
    platform='tiktok'
  )
→ Else If(platform=='instagram') → 
  Like → 
  History Save(
    action_type='like',
    target={url},
    success=true,
    platform='instagram'
  )
→ End Condition
```

**Workflow progress tracking:**
```
Context Set(variable_name='workflow_start', value={timestamp}) →

Loop(100) →
  [Engagement actions...] →
  
  # Track progress
  History Save(
    action_type='workflow_progress',
    target='batch_engagement_v2',
    success=true,
    metadata={
      iteration: {loop_index},
      workflow_id: {workflow_start}
    }
  )
→ Loop End
```

**Rate limit self-enforcement:**
```
# Before action
History Load(time_range='last_hour', action_types=['comment'], aggregate=true) →
Condition(comment_count < 10) → 
  
  # Action allowed
  Comment → Text Input → Post Comment → 
  History Save(
    action_type='comment',
    target={url},
    success=true
  ) →
  
  # Check if at limit now
  Condition(comment_count + 1 >= 10) → 
    Log('Hourly comment limit reached - pausing comments') →
    Context Set(variable_name='comments_paused', value=true)
  → End Condition
  
→ Else → 
  Log('Comment limit reached - skipping')
→ End Condition
```

**Error tracking for troubleshooting:**
```
UI Dump → 
Condition({ui_dump_success}==false) → 
  History Save(
    action_type='error',
    target='ui_dump_failure',
    success=false,
    metadata={
      error_type: 'ui_dump_empty',
      page: {current_page},
      video_playing: {video_state},
      timestamp: {current_time}
    }
  ) →
  Log('UI Dump failed - troubleshooting needed')
→ End Condition
```

**Best practices:** ALWAYS save history after engagement actions (non-negotiable for rate limiting), include target URL or identifier (enables duplicate detection), set success status accurately (track failure patterns), use metadata for rich context (supports advanced analysis), save immediately after action (don't batch at workflow end - interruptions lose data), use consistent action_type names (easier querying), include error details in metadata when success=false, save workflow progress milestones for resumption capability, combine with History Load for complete rate limit system, use platform parameter when auto-detection unreliable, save even failed actions (important for debugging and shadowban detection).

## Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `action_type` | String | `` | Action type |
| `result` | String | `success` | success/failure |


## Input Ports

| Port | Type | Description |
|------|------|-------------|
| Execute In | Execute | Receives execution flow |
| metadata | Data | Additional data to store (JSON) |


## Output Ports

| Port | Type | Description |
|------|------|-------------|
| Execute Out | Execute | Continues after saving |


## Usage Examples

### Example 1: Save Custom Action

Record custom workflow action.

**Workflow:**
```
[custom action] → History Save(action_type='custom_action', result='success')
```



## Auto-Saved Actions

These actions automatically save to history:
- Like, Follow, Comment
- All Social Actions

Manual save only needed for custom actions.

## See Also

- [Node Editor](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Editor)
- [Node Categories Overview](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview)
