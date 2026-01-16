# Context Get
## Version 1.000
### Author: Arnaud Cassone © Artcraft Visuals

>[CKSW](https://github.com/CraftKontrol/CKSW-Wiki/wiki/) > [Data Nodes](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview#5-data-nodes-6-nodes) > [Context Get](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Context-Get-Node)

Retrieves previously stored data from workflow context.

The Context Get node reads data that was previously stored using Context Set nodes, making that data available for use in the current node and all downstream nodes. This is essential for accessing collected information, reading counters, checking accumulated state, and making decisions based on data gathered earlier in the workflow. Context Get enables complex multi-step workflows that build upon previously gathered information.

**How it works:**
1. Receives one or more variable names to retrieve
2. Looks up each variable in context memory
3. Returns values as output variables for use in subsequent nodes
4. Supports retrieving multiple variables simultaneously
5. Returns default values if variable doesn't exist (prevents errors)
6. Values remain available to all downstream nodes as {variable_name}

**Parameters:**
- **variable_names** (array): One or more variable names to retrieve
- **default_values** (object): Default values if variable doesn't exist (optional)
- **required** (boolean): Fail if variable not found (default: false, returns null instead)

**When to use:**
- Accessing data stored earlier in workflow
- Reading counters and state variables
- Retrieving collected lists (URLs, hashtags, IDs)
- Checking rate limit counters before actions
- Using accumulated data in decisions
- Passing data to AI nodes for context
- Reading persistent data from previous workflow runs

**Basic retrieval pattern:**
```
# Earlier in workflow:
Social Extract('followers') → 
Context Set(variable_name='follower_count', value={followers}) →

# Later in workflow:
Context Get(variable_names=['follower_count']) →
Condition(follower_count > 10000) → 
  Follow
→ Else → 
  Skip
```

**Rate limit checking pattern:**
```
# Initialize at workflow start
Context Set(variable_name='likes_count', value=0) →

# In engagement loop
Loop(100) →
  Context Get(variable_names=['likes_count']) →
  Condition(likes_count < 30) → 
    [AI analysis...] →
    Condition(should_like==true) → 
      Like → 
      Context Set(variable_name='likes_count', value=1, operation='increment')
    → End Condition
  → Else → 
    Log('Like limit reached (30/hour)') → 
    Break
  → End Condition →
  Scroll Down
→ Loop End
```

**Retrieving multiple variables:**
```
Context Get(
  variable_names=['follower_count', 'posts_count', 'bio_text', 'content_quality_avg']
) →

AI Decision(
  criteria='Should I follow this creator?',
  context_variables=['follower_count', 'posts_count', 'bio_text', 'content_quality_avg']
) → Follow
```

**Using collected data for analysis:**
```
# After collection loop
Context Get(variable_names=['viral_urls']) →
Log('Found {count} viral content URLs') →

# Process each collected URL
[Loop through viral_urls] →
  Log('Processing: {url}') →
  [Take action with URL]
→ End Loop
```

**Accessing nested object data:**
```
# Stored complex object
Context Set(
  variable_name='profile_stats',
  value={
    followers: 15000,
    engagement_rate: 0.08,
    categories: ['dance', 'music'],
    quality_scores: [9, 8, 10, 9]
  }
) →

# Later retrieve and use
Context Get(variable_names=['profile_stats']) →
Condition(
  profile_stats.followers > 10000 AND 
  profile_stats.engagement_rate > 0.05 AND
  'dance' IN profile_stats.categories
) → 
  Full engagement strategy
```

**Default values for safety:**
```
Context Get(
  variable_names=['likes_today', 'comments_today'],
  default_values={
    likes_today: 0,
    comments_today: 0
  }
) →

# Even if not set yet, defaults prevent errors
Condition(likes_today < 30 AND comments_today < 10) → 
  Continue engagement
```

**Persistent data retrieval:**
```
# At workflow start, get data from previous runs
Context Get(
  variable_names=['total_lifetime_likes', 'total_lifetime_follows', 'last_run_date'],
  default_values={
    total_lifetime_likes: 0,
    total_lifetime_follows: 0,
    last_run_date: 'never'
  }
) →

Log('Previous totals - Likes: {total_lifetime_likes}, Follows: {total_lifetime_follows}') →
Log('Last run: {last_run_date}')
```

**Array operations with retrieved data:**
```
Context Get(variable_names=['collected_hashtags']) →

# Use collected hashtags
Condition({collected_hashtags} CONTAINS '#dance') → 
  Log('Dance content detected in collection')
→ End Condition →

# Get array length
Log('Total hashtags collected: {collected_hashtags.length}')
```

**Conditional retrieval:**
```
Context Get(variable_names=['engagement_mode']) →

Condition(engagement_mode=='aggressive') → 
  [High engagement thresholds]
→ Else If(engagement_mode=='moderate') → 
  [Medium engagement thresholds]
→ Else → 
  [Conservative engagement thresholds]
→ End Condition
```

**Using context in AI prompts:**
```
Context Get(variable_names=['niche_keywords', 'target_audience', 'brand_voice']) →

AI Comment(
  tone={brand_voice},
  custom_instruction='Focus on {niche_keywords}. Target audience: {target_audience}'
)
```

**Workflow state management:**
```
# Save state before long operation
Context Set(variable_name='current_position', value={scroll_count}) →
Context Set(variable_name='processed_urls', value={url_list}) →

# If workflow fails and restarts
Context Get(variable_names=['current_position', 'processed_urls']) →
Condition(current_position > 0) → 
  Log('Resuming from position {current_position}') →
  [Skip already processed content]
→ Else → 
  Log('Starting fresh workflow')
→ End Condition
```

**Error handling with required flag:**
```
Context Get(
  variable_names=['critical_config'],
  required=true
) →
# If critical_config doesn't exist, workflow stops with error
# Use for essential configuration that must be set
```

**Statistics aggregation:**
```
# After data collection
Context Get(variable_names=['content_stats']) →

Log('Analysis Results:')
Log('Total analyzed: {content_stats.total_analyzed}')
Log('High quality: {content_stats.high_quality}')
Log('Quality rate: {content_stats.high_quality / content_stats.total_analyzed * 100}%')
Log('Category distribution: {content_stats.categories}')
```

**Best practices:** Always use Context Get before using stored variables, provide default values for safety (prevents null errors), retrieve multiple related variables together (fewer node calls), check if critical variables exist before complex operations, use descriptive variable names matching Context Set, combine with Condition nodes for conditional logic, use with Log nodes for debugging context state, retrieve persistent data at workflow start, clear context at beginning if starting fresh, use required=true only for truly critical data that must exist.

## Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `key` | String | `` | Variable name to retrieve |


## Input Ports

| Port | Type | Description |
|------|------|-------------|
| Execute In | Execute | Receives execution flow |


## Output Ports

| Port | Type | Description |
|------|------|-------------|
| Execute Out | Execute | Continues after getting value |
| value | Data | Retrieved value |


## Usage Examples

### Example 1: Access Stored Value

Retrieve category from context.

**Workflow:**
```
Context Get(key='category') → Condition(value == 'dance_music')
```



## Special Variables

- `{loop_index}`: Current loop iteration (0-based)
- `{workflow_id}`: Unique workflow execution ID
- `{timestamp}`: Current timestamp

## See Also

- [Node Editor](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Editor)
- [Node Categories Overview](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview)
