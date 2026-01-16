# Context Set
## Version 1.000
### Author: Arnaud Cassone © Artcraft Visuals

>[CKSW](https://github.com/CraftKontrol/CKSW-Wiki/wiki/) > [Data Nodes](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview#5-data-nodes-6-nodes) > [Context Set](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Context-Set-Node)

Stores data in workflow context for later retrieval or cross-node communication.

The Context Set node is CKSW's primary data storage mechanism for workflows. It allows you to save any data - text, numbers, URLs, extracted information, analysis results - into named variables that persist throughout workflow execution and can be accessed by any other node using Context Get. This enables sophisticated workflows that collect, aggregate, and process data across multiple content items, track state, build collections, and make decisions based on accumulated information.

**How it works:**
1. Receives variable name and value as inputs
2. Stores value in context memory under specified name
3. Supports multiple data types: strings, numbers, booleans, arrays, objects
4. Values persist until workflow ends or explicitly cleared
5. Supports variable operations: set, append, increment, merge
6. Returns success status

**Parameters:**
- **variable_name** (string): Name to store value under (e.g., 'follower_count', 'url_list', 'total_likes')
- **value** (any): Data to store (can be from other nodes: {quality}, {url}, {caption}, etc.)
- **operation** (dropdown): 'set' (replace), 'append' (add to array), 'increment' (add to number), 'merge' (combine objects)
- **persist** (boolean): Keep value after workflow ends (saved to file, default: false)

**When to use:**
- Storing extracted data for later processing
- Building collections (URLs, hashtags, user IDs)
- Tracking counters (likes given, comments posted, content analyzed)
- Passing data between distant nodes
- Accumulating aggregate data across loop iterations
- Maintaining workflow state
- Cross-workflow data sharing (with persist=true)

**Basic storage pattern:**
```
Social Extract('followers') → 
Context Set(
  variable_name='creator_followers',
  value={followers},
  operation='set'
)

# Later in workflow:
Context Get('creator_followers') → 
Condition(creator_followers > 10000) → Follow
```

**Building URL collection:**
```
Loop(50) →
  Screenshot → AI Analyze → 
  Condition(quality=='high' AND virality_score >= 9) → 
    Share(target='copy_link') → 
    Context Set(
      variable_name='viral_urls',
      value={clipboard},
      operation='append'
    )
  → End Condition →
  Scroll Down
→ Loop End →
Context Get('viral_urls') → 
Log('Collected {count} viral content URLs: {viral_urls}')
```

**Tracking engagement counters:**
```
Context Set(variable_name='likes_today', value=0, operation='set') →
Context Set(variable_name='comments_today', value=0, operation='set') →
Context Set(variable_name='follows_today', value=0, operation='set') →

Loop(100) →
  [content analysis] →
  Condition(should_like==true) → 
    Like → 
    Context Set(variable_name='likes_today', value=1, operation='increment')
  → End Condition →
  Condition(should_comment==true) → 
    Comment → [...] → Post Comment → 
    Context Set(variable_name='comments_today', value=1, operation='increment')
  → End Condition →
  
  # Check rate limits
  Context Get('likes_today', 'comments_today') →
  Condition(likes_today >= 30 OR comments_today >= 10) → 
    Log('Rate limit reached - stopping') → Break
  → End Condition
→ Loop End
```

**Hashtag frequency analysis:**
```
Context Set(variable_name='hashtag_counts', value={}, operation='set') →

Loop(100) →
  Open Description → Screenshot → OCR → Tags Finder → 
  Context Get('hashtag_counts') →
  
  # For each found hashtag, increment its count
  [Loop through {tags}] →
    Context Set(
      variable_name='hashtag_counts.{tag}',
      value=1,
      operation='increment'
    )
  → End Loop →
  
  Scroll Down
→ Loop End →

Context Get('hashtag_counts') → 
Log('Top hashtags: {sorted_hashtag_counts}')
```

**Multi-step data aggregation:**
```
# Initialize aggregate object
Context Set(
  variable_name='content_stats',
  value={
    total_analyzed: 0,
    high_quality: 0,
    categories: {},
    avg_engagement: 0
  },
  operation='set'
) →

Loop(50) →
  Screenshot → AI Analyze → 
  
  Context Get('content_stats') →
  
  # Update counters
  Context Set(variable_name='content_stats.total_analyzed', value=1, operation='increment') →
  
  Condition(quality=='high') →
    Context Set(variable_name='content_stats.high_quality', value=1, operation='increment')
  → End Condition →
  
  # Track category distribution
  Context Set(
    variable_name='content_stats.categories.{category}',
    value=1,
    operation='increment'
  ) →
  
  Scroll Down
→ Loop End →

Context Get('content_stats') →
Log('Analysis complete: {content_stats}')
```

**Passing complex data between workflow sections:**
```
# Section 1: Profile analysis
Open Profile → 
Social Extract('followers', 'posts', 'bio') → 
Screenshot → OCR → Text Extract(bio_text={text}) →
Context Set(
  variable_name='profile_data',
  value={
    followers: {followers},
    posts: {posts},
    bio: {bio_text},
    timestamp: {current_time}
  },
  operation='set'
) →
[Navigate back] →

# Section 2: Content analysis
Loop(10) →
  [Analyze posts...] →
  Context Set(
    variable_name='profile_data.content_quality',
    value={quality_scores},
    operation='append'
  )
→ Loop End →

# Section 3: Decision making
Context Get('profile_data') →
AI Decision(
  criteria='Should I follow based on profile data?',
  context_variables=['profile_data']
) → Follow
```

**Persistent storage across workflow runs:**
```
Context Set(
  variable_name='total_lifetime_likes',
  value=0,
  operation='set',
  persist=true
) →

# Each workflow run increments
[Workflow execution...] →
Context Get('total_lifetime_likes') →
Context Set(
  variable_name='total_lifetime_likes',
  value={likes_this_run},
  operation='increment',
  persist=true
) →
Log('Total lifetime likes: {total_lifetime_likes}')
```

**Operations explained:**
- **set**: Replaces any existing value completely (default)
- **append**: Adds value to existing array (creates array if doesn't exist)
- **increment**: Adds numeric value to existing number (starts at 0 if doesn't exist)
- **merge**: Combines objects, adding/updating keys without removing existing ones

**Data types support:**
- **Strings**: Text, URLs, captions, usernames
- **Numbers**: Counts, scores, timestamps, IDs
- **Booleans**: Flags, states, conditions
- **Arrays**: Lists of URLs, hashtags, user IDs, quality scores
- **Objects**: Complex structured data with multiple fields

**Best practices:** Use descriptive variable names (follower_count not fc), initialize counters to 0 before incrementing, use append operation for building lists, use dot notation for nested object properties (stats.total, stats.categories.dance), clear or reset variables at workflow start if needed, use persist=true only for data that needs to survive workflow restarts, combine with Context Get to read and update values, use Context in combination with Log nodes for debugging, track rate limit counters to avoid platform restrictions, store timestamps with important data for analysis.

## Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `key` | String | `` | Variable name |
| `value` | String | `` | Value to store (can be dynamic from input) |


## Input Ports

| Port | Type | Description |
|------|------|-------------|
| Execute In | Execute | Receives execution flow |
| value | Data | Dynamic value to store |


## Output Ports

| Port | Type | Description |
|------|------|-------------|
| Execute Out | Execute | Continues after setting value |


## Usage Examples

### Example 1: Store Counter

Initialize loop counter.

**Workflow:**
```
Context Set(key='counter', value='0') → Loop → Context Get('counter') → [actions]
```

### Example 2: Store Analysis Result

Save category for later use.

**Workflow:**
```
AI Analyze → Context Set(key='category') ← category
```



## Variable Scope

Context variables are available to all nodes in current workflow execution. Cleared when workflow ends.

## See Also

- [Node Editor](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Editor)
- [Node Categories Overview](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview)
