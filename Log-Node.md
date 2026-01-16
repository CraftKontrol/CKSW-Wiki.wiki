# Log
## Version 1.000
### Author: Arnaud Cassone © Artcraft Visuals

>[CKSW](https://github.com/CraftKontrol/CKSW-Wiki/wiki/) > [Data Nodes](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview#5-data-nodes-6-nodes) > [Log](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Log-Node)

Outputs messages to the workflow log for debugging and monitoring.

The Log node writes custom messages to CKSW's execution log, displaying real-time information about workflow progress, variable values, decision points, errors, and analysis results. Logging is essential for debugging workflows, monitoring automation performance, tracking data collection, and understanding why specific decisions were made. Logs appear in the Node Editor's log panel and can be saved to files for later analysis.

**How it works:**
1. Receives message template with variable placeholders
2. Resolves all variables to their current values
3. Constructs final message string
4. Writes to log with timestamp and log level
5. Optionally writes to file or external logging system
6. Continues execution

**Parameters:**
- **message** (string): Log message with variable placeholders like {variable_name}
- **level** (dropdown): 'info' (default), 'debug', 'warning', 'error', 'success'
- **include_timestamp** (boolean): Prepend timestamp (default: true)
- **save_to_file** (boolean): Append to log file (default: false)
- **file_path** (string): Custom log file path if save_to_file=true

**When to use:**
- Debugging workflow logic and decisions
- Monitoring real-time workflow progress
- Tracking variable values at specific points
- Recording analysis results
- Documenting errors and failures
- Generating audit trails
- Performance monitoring and optimization

**Basic logging pattern:**
```
AI Analyze → 
Log(
  message='Content analysis: Quality={quality}, Category={category}, Score={engagement_score}',
  level='info'
) →
Condition(quality=='high') → 
  Log(message='High quality detected - engaging', level='success') →
  Like + Comment
→ Else → 
  Log(message='Quality below threshold - skipping', level='debug')
→ End Condition
```

**Debugging workflow decisions:**
```
Context Get(variable_names=['likes_count', 'comments_count', 'follows_count']) →
Log(
  message='Rate limit check: Likes={likes_count}/30, Comments={comments_count}/10, Follows={follows_count}/20',
  level='debug'
) →

Condition(likes_count >= 30) → 
  Log(message='⚠️ Like limit reached! Stopping engagement.', level='warning') →
  Exit
→ End Condition
```

**Tracking loop progress:**
```
Loop(100) →
  Condition(loop_index % 10 == 0) → 
    Log(message='Progress: {loop_index}/100 items processed', level='info')
  → End Condition →
  
  [Content processing...] →
  
  Scroll Down
→ Loop End →
Log(message='✅ Loop completed: 100 items processed', level='success')
```

**Detailed AI analysis logging:**
```
Screenshot → Image Caption → AI Analyze → 
Log(
  message='AI Analysis Results:
    Quality: {quality}
    Category: {category}
    Engagement Score: {engagement_score}/10
    Virality Potential: {virality_potential}/10
    Sentiment: {sentiment}
    Is Advertisement: {is_advertisement}
    Is Original: {is_original}
    Topics: {topics}',
  level='info'
)
```

**Error tracking with context:**
```
UI Dump → 
Condition({ui_dump_success}==false) → 
  Log(
    message='❌ ERROR: UI Dump failed
      Page: {current_page}
      Video State: {video_playing}
      Previous Action: {last_action}
      Timestamp: {current_time}',
    level='error'
  ) →
  
  # Attempt recovery
  Pause Video → Wait(0.5s) → UI Dump → 
  Condition({ui_dump_success}==true) → 
    Log(message='✅ UI Dump recovered after pause', level='success')
  → Else → 
    Log(message='❌ UI Dump still failing - critical error', level='error') →
    Exit
  → End Condition
→ End Condition
```

**Data collection logging to file:**
```
Share(target='copy_link') → 
AI Analyze → 
Log(
  message='{clipboard},{quality},{category},{engagement_score},{virality_potential}',
  level='info',
  save_to_file=true,
  file_path='D:/data/viral_content.csv'
)

# Creates CSV file: url,quality,category,score,virality
# https://tiktok.com/...,high,dance,9,8
```

**Multi-level logging strategy:**
```
# DEBUG level for detailed tracking (development)
Log(message='Entering content analysis phase', level='debug') →
Screenshot → 
Log(message='Screenshot captured: {screenshot_path}', level='debug') →

# INFO level for normal progress (production)
AI Analyze → 
Log(message='Analysis complete: {quality} quality, {category}', level='info') →

# WARNING level for concerning patterns
Condition(engagement_score < 3) → 
  Log(message='⚠️ Very low engagement score detected: {engagement_score}', level='warning')
→ End Condition →

# ERROR level for failures
Condition({analysis_failed}==true) → 
  Log(message='❌ AI Analysis failed: {error_message}', level='error')
→ End Condition →

# SUCCESS level for achievements
Condition(quality=='high' AND virality_potential >= 9) → 
  Log(message='✅ Found viral potential content!', level='success')
→ End Condition
```

**Performance monitoring:**
```
Context Set(variable_name='start_time', value={current_timestamp}) →

Loop(50) →
  [Engagement workflow...]
→ Loop End →

Context Get(variable_names=['start_time']) →
Context Set(variable_name='end_time', value={current_timestamp}) →
Context Set(variable_name='duration', value={end_time - start_time}) →

Log(
  message='Performance Report:
    Duration: {duration} seconds
    Items Processed: 50
    Items per Second: {50 / duration}
    Total Likes: {likes_count}
    Total Follows: {follows_count}
    Success Rate: {success_rate}%',
  level='info'
)
```

**Conditional verbose logging:**
```
Context Get(variable_names=['debug_mode']) →

Condition(debug_mode==true) → 
  Log(message='[DEBUG] Detailed state: {all_variables}', level='debug') →
  Log(message='[DEBUG] Current page: {page_state}', level='debug') →
  Log(message='[DEBUG] Context: {context_snapshot}', level='debug')
→ Else → 
  Log(message='Normal execution', level='info')
→ End Condition
```

**Audit trail logging:**
```
History Load(time_range='last_24_hours', aggregate=true) →
Log(
  message='Daily Audit Report - {current_date}:
    Total Actions: {total_count}
    Likes: {like_count}
    Follows: {follow_count}
    Comments: {comment_count}
    Success Rate: {success_rate * 100}%
    Platform: {platform}
    Account: {account_name}',
  level='info',
  save_to_file=true,
  file_path='D:/logs/daily_audit.log'
)
```

**Real-time decision logging:**
```
AI Decision(
  decision_criteria='Should I follow this creator?',
  explain=true
) → 

Log(
  message='AI Decision: {decision_result}
    Reasoning: {decision_reasoning}
    Confidence: {decision_confidence}
    Factors Considered: {decision_factors}',
  level='info'
) →

Condition({decision_result}==true) → 
  Log(message='Decision: FOLLOW - executing action', level='success') →
  Follow
→ Else → 
  Log(message='Decision: SKIP - moving to next content', level='info')
→ End Condition
```

**Collection summary logging:**
```
Context Get(variable_names=['viral_urls', 'hashtag_counts', 'creator_list']) →

Log(
  message='Collection Summary:
    Viral Content URLs: {viral_urls.length}
    Unique Hashtags: {hashtag_counts.keys.length}
    Top 5 Hashtags: {top_5_hashtags}
    Creators Discovered: {creator_list.length}
    Collection Quality Score: {avg_quality}',
  level='success',
  save_to_file=true
)
```

**Structured JSON logging for external systems:**
```
AI Analyze → Social Extract → 
Log(
  message='{
    "timestamp": "{current_time}",
    "content_url": "{content_url}",
    "quality": "{quality}",
    "category": "{category}",
    "engagement_score": {engagement_score},
    "creator_followers": {followers},
    "action_taken": "{action}"
  }',
  level='info',
  save_to_file=true,
  file_path='D:/logs/structured.jsonl'
)

# Creates newline-delimited JSON for easy parsing
```

**Log levels explained:**
- **debug**: Detailed technical information for troubleshooting (verbose, only during development)
- **info**: Normal workflow progress and status updates (standard operational logging)
- **warning**: Concerning situations that don't stop execution but need attention (approaching limits, low success rates)
- **error**: Failures and critical issues that prevent actions (API failures, element not found, rate limit exceeded)
- **success**: Achievements and milestones (high-quality content found, goals reached, workflows completed)

**Best practices:** Use descriptive messages that explain what's happening and why, include relevant variable values with {variable_name} syntax, use appropriate log levels (don't overuse 'error' for non-critical issues), log decision points to understand workflow logic, log at loop milestones (every 10th iteration) not every iteration (too verbose), save important data to files for persistent records, include context in error messages (what was happening when error occurred), use structured formats (CSV, JSON) when logging data for analysis, add emoji for quick visual scanning (✅ ❌ ⚠️), combine with Context Get to show comprehensive state, use debug level during development, info/warning/error in production.

## Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `message` | String | `` | Message to log |
| `level` | Dropdown | `INFO` | Log level (DEBUG/INFO/WARNING/ERROR) |


## Input Ports

| Port | Type | Description |
|------|------|-------------|
| Execute In | Execute | Receives execution flow |
| value | Data | Dynamic value to include in message |


## Output Ports

| Port | Type | Description |
|------|------|-------------|
| Execute Out | Execute | Continues after logging |


## Usage Examples

### Example 1: Debug Output

Log variable values.

**Workflow:**
```
AI Analyze → Log(message='Category: {category}, Quality: {quality}')
```

### Example 2: Error Logging

Log errors with WARNING level.

**Workflow:**
```
[action] → Condition(success==false) → Log(level='WARNING', message='Action failed')
```



## Variable Interpolation

Use `{variable_name}` in message to insert context values:
```
Log('Loop iteration: {loop_index}')
```

## See Also

- [Node Editor](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Editor)
- [Node Categories Overview](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview)
