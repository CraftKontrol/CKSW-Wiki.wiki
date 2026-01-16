# Social Extract
## Version 1.000
### Author: Arnaud Cassone © Artcraft Visuals

>[CKSW](https://github.com/CraftKontrol/CKSW-Wiki/wiki/) > [UI Detection](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview#6-ui-detection-5-nodes) > [Social Extract](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Social-Extract-Node)

Extracts social media specific data like follower counts, engagement metrics, and profile information.

The Social Extract node specializes in reading and extracting platform-specific social media data that appears on screen - follower counts, like counts, view counts, bio information, verification status, engagement metrics, and other social platform statistics. Unlike generic OCR which just reads text, Social Extract understands social media UI patterns and extracts structured data with proper parsing (converting "1.2M" to 1200000, recognizing verification badges, etc.).

**How it works:**
1. Identifies current platform and page type using Page Detect
2. Performs UI Dump and Screenshot for dual extraction approach
3. Locates platform-specific data elements (follower counts, stats, bio fields)
4. Extracts text using OCR and UI hierarchy reading
5. Parses social media formatted numbers (K, M, B suffixes)
6. Structures data into usable variables
7. Returns typed data (numbers as numbers, booleans as booleans)

**Parameters:**
- **data_fields** (array): Fields to extract - 'followers', 'following', 'posts', 'likes', 'views', 'comments', 'shares', 'bio', 'username', 'display_name', 'verified', 'engagement_rate'
- **parse_numbers** (boolean): Convert "1.2M" to 1200000 (default: true)
- **region** (dropdown): 'auto' (detect), 'profile_header', 'video_stats', 'post_stats', 'custom'
- **custom_region** (bounds): Custom screen region [x, y, width, height]

**Output variables:**
- **{followers}**: Follower count as number
- **{following}**: Following count as number
- **{posts}**: Post/video count as number
- **{likes}**: Like count for content
- **{views}**: View count for content
- **{comments}**: Comment count
- **{shares}**: Share count
- **{bio}**: Bio/description text
- **{username}**: Username/handle
- **{display_name}**: Display name
- **{verified}**: Boolean - verification badge present
- **{engagement_rate}**: Calculated engagement percentage

**When to use:**
- Extracting creator stats before follow decisions
- Reading content engagement metrics
- Collecting profile information
- Calculating engagement rates
- Building creator databases
- Quality assessment based on metrics
- Filtering by follower count thresholds

**Extracting follower count from profile:**
```
Open Profile → Wait(2s) → 
Social Extract(
  data_fields=['followers', 'following', 'posts', 'verified'],
  region='profile_header'
) →

Log('Profile Stats:
  Followers: {followers}
  Following: {following}
  Posts: {posts}
  Verified: {verified}') →

Condition(followers >= 10000 AND followers <= 500000 AND verified==true) → 
  Log('✅ Profile meets criteria - following') →
  Follow
→ Else → 
  Log('Profile does not meet criteria - skipping')
→ End Condition
```

**Calculating engagement rate:**
```
Social Extract(
  data_fields=['followers', 'likes', 'comments', 'shares', 'views']
) →

# Calculate engagement: (likes + comments + shares) / followers * 100
Context Set(
  variable_name='engagement_rate',
  value={(likes + comments + shares) / followers * 100}
) →

Log('Engagement rate: {engagement_rate}%') →

Condition(engagement_rate >= 5.0) → 
  Log('✅ High engagement rate - quality creator') →
  [Proceed with engagement]
→ Else → 
  Log('Low engagement - may be bot followers or inactive audience')
→ End Condition
```

**Content virality detection:**
```
Social Extract(
  data_fields=['views', 'likes', 'comments', 'shares'],
  region='video_stats'
) →

# Calculate virality score
Context Set(
  variable_name='like_rate',
  value={likes / views * 100}
) →
Context Set(
  variable_name='comment_rate',
  value={comments / views * 100}
) →

Log('Video Stats:
  Views: {views}
  Likes: {likes} ({like_rate}%)
  Comments: {comments} ({comment_rate}%)
  Shares: {shares}') →

Condition(views > 100000 AND like_rate > 8 AND comment_rate > 1) → 
  Log('🔥 Viral content detected!') →
  Share(target='copy_link') →
  Context Set(variable_name='viral_urls', value={clipboard}, operation='append')
→ End Condition
```

**Profile quality assessment:**
```
Open Profile → Wait(2s) → 
Social Extract(
  data_fields=['followers', 'following', 'posts', 'verified', 'bio']
) →

# Calculate follower/following ratio
Context Set(
  variable_name='ff_ratio',
  value={followers / following}
) →

# Quality checks
Context Set(variable_name='quality_score', value=0) →

Condition(followers >= 5000) → 
  Context Set(variable_name='quality_score', value={quality_score + 2})
→ End Condition →

Condition(ff_ratio >= 1.5) → 
  Context Set(variable_name='quality_score', value={quality_score + 2})
→ End Condition →

Condition(posts >= 10) → 
  Context Set(variable_name='quality_score', value={quality_score + 1})
→ End Condition →

Condition(verified==true) → 
  Context Set(variable_name='quality_score', value={quality_score + 3})
→ End Condition →

Condition(bio != '' AND {bio}.length > 20) → 
  Context Set(variable_name='quality_score', value={quality_score + 1})
→ End Condition →

Log('Profile Quality Score: {quality_score}/9') →

Condition(quality_score >= 6) → 
  Log('✅ High quality profile - engaging') →
  Follow + Like
→ End Condition
```

**Number parsing examples:**
Social Extract automatically parses social media number formats:
- "1.2M" → 1200000
- "350K" → 350000
- "1.5B" → 1500000000
- "12.3k" → 12300
- "500" → 500

**Bio information extraction:**
```
Open Profile → Wait(2s) → 
Social Extract(
  data_fields=['bio', 'username', 'display_name']
) →

Log('Creator Info:
  Username: {username}
  Display Name: {display_name}
  Bio: {bio}') →

# Check bio for keywords
Text Search(
  search_query='business|brand|manager|contact|email',
  match_type='regex',
  case_sensitive=false
) →

Condition(text_found==true) → 
  Log('Business/Brand account detected') →
  Context Set(variable_name='account_type', value='business')
→ Else → 
  Context Set(variable_name='account_type', value='personal')
→ End Condition
```

**Comparative analysis:**
```
# Analyze multiple creators
Context Set(variable_name='creator_stats', value=[]) →

Loop(10) →
  Open Profile → Wait(2s) → 
  Social Extract(
    data_fields=['followers', 'posts', 'username', 'verified']
  ) →
  
  Context Set(
    variable_name='creator_stats',
    value={
      username: {username},
      followers: {followers},
      posts: {posts},
      verified: {verified},
      avg_engagement: {followers / posts}
    },
    operation='append'
  ) →
  
  [Navigate back and next profile]
→ Loop End →

# Find best creator
[Sort creator_stats by followers] →
Log('Top creator: {creator_stats[0].username} with {creator_stats[0].followers} followers')
```

**Platform-specific extraction:**
```
Page Detect → 

Condition(platform=='tiktok') → 
  Social Extract(
    data_fields=['followers', 'likes', 'bio'],
    region='profile_header'
  )
  # TikTok shows total likes on profile
  
→ Else If(platform=='instagram') → 
  Social Extract(
    data_fields=['followers', 'following', 'posts', 'bio'],
    region='profile_header'
  )
  # Instagram doesn't show total likes
  
→ Else If(platform=='youtube') → 
  Social Extract(
    data_fields=['subscribers', 'videos', 'views'],
    region='profile_header'
  )
  # YouTube uses different terminology
→ End Condition
```

**Verification badge detection:**
```
Social Extract(
  data_fields=['verified', 'followers']
) →

Condition(verified==true) → 
  Log('✅ Verified account detected') →
  # Verified accounts are typically higher quality
  Context Set(variable_name='trust_score', value=10)
→ Else → 
  Condition(followers >= 100000) → 
    Log('High follower unverified account') →
    Context Set(variable_name='trust_score', value=7)
  → Else → 
    Context Set(variable_name='trust_score', value=5)
  → End Condition
→ End Condition
```

**Content engagement tracking:**
```
Loop(50) →
  Social Extract(
    data_fields=['likes', 'comments', 'shares', 'views'],
    region='video_stats'
  ) →
  
  Context Set(
    variable_name='engagement_sum',
    value={likes + comments + shares},
    operation='increment'
  ) →
  
  Context Set(
    variable_name='views_sum',
    value={views},
    operation='increment'
  ) →
  
  Scroll Down
→ Loop End →

Context Get(variable_names=['engagement_sum', 'views_sum']) →
Context Set(
  variable_name='avg_engagement_rate',
  value={engagement_sum / views_sum * 100}
) →

Log('Average engagement rate across 50 posts: {avg_engagement_rate}%')
```

**Best practices:** Use Page Detect first to ensure correct page, add Wait(2s) after navigation for stats to load, combine follower count with engagement rate (high followers + low engagement = bot accounts), parse_numbers=true for numeric comparisons, check verified status for authenticity, extract bio for keyword analysis, calculate engagement rate manually (platform-specific formulas), use region parameter for faster extraction, validate extracted numbers are reasonable (if followers=0, extraction may have failed), combine with AI Decision for holistic assessment.

## Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `metric` | Dropdown | `all` | Metric to extract |


## Input Ports

| Port | Type | Description |
|------|------|-------------|
| Execute In | Execute | Receives execution flow |


## Output Ports

| Port | Type | Description |
|------|------|-------------|
| Execute Out | Execute | Continues after extraction |
| likes | Data | Like count |
| comments | Data | Comment count |
| shares | Data | Share count |
| followers | Data | Follower count (if on profile) |


## Usage Examples

### Example 1: Extract Engagement Metrics

Get likes/comments counts.

**Workflow:**
```
Social Extract(metric='all') → Log('Likes: {likes}, Comments: {comments}')
```



Platform-specific. TikTok shows likes, Instagram shows likes+comments.

## See Also

- [Node Editor](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Editor)
- [Node Categories Overview](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview)
